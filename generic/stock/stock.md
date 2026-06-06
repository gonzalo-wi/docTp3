# Módulo de Stock

## ¿Qué hace?

El módulo de stock permite gestionar recursos físicos de la organización (materiales, equipamiento, etc.) y llevar el control de quién los pidió prestados o los consumió. Soporta dos tipos de recursos: retornables (se devuelven) y consumibles (se usan y no se devuelven).

---

## Entidades principales

### Recurso (`Resource`)

Representa un ítem del inventario.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | string | Identificador único |
| `name` | string | Nombre del recurso |
| `type` | enum | `returnable` o `consumable` |
| `total_stock` | int | Cantidad total disponible en inventario |
| `available_stock` | int | Cantidad actualmente disponible para pedir |

### Solicitud (`ResourceRequest`)

Representa el pedido de un recurso por parte de un usuario.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | string | Identificador único |
| `project_id` | string | Proyecto para el que se pide |
| `resource_id` | string | Recurso solicitado |
| `requested_by_id` | string | Quién lo pidió |
| `quantity` | int | Cantidad solicitada |
| `withdrawal_date` | date | Fecha de retiro |
| `return_date` | date? | Fecha estimada de devolución (solo retornables) |
| `status` | enum | Estado de la solicitud (ver abajo) |
| `notes` | string | Notas adicionales |

---

## Tipos de recursos

| Tipo | Descripción | ¿Se puede devolver? |
|---|---|---|
| `returnable` | Se presta y se devuelve (ej: sillas, carpa, proyector) | Sí |
| `consumable` | Se usa y se gasta (ej: folletos, materiales de arte) | No |

Esta distinción tiene impacto en el flujo: un recurso consumible llega hasta el estado `ENTREGADO` y ahí termina. No puede marcarse como devuelto. Si se intenta, el sistema devuelve el error `ErrNotReturnable`.

---

## Máquina de estados de la solicitud

Las solicitudes pasan por un ciclo de vida definido:

```
                 ┌─── rechazar ───► RECHAZADO (final)
                 │
PENDIENTE ───────┤
                 │                         ┌── (consumable) ──► ENTREGADO (final)
                 └─── aprobar ──► RESERVADO ┤
                                            └── (returnable) ──► ENTREGADO ──► DEVUELTO (final)

PENDIENTE ──── cancelar ──► CANCELADO (final)
```

| Estado | Código | Descripción |
|---|---|---|
| Pendiente | `PENDIENTE` | Recién creada, esperando revisión |
| Reservado | `RESERVADO` | Aprobada, stock separado |
| Rechazado | `RECHAZADO` | Fue denegada (estado final) |
| Entregado | `ENTREGADO` | El recurso fue entregado físicamente |
| Devuelto | `DEVUELTO` | El recurso fue devuelto (solo retornables, estado final) |
| Cancelado | `CANCELADO` | Cancelada por el solicitante o admin (estado final) |

---

## Transiciones válidas

| Transición | Acción | Quién puede hacerlo |
|---|---|---|
| PENDIENTE → RESERVADO | Aprobar | Coordinador del proyecto / Admin |
| PENDIENTE → RECHAZADO | Rechazar | Coordinador del proyecto / Admin |
| PENDIENTE → CANCELADO | Cancelar | El propio solicitante / Admin |
| RESERVADO → ENTREGADO | Marcar como entregado | Coordinador del proyecto / Admin |
| ENTREGADO → DEVUELTO | Marcar como devuelto | Coordinador del proyecto / Admin |

Cualquier otra combinación devuelve el error `ErrInvalidStatusTransition`.

---

## Flujo completo

### 1. Crear una solicitud

`POST /api/stock/requests`

El usuario indica qué recurso quiere, para qué proyecto, la cantidad y las fechas.

El sistema valida:
- Que el usuario sea miembro del proyecto
- Que haya suficiente `available_stock` para la cantidad pedida

**Auto-aprobación:** Si quien crea la solicitud es coordinador del proyecto, la solicitud pasa directamente a `RESERVADO` sin necesitar revisión. Si es un miembro regular, se notifica a los coordinadores del proyecto para que la revisen.

### 2. Aprobar o rechazar

```
PATCH /api/stock/requests/:id/approve
PATCH /api/stock/requests/:id/reject
```

