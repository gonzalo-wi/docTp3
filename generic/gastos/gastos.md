# Módulo de Gastos

## ¿Qué hace?

El módulo de gastos permite a los miembros de un proyecto registrar gastos que realizaron, adjuntar comprobantes, y que un coordinador o administrador los apruebe o rechace. El objetivo es llevar un control financiero de lo que se gasta en cada proyecto.

---

## Entidades principales

### Gasto (`Expense`)

Es la entidad central del módulo. Representa un gasto que alguien presentó para rendición.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | string | Identificador único |
| `project_id` | string | Proyecto al que pertenece |
| `submitted_by_user_id` | string | Quién presentó el gasto |
| `amount` | decimal | Monto en ARS |
| `description` | string | Descripción del gasto |
| `expense_date` | date | Fecha en que se realizó el gasto |
| `status` | enum | Estado del gasto (ver abajo) |
| `category_id` | string? | Categoría opcional |
| `receipt_storage_path` | string? | Ruta del comprobante adjunto |
| `approved_by_user_id` | string? | Quién aprobó (si aplica) |
| `rejection_reason` | string? | Motivo de rechazo (si aplica) |

### Categoría (`ExpenseCategory`)

Etiquetas opcionales para clasificar gastos. Solo los administradores pueden crearlas y eliminarlas.

### Notificación (`ExpenseNotification`)

Cuando el estado de un gasto cambia (se aprueba o rechaza), el sistema genera una notificación para el que lo presentó.

---

## Estados del gasto

Un gasto puede estar en uno de estos tres estados:

```
PENDIENTE ──── aprobar ────► APROBADO
     └──────── rechazar ───► RECHAZADO
```

| Estado | Descripción |
|---|---|
| `PENDIENTE` | Recién creado, esperando revisión |
| `APROBADO` | Un coordinador o admin lo aprobó |
| `RECHAZADO` | Un coordinador o admin lo rechazó con un motivo |

**Regla especial:** si el gasto lo crea un coordinador del proyecto, se aprueba automáticamente sin pasar por PENDIENTE.

---

## Flujo completo

### 1. Crear un gasto

`POST /api/expenses`

El usuario envía:
- Proyecto al que corresponde
- Monto y descripción
- Fecha del gasto
- Categoría (opcional)
- Comprobante (opcional, imagen o PDF)

El sistema valida que el usuario sea miembro del proyecto. Si todo está bien, crea el gasto en estado `PENDIENTE`.

Si el gasto lo crea un **coordinador del proyecto**, se aprueba solo automáticamente. Si lo crea un **miembro regular**, se notifica a todos los coordinadores del proyecto para que lo revisen.

### 2. Revisar el gasto

Solo coordinadores del proyecto y administradores pueden aprobar o rechazar.

**Aprobar:**
```
PATCH /api/expenses/:id/approve
```
Cambia el estado a `APROBADO` y envía un email al que presentó el gasto.

**Rechazar:**
```
PATCH /api/expenses/:id/reject
{ "rejection_reason": "El monto no corresponde con la categoría" }
```
Cambia el estado a `RECHAZADO`, guarda el motivo, y notifica al presentador por email.

### 3. Comprobante

El comprobante es opcional pero recomendable. Puede adjuntarse al crear el gasto o después.

- Formatos permitidos: PDF, JPG, PNG, WebP
- Tamaño máximo: 2 MB
- El sistema valida el tipo real del archivo inspeccionando los bytes del contenido (no solo la extensión)

Para ver el comprobante adjunto:
```
GET /api/expenses/:id/receipt
```
Devuelve una URL firmada con acceso temporal al archivo en storage.

---

## Permisos

| Acción | Admin | Coordinador del proyecto | Miembro (dueño) |
|---|---|---|---|
| Crear gasto | ✓ | ✓ | ✓ |
| Ver gasto | ✓ | ✓ | solo el propio |
| Editar gasto | ✓ | ✓ | solo si está PENDIENTE |
| Aprobar/Rechazar | ✓ | ✓ | ✗ |
| Eliminar gasto | ✓ | ✓ | solo si está PENDIENTE |
| Crear/Eliminar categoría | ✓ | ✗ | ✗ |
| Ver analytics globales | ✓ | ✗ | ✗ |

---

## Endpoints completos

### Gastos
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/expenses` | Crear gasto (con o sin comprobante) |
| `GET` | `/api/expenses` | Listar todos los gastos (solo admin) |
| `GET` | `/api/expenses/my` | Listar los gastos propios |
| `GET` | `/api/expenses/:id` | Ver detalle de un gasto |
| `PATCH` | `/api/expenses/:id` | Editar gasto |
| `PATCH` | `/api/expenses/:id/approve` | Aprobar gasto |
| `PATCH` | `/api/expenses/:id/reject` | Rechazar gasto |
| `DELETE` | `/api/expenses/:id` | Eliminar gasto |

### Comprobantes
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/expenses/:id/receipt` | Subir comprobante (multipart) |
| `GET` | `/api/expenses/:id/receipt` | Ver comprobante (URL firmada) |
| `DELETE` | `/api/expenses/:id/receipt` | Eliminar comprobante |

