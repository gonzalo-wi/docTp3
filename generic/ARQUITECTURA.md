# Macabi Backend — Guía de Arquitectura

## ¿Qué hace esta aplicación?

Es el backend de **Macabi Madrijim**, un sistema de gestión para una organización juvenil. Cubre cuatro dominios principales:

| Módulo | Qué hace |
|--------|----------|
| **user** | Registro por invitación, login JWT, roles, reset de contraseña |
| **project** | Proyectos y membresías (coordinador / madrij) |
| **stock** | Inventario de recursos con flujo de solicitud y aprobación |
| **event** | Eventos con módulos de respuesta (asistencia, comida, transporte, etc.) |
| **expenses** | Gastos por proyecto con flujo de aprobación y recibos |

---

## Arquitectura: Clean Architecture (Hexagonal)

Cada módulo tiene **tres capas** con una regla simple: las capas internas no conocen a las externas.

```
┌─────────────────────────────────────────┐
│           INFRASTRUCTURE                │  ← HTTP handlers, PostgreSQL, email, S3
│  ┌───────────────────────────────────┐  │
│  │         APPLICATION               │  ← Use cases + Ports (interfaces)
│  │  ┌─────────────────────────────┐  │  │
│  │  │          DOMAIN             │  │  │  ← Entidades, errores de negocio
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### La regla de dependencia

- **Domain** no importa nada del proyecto.
- **Application** solo importa **domain** y define interfaces (ports).
- **Infrastructure** importa application y domain, e implementa los ports.

---

## Estructura de carpetas

```
cmd/
  api/
    main.go           ← Punto de entrada: config → DB → migrations → servidor
    dependencies.go   ← Inyección de dependencias (DI manual)
    router.go         ← Registro de rutas de todos los módulos

internal/
  shared/             ← Paquetes reutilizables
  user/
  project/
  stock/
  event/
  expenses/
```

Cada módulo tiene esta estructura interna:

```
internal/{modulo}/
  domain/
    entity.go         ← Structs + validaciones + errores de dominio
  application/
    ports/            ← Interfaces (contratos) que la capa de infra debe cumplir
    usecases/         ← Un archivo por caso de uso
  infrastructure/
    persistence/      ← Implementaciones con GORM/PostgreSQL
    http/
      handler.go      ← Struct del handler + constructor
      *_handler.go    ← Métodos HTTP agrupados por tema
      dto/            ← Request/Response types + mappers
      router.go       ← Registro de rutas
      errors.go       ← Mapeo de errores de dominio → HTTP status
```

---

## Shared: paquetes compartidos

### `internal/shared/pagination`

Paginación genérica usada en todos los listados:

```go
// Parámetros de entrada (query params: ?page=1&page_size=10)
type Params struct {
    Page     int
    PageSize int
}

// Resultado tipado con genéricos
type Result[T any] struct {
    Data       []T
    Total      int64
    Page       int
    PageSize   int
    TotalPages int
}
```

### `internal/shared/database`

- `postgres.go`: Crea la conexión GORM a PostgreSQL.
- `transactor.go`: Maneja transacciones propagándolas por el `context.Context`, sin pasar `*gorm.DB` entre capas.

### `internal/shared/config`

Lee variables de entorno (.env): DB, JWT secret, Brevo (email), Supabase (storage), VAPID (push notifications).

### `internal/shared/errors`

Formato de respuesta de error HTTP unificado:
```json
{ "error": "descripción del error" }
```

---

## Patrón: Ports & Adapters

### ¿Qué es un Port?

Es una **interfaz** que define qué necesita un caso de uso, sin saber cómo se implementa:

```go
// internal/expenses/application/ports/repository.go
type ExpenseRepository interface {
    Save(ctx context.Context, e *expensesdomain.Expense) error
    FindByID(ctx context.Context, id string) (*expensesdomain.Expense, error)
    // ...
}
```

### ¿Qué es un Adapter?

Es la implementación concreta en la capa de infraestructura:

```go
// internal/expenses/infrastructure/persistence/repository_pg.go
type ExpenseRepositoryPG struct { db *gorm.DB }

// Verificación en tiempo de compilación
var _ expensesports.ExpenseRepository = (*ExpenseRepositoryPG)(nil)
```

Si `ExpenseRepositoryPG` no implementa todos los métodos del port, el build falla. Esto es intencional.

---

## Patrón: Use Cases

Cada caso de uso es un **struct con un método `Execute`**:

```go
// internal/expenses/application/usecases/create_expense.go
type CreateExpense struct {
    repo    expensesports.ExpenseRepository
    members expensesports.ProjectMembership
}