Solo pueden hacerlo coordinadores del proyecto o admins.

Al **aprobar**, el sistema valida nuevamente que haya stock suficiente. Si hay stock, la solicitud pasa a `RESERVADO` y se notifica al solicitante.

Al **rechazar**, la solicitud pasa a `RECHAZADO` y se notifica al solicitante.

### 3. Cancelar

`PATCH /api/stock/requests/:id/cancel`

Solo se puede cancelar desde `PENDIENTE`. El solicitante puede cancelar su propia solicitud. Un admin puede cancelar cualquiera.

### 4. Entregar

`PATCH /api/stock/requests/:id/deliver`

Cuando el recurso se entrega físicamente, un coordinador o admin lo marca como `ENTREGADO`.

### 5. Devolver (solo retornables)

`PATCH /api/stock/requests/:id/return`

Si el recurso es retornable, puede marcarse como `DEVUELTO` después de ser entregado. Si se intenta devolver un recurso consumible, el sistema rechaza la operación con `ErrNotReturnable`.

---

## Gestión del stock disponible

El campo `available_stock` indica cuántas unidades están disponibles en este momento.

- Al **crear una solicitud**: se valida que haya suficiente stock disponible.
- Al **aprobar**: el stock disponible se decrementa.
- Al **rechazar o devolver**: el stock disponible se restaura.
- Los recursos **consumibles** no restauran el stock al llegar a `ENTREGADO`.

Si el admin actualiza el `total_stock` de un recurso, el `available_stock` se ajusta proporcionalmente (se suma o resta la diferencia, sin bajar de 0).

---

## Permisos

| Acción | Admin | Coordinador del proyecto | Miembro |
|---|---|---|---|
| Crear/Editar/Eliminar recurso | ✓ | ✗ | ✗ |
| Ver recursos | ✓ | ✓ | ✓ |
| Crear solicitud | ✓ | ✓ | ✓ |
| Ver propia solicitud | ✓ | ✓ | ✓ |
| Ver todas las solicitudes del proyecto | ✓ | ✓ | ✗ |
| Aprobar / Rechazar | ✓ | ✓ | ✗ |
| Cancelar | ✓ | solo la propia | solo la propia |
| Entregar / Devolver | ✓ | ✓ | ✗ |
| Eliminar recurso con solicitudes activas | ✗ | ✗ | ✗ |

---

## Endpoints completos

### Recursos
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/stock/resources` | Listar recursos (paginado) |
| `GET` | `/api/stock/resources/:id` | Ver un recurso |
| `POST` | `/api/stock/resources` | Crear recurso (solo admin) |
| `PUT` | `/api/stock/resources/:id` | Actualizar recurso (solo admin) |
| `DELETE` | `/api/stock/resources/:id` | Eliminar recurso (solo admin) |

### Solicitudes
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/stock/requests` | Crear solicitud |
| `GET` | `/api/stock/requests` | Listar solicitudes (con filtro por proyecto) |
| `GET` | `/api/stock/requests/my` | Ver mis solicitudes |
| `GET` | `/api/stock/requests/:id` | Ver detalle de una solicitud |
| `PATCH` | `/api/stock/requests/:id/approve` | Aprobar |
| `PATCH` | `/api/stock/requests/:id/reject` | Rechazar |
| `PATCH` | `/api/stock/requests/:id/cancel` | Cancelar |
| `PATCH` | `/api/stock/requests/:id/deliver` | Marcar como entregado |
| `PATCH` | `/api/stock/requests/:id/return` | Marcar como devuelto |