### Proyectos
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/projects/:id/expenses` | Gastos de un proyecto |
| `GET` | `/api/projects/:id/expenses/summary` | Resumen financiero del proyecto |

### Categorías
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/expenses/categories` | Crear categoría (solo admin) |
| `GET` | `/api/expenses/categories` | Listar categorías |
| `DELETE` | `/api/expenses/categories/:id` | Eliminar categoría (solo admin) |

### Notificaciones
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/expenses/notifications` | Listar notificaciones propias |
| `GET` | `/api/expenses/notifications/unread-count` | Cantidad de no leídas |
| `PATCH` | `/api/expenses/notifications/:id/read` | Marcar una como leída |
| `PATCH` | `/api/expenses/notifications/read-all` | Marcar todas como leídas |

---

## Errores de dominio

| Error | Descripción |
|---|---|
| `ErrExpenseNotFound` | El gasto no existe |
| `ErrInvalidAmount` | Monto inválido |
| `ErrInvalidStatusTransition` | La transición de estado no es válida |
| `ErrForbidden` | Sin permisos para esa operación |
| `ErrInvalidMimeType` | Tipo de archivo no permitido |
| `ErrReceiptTooLarge` | Comprobante mayor a 2 MB |
| `ErrCategoryInUse` | No se puede eliminar una categoría en uso |

---

## Arquitectura del módulo

El módulo sigue arquitectura hexagonal (Clean Architecture). Todo vive dentro de `macabiProject-/internal/expenses/`.

### Dónde está cada cosa

#### Dominio — las reglas de negocio puras
| Archivo | Contenido |
|---|---|
| `domain/entity.go` | Structs `Expense`, `ExpenseCategory`, `ExpenseNotification`, constantes de estado, función `NewExpense` |
| `domain/errors.go` | Todos los errores de dominio (`ErrInvalidAmount`, `ErrInvalidStatusTransition`, `ErrReceiptTooLarge`, etc.) |

#### Aplicación — casos de uso
Cada operación tiene su propio archivo en `application/usecases/`:

| Archivo | Qué hace |
|---|---|
| `create_expense.go` | Crear gasto, validar membresía, auto-aprobar si es coordinador, notificar |
| `create_expense_with_receipt.go` | Igual que el anterior pero también sube el comprobante; si falla el upload, borra el gasto |
| `update_expense.go` | Editar gasto, con reglas de quién puede editar qué |
| `delete_expense.go` | Eliminar gasto y su comprobante del storage |
| `get_expense.go` / `list_my_expenses.go` / `list_all_expenses.go` / `list_project_expenses.go` | Consultas de gastos |
| `approve_reject.go` | `ApproveExpense` y `RejectExpense` — cambian estado y notifican |
| `summary.go` | Resumen financiero de un proyecto (total aprobado, por mes) |
| `analytics.go` | Analytics globales para admin (por proyecto, por período) |
| `receipt_signed_urls.go` | Generar URL firmada de upload o download para el comprobante |
| `receipt_validate.go` | Validar tipo y tamaño del archivo inspeccionando los bytes reales del contenido |
| `remove_receipt.go` | Eliminar comprobante del storage |
| `create_category.go` / `list_categories.go` / `delete_category.go` | CRUD de categorías |
| `list_notifications.go` / `mark_notification_read.go` / `unread_notification_count.go` | Notificaciones |

Las **interfaces** (puertos) que definen qué necesita la aplicación están en `application/ports/`:
| Archivo | Contenido |
|---|---|
| `repository.go` | `ExpenseRepository` — todo el acceso a base de datos |
| `category_repository.go` | `CategoryRepository` — acceso a categorías |
| `storage.go` | `ReceiptSigner` — subir/bajar/borrar comprobantes del storage |
| `coordinator_reader.go` | `ProjectCoordinatorReader` — buscar coordinadores para notificar |
| `user_reader.go` | `UserEmailReader` — buscar emails por ID |
| `mailer.go` | `ExpenseMailer` — interfaz de envío de emails |

#### Infraestructura — implementaciones concretas
| Archivo | Contenido |
|---|---|
| `infrastructure/http/router.go` | Registro de todas las rutas |
| `infrastructure/http/expense_handler.go` | Handlers HTTP de gastos (crear, listar, aprobar, rechazar, etc.) |
| `infrastructure/http/receipt_handler.go` | Handlers HTTP de comprobantes |
| `infrastructure/http/category_handler.go` | Handlers HTTP de categorías |
| `infrastructure/http/notification_handler.go` | Handlers HTTP de notificaciones |
| `infrastructure/http/analytics_handler.go` | Handlers HTTP de analytics y summary |
| `infrastructure/http/errors.go` | Mapeo de errores de dominio a HTTP status codes |
| `infrastructure/http/dto/expense.go` | Structs de request/response para gastos |
| `infrastructure/http/dto/analytics.go` | Structs de response para analytics |
| `infrastructure/persistence/repository_pg.go` | Implementación del repositorio con PostgreSQL |
| `infrastructure/persistence/category_pg.go` | Queries SQL de categorías |
| `infrastructure/persistence/notifications_pg.go` | Queries SQL de notificaciones |
| `infrastructure/storage/supabase_signer.go` | Integración con Supabase Storage para comprobantes |
| `infrastructure/mail/brevo_expense_mailer.go` | Envío de emails via Brevo |

Cada caso de uso es una struct independiente con un método `Execute`. La capa HTTP no contiene lógica de negocio: solo traduce el request HTTP al caso de uso correspondiente.