func NewCreateExpense(repo expensesports.ExpenseRepository, members expensesports.ProjectMembership) *CreateExpense {
    return &CreateExpense{repo: repo, members: members}
}

func (uc *CreateExpense) Execute(ctx context.Context, input CreateExpenseInput) (*expensesdomain.Expense, error) {
    // lógica de negocio
}
```

**Ventajas:** cada caso de uso tiene exactamente las dependencias que necesita (no más), es fácil de testear en aislamiento.

---

## Inyección de dependencias

No hay framework de DI. Todo se conecta manualmente en `cmd/api/dependencies.go`:

```
PostgreSQL
  └─► ExpenseRepositoryPG
        └─► CreateExpense (use case)
              └─► Handler.Create (HTTP handler)
                    └─► router.POST("/expenses", handler.Create)
```

El orden de construcción es: repositorios → servicios externos → casos de uso → handlers → rutas.

---

## Módulos en detalle

### `user`

**Entidades:**
- `User`: ID, Name, Email, Password (hasheada), Role, Active, CreatedAt
- `Role`: enum `admin` | `user`

**Flujos principales:**
1. **Invitación**: admin crea invitación → se envía email con token → usuario acepta con contraseña
2. **Login**: email + password → JWT token (expira en 24h)
3. **Reset de contraseña**: solicita email → recibe link con token → confirma nueva contraseña

**Ports separados:**
- `repository.go` — operaciones de User
- `token_provider.go` — generación/validación JWT
- `hasher.go` — hash de contraseñas (bcrypt)
- `mailer.go` — envío de emails

---

### `project`

**Entidades:**
- `Project`: ID, Name, Description, CreatedAt
- `ProjectMember`: ID, ProjectID, UserID, Role (coordinator | madrij)

**Flujos:**
- CRUD de proyectos (solo admin)
- Agregar/remover miembros
- Listar proyectos con sus miembros

---

### `stock`

**Entidades:**
- `Resource`: ID, Name, Type (returnable | consumable), TotalStock, AvailableStock
- `ResourceRequest`: ID, ProjectID, ResourceID, RequestedByID, Quantity, WithdrawalDate, ReturnDate, Status, Notes
- `StockNotification`: ID, UserID, RequestID, Message, ReadAt

**Flujo de una solicitud:**
```
Crear solicitud (PENDIENTE)
  ├─ si quien solicita es coordinador → se aprueba automáticamente (RESERVADO)
  └─ si no → coordinadores del proyecto reciben notificación por email + push
       └─ coordinador aprueba (RESERVADO) o rechaza (RECHAZADO)
            └─ si aprobado → se puede marcar entregado (ENTREGADO)
                  └─ si returnable → se puede marcar devuelto (DEVUELTO)
```

Al aprobar, el `available_stock` se decrementa atómicamente con un `SELECT FOR UPDATE` para evitar race conditions.

**Ports separados:**
- `StockRepository` — operaciones principales
- `ProjectMemberReader` — consulta roles en proyectos
- `UserEmailReader` — obtiene emails de usuarios
- `StockMailer` — emails de notificación
- `UserPushNotifier` — notificaciones Web Push

---

### `event`

**Modelo de datos (jerárquico):**
```
EventInstance
  ├─ asignado a: []Project
  └─ []EventModule
        ├─ asignado a: []Project
        └─ []EventOptionGroup
              └─ []EventOption (con capacidad máxima opcional)
```

**Respuestas:**
```
EventResponse (un usuario responde un evento)
  └─ []EventResponseAnswer (una respuesta por cada grupo)
        ├─ OptionID: si es single/multiple choice
        └─ TextValue: si es text/number
```

**Ports separados** (una sola implementación PG satisface los 4):
- `EventRepository` — CRUD de instancias + `LoadEventDetail`
- `ModuleRepository` — CRUD de módulos
- `OptionRepository` — CRUD de grupos y opciones
- `ResponseRepository` — submit, listado, y `LoadModuleResponseSummary`

**`LoadModuleResponseSummary`** es el método más complejo: carga todas las respuestas de un módulo agrupadas por opción, con datos de participantes, en una sola consulta SQL.

---

### `expenses`

**Entidades:**
- `Expense`: ID, ProjectID, SubmittedByUserID, Amount (decimal preciso), Currency, Description, ExpenseDate, Status, ReceiptStoragePath, ...
- `ExpenseNotification`: ID, UserID, ExpenseID, ProjectID, Message, ReadAt

**Flujo:**
```
Usuario crea gasto (PENDIENTE)
  └─ coordinadores del proyecto son notificados
       ├─ coordinador aprueba (APROBADO)
       └─ coordinador rechaza (RECHAZADO) con motivo opcional