### Notificaciones
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/stock/notifications` | Listar notificaciones |
| `GET` | `/api/stock/notifications/unread-count` | Cantidad de no leídas |
| `PATCH` | `/api/stock/notifications/:id/read` | Marcar una como leída |
| `PATCH` | `/api/stock/notifications/read-all` | Marcar todas como leídas |

---

## Errores de dominio

| Error | Descripción |
|---|---|
| `ErrResourceNotFound` | El recurso no existe |
| `ErrRequestNotFound` | La solicitud no existe |
| `ErrInsufficientStock` | No hay stock suficiente |
| `ErrInvalidStatusTransition` | Transición de estado no válida |
| `ErrNotReturnable` | No se puede devolver un recurso consumible |
| `ErrCannotCancel` | Solo se puede cancelar desde PENDIENTE |
| `ErrNotOwner` | Solo el solicitante puede cancelar su propia solicitud |
| `ErrForbidden` | Sin permisos para esa operación |
| `ErrResourceInUse` | No se puede eliminar un recurso con solicitudes activas |
| `ErrInvalidQuantity` | La cantidad debe ser mayor a cero |
| `ErrInvalidStock` | El stock no puede ser negativo |
| `ErrInvalidResourceType` | El tipo debe ser `returnable` o `consumable` |

---

## Arquitectura del módulo

El módulo sigue arquitectura hexagonal (Clean Architecture). Todo vive dentro de `macabiProject-/internal/stock/`.

### Dónde está cada cosa

#### Dominio — las reglas de negocio puras
| Archivo | Contenido |
|---|---|
| `domain/entity.go` | Structs `Resource`, `ResourceRequest`, `StockNotification`, constantes de estado y tipo, validaciones de `NewResource` / `NewResourceRequest` |
| `domain/errors.go` | Todos los errores de dominio (`ErrInsufficientStock`, `ErrNotReturnable`, `ErrInvalidStatusTransition`, etc.) |

#### Aplicación — casos de uso
Cada operación tiene su propio archivo en `application/usecases/`:

| Archivo | Qué hace |
|---|---|
| `create_resource.go` | Crear un recurso nuevo |
| `update_resource.go` | Actualizar nombre/tipo/stock de un recurso, recalcula `available_stock` |
| `delete_resource.go` | Eliminar recurso (valida que no tenga solicitudes activas) |
| `list_resources.go` / `get_resource.go` | Listar y ver recursos |
| `create_request.go` | Crear solicitud, validar stock, auto-aprobación para coordinadores, notificar |
| `approve_request.go` | Aprobar (PENDIENTE → RESERVADO), decrementar stock |
| `reject_request.go` | Rechazar (PENDIENTE → RECHAZADO), restaurar stock |
| `cancel_request.go` | Cancelar (PENDIENTE → CANCELADO), chequear que sea el dueño |
| `deliver_request.go` | Marcar como entregado (RESERVADO → ENTREGADO) |
| `return_request.go` | Marcar como devuelto (ENTREGADO → DEVUELTO), bloquea consumibles |
| `list_requests.go` / `list_my_requests.go` / `get_request_detail.go` | Consultas de solicitudes |
| `list_notifications.go` / `mark_notification_read.go` / `unread_notification_count.go` | Notificaciones |

Las **interfaces** (puertos) que definen qué necesita la aplicación están en `application/ports/`:
| Archivo | Contenido |
|---|---|
| `repository.go` | `StockRepository` — todo el acceso a base de datos |
| `project_reader.go` | `ProjectMemberReader` — verificar membresía y coordinadores |
| `user_reader.go` | `UserEmailReader` — buscar emails para notificaciones |
| `mailer.go` | `StockMailer` — interfaz de envío de emails |
| `push.go` | `PushSubscriptionRepository`, `UserPushNotifier` |

#### Infraestructura — implementaciones concretas
| Archivo | Contenido |
|---|---|
| `infrastructure/http/router.go` | Registro de todas las rutas |
| `infrastructure/http/resource_handler.go` | Handlers HTTP de recursos |
| `infrastructure/http/request_handler.go` | Handlers HTTP de solicitudes |
| `infrastructure/http/notification_handler.go` | Handlers HTTP de notificaciones |
| `infrastructure/http/errors.go` | Mapeo de errores de dominio a HTTP status codes |
| `infrastructure/http/dto/resource.go` | Structs de request/response para recursos |
| `infrastructure/http/dto/request.go` | Structs de request/response para solicitudes |
| `infrastructure/persistence/repository_pg.go` | Implementación del repositorio con PostgreSQL |
| `infrastructure/persistence/request_pg.go` | Queries SQL de solicitudes |
| `infrastructure/persistence/resource_pg.go` | Queries SQL de recursos |
| `infrastructure/mail/brevo_stock_mailer.go` | Envío de emails via Brevo |

Cada caso de uso es independiente: `CreateRequest`, `ApproveRequest`, `DeliverRequest`, etc. La lógica de negocio (validar stock, verificar tipo de recurso, chequear permisos) vive en los casos de uso, no en los handlers HTTP.