```

**Recibos:** se suben a Supabase Storage. El handler soporta tanto JSON puro como multipart/form-data (para subir recibo junto con el gasto).

**Analytics:** endpoint que devuelve totales aprobados por proyecto (para gráfico de torta) y por período (day | month).

**Ports separados:**
- `repository.go` — `ExpenseRepository` (gastos + notificaciones)
- `storage.go` — `ReceiptSigner` (URLs firmadas para Supabase)
- `mailer.go`, `user_reader.go`, `coordinator_reader.go`

---

## HTTP Layer

### Estructura de un handler

```go
// handler.go — solo el struct y constructor
type Handler struct {
    createEvent *eventusecases.CreateEvent
    // ...
}

// event_handler.go — métodos relacionados a eventos
func (h *Handler) CreateEvent(c *gin.Context) {
    var req eventdto.CreateEventRequest
    if err := c.ShouldBindJSON(&req); err != nil { ... }

    e, err := h.createEvent.Execute(c.Request.Context(), ...)
    if err != nil {
        c.JSON(httpStatus(err), sharederrors.NewErrorResponse(err.Error()))
        return
    }
    c.JSON(http.StatusCreated, eventdto.ToEventInstanceJSON(e))
}
```

### DTOs en subcarpeta `dto/`

Los tipos de request/response están en un paquete separado (`eventdto`, `expensesdto`, etc.) para que los handlers no mezclen lógica HTTP con definición de tipos:

```
http/
  handler.go
  event_handler.go
  dto/
    event.go      ← CreateEventRequest, EventInstanceJSON, ToEventInstanceJSON
    module.go
    option.go
    response.go
```

### Mapeo de errores

Cada módulo tiene un `errors.go` que mapea errores de dominio a HTTP status codes:

```go
func httpStatus(err error) int {
    switch {
    case errors.Is(err, eventdomain.ErrNotFound):
        return http.StatusNotFound
    case errors.Is(err, eventdomain.ErrInvalidEventType):
        return http.StatusBadRequest
    default:
        return http.StatusInternalServerError
    }
}
```

---

## Autenticación

1. El cliente hace `POST /auth/login` → recibe un JWT.
2. En cada request protegido, envía `Authorization: Bearer <token>`.
3. El middleware `AuthMiddleware` valida el token y guarda `userID` y `role` en el contexto de Gin.
4. Los handlers leen esos valores con `c.GetString(AuthUserIDKey)` y `c.GetString(AuthRoleKey)`.

---

## Base de datos

- **ORM**: GORM v2
- **DB**: PostgreSQL
- **Migraciones**: `AutoMigrate` al iniciar (crea/altera tablas automáticamente)
- **UUIDs**: generados por PostgreSQL con `gen_random_uuid()`
- **Decimales**: `shopspring/decimal` para montos (evita errores de punto flotante)

### Tablas principales

| Tabla | Módulo |
|-------|--------|
| `users` | user |
| `user_invitations` | user |
| `projects` | project |
| `project_members` | project |
| `stock_resources` | stock |
| `stock_requests` | stock |
| `stock_notifications` | stock |
| `push_subscriptions` | stock |
| `event_instances` | event |
| `event_instance_projects` | event |
| `event_modules` | event |
| `event_module_projects` | event |
| `event_option_groups` | event |
| `event_options` | event |
| `event_responses` | event |
| `event_response_answers` | event |
| `project_expenses` | expenses |
| `expense_notifications` | expenses |

---

## Stack tecnológico

| Categoría | Tecnología |
|-----------|------------|
| Framework HTTP | Gin |
| ORM | GORM + pgx |
| Base de datos | PostgreSQL |
| Autenticación | JWT (golang-jwt/jwt v5) |
| Hashing | bcrypt |
| Email | Brevo (ex Sendinblue) |
| Storage (recibos) | Supabase |
| Push notifications | Web Push API (VAPID) |
| Decimales | shopspring/decimal |

---

## Flujo de un request HTTP (end to end)

```
Cliente
  │
  ▼
router.go          ← registra rutas, aplica middlewares
  │
  ▼
middleware.go      ← valida JWT, setea userID y role en context
  │
  ▼
*_handler.go       ← parsea request, valida binding
  │
  ▼
usecase.Execute()  ← lógica de negocio, llama ports
  │
  ├─► repository   ← consulta/escribe en PostgreSQL
  ├─► mailer       ← envía email si corresponde
  └─► notifier     ← envía push si corresponde
  │
  ▼
*_handler.go       ← mapea dominio a DTO de respuesta
  │
  ▼
Cliente            ← JSON response
```
