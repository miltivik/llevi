# 12 — Contratos de API y eventos (preliminar)

> **Versión 0.1 · 2026-11-27 · Autor: Arquitecto / Tech Lead.** Estado: **PROPOSED, preliminar.**
> **Se afinará tras `docs/04-data-model.md` (Fase 2):** nombres de campos, tipos, estados definitivos y reglas de campos obligatorios dependen del modelo de datos. Lo que sigue fija **la forma** de los contratos (recursos, autorización, errores, idempotencia, eventos) para que frontend, backend y workers puedan avanzar en paralelo sin inventar cosas distintas.
> No hay código ni carpetas de aplicación: los esquemas Zod/OpenAPI se generarán en `packages/contracts` solo después de aprobado G-1.
> Contexto y decisiones: [`03-architecture.md`](03-architecture.md) (ARQ-xx). Entornos: [`13-deployment-and-infrastructure.md`](13-deployment-and-infrastructure.md).

**Convenciones del documento:** campos, rutas, enums y ejemplos en inglés; explicación en español. Las listas de estados de pedido y entrega son la **propuesta** D-07b (no definitiva). `[V]` = verificado en fuente primaria; `[S]` = supuesto (ver `03` §0 y §15).

## 1. Alcance y actores

| Contrato | Entre quiénes | Transporte |
| --- | --- | --- |
| API REST `/v1` | Panel web, app del repartidor, página de seguimiento ⇄ servicio API | HTTPS + JSON |
| Lecturas directas con RLS | Panel web (owner/staff) ⇄ Supabase (PostgREST) | HTTPS + JSON (clave publicable + JWT del usuario) |
| Eventos Realtime | Base de datos → panel / app del repartidor | WebSocket (Supabase Realtime, Broadcast privado) |
| Webhook entrante de mensajería | Proveedor (Evolution / Meta / fake) → servicio API | HTTPS + JSON |
| Eventos internos (jobs) | API ⇄ workers | BullMQ sobre Redis |

Reparto (ARQ-03): **toda mutación de negocio pasa por el API**; owner/staff pueden **leer** directamente con RLS; el repartidor y el cliente **solo** usan el API.

## 2. Convenciones generales

| Tema | Regla |
| --- | --- |
| Base URL | `https://api.<dominio>/v1` (staging: `https://api.staging.<dominio>/v1`) |
| Versionado | Prefijo de ruta `/v1`. Cambios **aditivos** (campos opcionales nuevos, endpoints nuevos, valores de enum nuevos documentados) no rompen; los cambios incompatibles van a `/v2`. Los clientes deben **ignorar campos desconocidos** y tratar enums desconocidos como “otro”. Las bajas se anuncian con `Deprecation` y `Sunset` (cabeceras) y ≥ 90 días de convivencia. |
| Versión de app móvil | El cliente envía `X-Client-Version: <app>/<semver>`; si es menor al mínimo soportado, el API responde `426` con `code: "client_upgrade_required"`. |
| Formato | JSON UTF-8, `Content-Type: application/json`. Nombres en `snake_case`. |
| Identificadores | UUID v4 en texto. Los códigos legibles (`number` de pedido) son solo de presentación y únicos por comercio. |
| Tiempo | ISO-8601 en UTC con `Z` (`2026-11-27T14:03:22Z`). La zona horaria del comercio (propuesta `America/Montevideo`, Q-07) solo se usa para mostrar. |
| Dinero | Enteros en **unidad menor** (`*_minor`) + `currency` (ISO-4217). Propuesta `UYU` (Q-07 abierta). Sin decimales flotantes. |
| Teléfonos | E.164 cuando se conocen (`+59899123456`); el identificador de contacto de mensajería es **opaco** (`external_contact_id`) y el teléfono es opcional (`03` ARQ-08). |
| Paginación | Por cursor: `?limit=50&cursor=<opaco>` → `{ "data": [...], "page": { "next_cursor": "…", "has_more": true } }`. `limit` máx. 100. Orden estable definido por recurso. |
| Filtros | Parámetros simples: `?status=awaiting_review&updated_after=2026-11-27T00:00:00Z`. |
| Campos de auditoría | `created_at`, `updated_at`, y `version` (entero) en recursos mutables. |
| Trazabilidad | Toda respuesta incluye `X-Request-Id` (si el cliente envía uno válido se respeta). |
| CORS | Allowlist estricta de orígenes: `app.<dominio>` y `t.<dominio>` (+ localhost en dev). La app móvil no usa CORS. |
| Tamaño máximo de cuerpo | 1 MB en el API; el webhook acota por proveedor (p. ej. Meta puede enviar payloads de hasta 3 MB **[S]**). |

## 3. Errores, idempotencia, concurrencia y límites

### 3.1 Formato de error (RFC 9457 `application/problem+json`)

```json
{
  "type": "https://api.llevi.example/problems/invalid-state-transition",
  "title": "Invalid state transition",
  "status": 409,
  "code": "invalid_state_transition",
  "detail": "Order cannot move from 'completed' to 'preparing'.",
  "request_id": "req_01JD3Y8Q2K7M9",
  "errors": [
    { "field": "to", "code": "not_allowed", "message": "transition completed -> preparing is not allowed" }
  ]
}
```

`type` es un identificador estable (no necesita resolver a una página). `errors[]` solo aparece en errores de validación. **Nunca** se devuelve información sobre la existencia de recursos de otro comercio: para el cliente, un recurso ajeno **no existe** (`404 not_found`).

### 3.2 Catálogo de códigos

| HTTP | `code` | Cuándo | ¿Reintentar? |
| --- | --- | --- | --- |
| 400 | `bad_request` | JSON mal formado, cabecera inválida | No |
| 401 | `unauthenticated` | Falta o venció el JWT / firma del webhook inválida | Refrescar sesión |
| 403 | `forbidden` | Autenticado pero sin rol para la acción | No |
| 404 | `not_found` | No existe **o** pertenece a otro comercio **o** token de seguimiento inválido/vencido/revocado | No |
| 409 | `version_conflict` | `If-Match`/`version` desactualizado | Recargar y reintentar |
| 409 | `invalid_state_transition` | Transición no permitida desde el estado actual o para ese rol | No |
| 409 | `delivery_not_active` | Ubicación/avance sobre una entrega que no está activa (incluye `stop_tracking: true`) | No; detener captura |
| 409 | `idempotency_in_progress` | Misma `Idempotency-Key` aún en proceso | Sí, con espera |
| 413 | `payload_too_large` | Cuerpo sobre el límite | No |
| 415 | `unsupported_media_type` | Tipo de contenido no admitido | No |
| 422 | `validation_failed` | Esquema o reglas de negocio de campo (con `errors[]`) | No |
| 422 | `order_incomplete` | Confirmar un pedido con datos esenciales faltantes (`errors[]` lista los campos; regla de `docs/02`) | No |
| 422 | `idempotency_key_reuse` | Misma clave con un cuerpo distinto | No |
| 426 | `client_upgrade_required` | App móvil por debajo del mínimo | Actualizar |
| 429 | `rate_limited` | Superó el límite (incluye `Retry-After` en segundos) | Sí, con espera |
| 502/503 | `provider_unavailable` | Falla de un proveedor externo durante la operación síncrona (p. ej. QR de Evolution) | Sí, con *backoff* |
| 500 | `internal_error` | Error no previsto (se alerta) | Sí, con *backoff* |

### 3.3 Idempotencia

- **Cabecera `Idempotency-Key`** (string de hasta 64 caracteres, recomendado UUID) **obligatoria** en todo `POST` que crea recursos o cambia estados (órdenes, transiciones, asignaciones, enlaces de seguimiento, lotes de ubicación). Opcional en `PATCH`/`PUT` (que ya usan `version`).
- Alcance: `(principal, método, ruta, key)`; se guarda 24 h con *hash* del cuerpo y la respuesta original.
- Misma clave + mismo cuerpo ⇒ se **repite la respuesta original** con cabecera `Idempotent-Replayed: true`. Misma clave + cuerpo distinto ⇒ `422 idempotency_key_reuse`. Misma clave en curso ⇒ `409 idempotency_in_progress`.
- **Mensajes entrantes** (webhook): idempotencia por **clave única de base** `(channel_id, external_event_id)`; un duplicado devuelve `200` con `"status": "duplicate"` y **no** crea un segundo pedido (regla de CLAUDE.md).
- **Ubicación del repartidor:** idempotente por `client_batch_id`.
- Los **jobs** son idempotentes por diseño (`03` §5.2).

### 3.4 Concurrencia optimista

Los recursos mutables llevan `version`. Para `PATCH` y transiciones, el cliente envía `If-Match: "<version>"` (o `version` en el cuerpo). Si no coincide ⇒ `409 version_conflict` con el estado actual en `detail`. Las transiciones de estado son atómicas en una transacción (`03` ARQ-11).

### 3.5 Límites de uso (propuesta, a calibrar)

| Superficie | Límite inicial | Clave |
| --- | --- | --- |
| API autenticada | 120 req/min | usuario |
| `POST /…/locations` | 1 lote cada 5 s por entrega | entrega |
| `GET /public/tracking/{token}` | 12 req/min | IP + token |
| Webhook | 600 req/min por canal; ráfagas aceptadas | canal |
| Creación de enlaces de seguimiento | 30/h | comercio |

Las respuestas `429` llevan `Retry-After`. Los límites del webhook **no deben** provocar descarte silencioso: se responde `429` solo ante abuso evidente; el funcionamiento normal sobra con este tope.

## 4. Autenticación y autorización

| Actor | Credencial | Cómo se valida | Resolución del `merchant_id` |
| --- | --- | --- | --- |
| owner / staff | `Authorization: Bearer <JWT de Supabase Auth>` | Firma y expiración del JWT | Desde la **tabla de membresías** por `sub` (no del cuerpo ni del JWT) |
| driver | Igual | Igual | Desde `merchant_drivers` + entrega asignada |
| Cliente (seguimiento) | Token opaco en la ruta | Hash SHA-256 contra `tracking_links` (vigente y no revocado) | Desde el enlace |
| Proveedor de mensajería | Firma / secreto según proveedor | Adaptador (`03` ARQ-09) | Desde el canal |
| Worker / sistema | Sin endpoint público | Clave secreta de Supabase solo en el servidor | Explícito en cada job |

- Las claves de Supabase viajan en el encabezado `apikey` (no como Bearer) **[V]**; la clave **secreta** nunca sale del servidor.
- Un usuario con varios comercios elige contexto con el encabezado `X-Merchant-Id` (el API verifica la membresía; sin cabecera, si tiene uno solo se usa ese, si tiene varios ⇒ `400`). Soporta varios comercios sin decidir aún Q-01.
- **Roles:** `O` = owner, `S` = staff, `D` = driver, `A` = anónimo por token, `SYS` = sistema/worker.

## 5. Recursos y endpoints

> Las columnas **Rol** indican quién puede llamar. **Idem** = `Idempotency-Key` obligatoria. Todas las rutas son relativas a `/v1`. Los `GET` de owner/staff también pueden resolverse con lectura directa a Supabase bajo RLS (ARQ-03); estos endpoints existen igualmente para el repartidor y para casos con efectos o DTOs reducidos.

### 5.1 Sesión, comercio y canal de WhatsApp

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| GET | `/me` | O S D | — | Principal, membresías, rol, *feature flags* (p. ej. `outbound_enabled`, `ai_drafting_enabled`) |
| GET | `/merchant` | O S | — | Datos del comercio activo |
| PATCH | `/merchant` | O | — | Nombre, dirección de retiro, horario, zona horaria (`If-Match`) |
| POST | `/channels` | O | ✔ | Crea un canal `{provider, display_name}` en estado `pending` |
| GET | `/channels` · `/channels/{id}` | O S | — | Estado de conexión y última actividad |
| POST | `/channels/{id}/pairing` | O | ✔ | Inicia el emparejamiento (QR/código; solo proveedores con `qrPairing`) |
| POST | `/channels/{id}/disconnect` | O | ✔ | Desconecta el canal |

### 5.2 Miembros y repartidores

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| GET | `/members` | O | — | Lista de miembros y roles |
| POST | `/members/invitations` | O | ✔ | Invita `{email, role: "staff"}` |
| DELETE | `/members/{user_id}` | O | — | Revoca el acceso (inmediato) |
| GET | `/drivers` | O S | — | Repartidores del comercio |
| POST | `/drivers` | O | ✔ | Alta/invitación `{name, email, phone?}` |
| PATCH | `/drivers/{id}` | O | — | `{active}` |

### 5.3 Conversaciones y mensajes

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| GET | `/conversations` | O S | — | Bandeja: filtros `status` (`open`,`needs_manual`,`archived`), `has_unread`, `updated_after` |
| GET | `/conversations/{id}` | O S | — | Cabecera: contacto, pedido abierto, estado |
| GET | `/conversations/{id}/messages` | O S | — | Mensajes en orden cronológico (cursor) |
| GET | `/messages/{id}/media-url` | O S | — | URL firmada de corta vida `{url, expires_at}` del audio/adjunto (nunca ruta pública) |
| POST | `/conversations/{id}/messages` | O S | ✔ | **Saliente.** Solo si `outbound_enabled` (depende de **Q-06**); `202`, se encola `message.outbound.send` |
| POST | `/conversations/{id}/reinterpret` | O S | ✔ | Reejecuta la interpretación IA sobre los mensajes no asociados a un pedido; `202` |
| POST | `/conversations/{id}/orders` | O S | ✔ | Crea un pedido **manual** vacío (`source: "manual"`) a partir de la conversación |
| POST | `/conversations/{id}/read` | O S | — | Marca como leída |

### 5.4 Pedidos

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| GET | `/orders` | O S | — | Filtros: `status`, `created_after`, `fulfillment_type`, `q` |
| GET | `/orders/{id}` | O S | — | Detalle completo (incluye `review` y trazabilidad al lote/mensajes) |
| PATCH | `/orders/{id}` | O S | — | Edita ítems/datos mientras `draft` o `awaiting_review` (`If-Match`); posteriores a `confirmed` solo campos operativos |
| POST | `/orders/{id}/transitions` | O S | ✔ | Cambia el estado (ver matriz 5.4.1) |
| GET | `/orders/{id}/events` | O S | — | Historial de estados y de acciones |
| GET | `/orders/{id}/source` | O S | — | Mensajes y extracción de IA que originaron el borrador (para la revisión humana) |

#### 5.4.1 Transiciones de pedido (propuesta D-07b; definitiva en `docs/04`)

| De → A | Rol | Condiciones |
| --- | --- | --- |
| `draft → awaiting_review` | SYS (worker) | El lote terminó de procesarse |
| `awaiting_review → confirmed` | O S | **Revisión humana explícita**; sin campos esenciales faltantes (si no, `422 order_incomplete`). **La IA nunca** hace esta transición |
| `draft/awaiting_review → rejected` | O S | Descarta el borrador **antes** de confirmar; `reason` opcional (lista corta + nota). Reconciliado por el líder con `docs/02` TO-05/TO-06 |
| `confirmed/preparing/ready → cancelled` | O S | Anula **después** de confirmar; `reason` obligatorio; si hay entrega activa se cancela/retorna en la misma transacción. Bloqueado con entrega en `picked_up`/`in_transit` (docs/02 TO-11) |
| `confirmed → preparing` · `preparing → ready` | O S | — |
| `ready → completed` | O S | Si hay entrega, debe estar `delivered` (o `returned`/cancelada); si es retiro en local, directo |

Cualquier otra combinación ⇒ `409 invalid_state_transition`. Al pasar a `confirmed` con `fulfillment.type = "delivery"` el sistema **crea la entrega** en `unassigned` (docs/02).

### 5.5 Entregas (comercio)

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| GET | `/deliveries` | O S | — | Filtros: `state`, `driver_id`, `active=true` |
| GET | `/deliveries/{id}` | O S | — | Detalle + última posición (solo si activa) |
| POST | `/deliveries/{id}/assign` | O S | ✔ | `{driver_id, mode}`: `offer` (el repartidor acepta; Q-01=Llevi) o `assign` (asignación directa; Q-01=comercio) |
| POST | `/deliveries/{id}/unassign` | O S | ✔ | Quita al repartidor (solo antes de `picked_up`) |
| POST | `/deliveries/{id}/transitions` | O S | ✔ | Acciones del comercio: `failed`, `returned`, cancelación (ver 5.5.1) |
| GET | `/deliveries/{id}/events` | O S | — | Historial |

#### 5.5.1 Transiciones de entrega (propuesta; definitiva en `docs/04`)

| De → A | Rol | Notas |
| --- | --- | --- |
| `unassigned → offered` | O S (vía `assign` con `mode: offer`) | Genera `delivery.offered` para el repartidor |
| `unassigned → accepted` | O S (vía `assign` con `mode: assign`) | Si Q-01 resuelve “repartidor del comercio” |
| `offered → accepted` | D | — |
| `offered → unassigned` | D (rechaza) · SYS (vence) | `reason` |
| `accepted → at_pickup` · `at_pickup → picked_up` | D | `picked_up` exige pedido en `ready` |
| `picked_up → in_transit` | D | Inicia/continúa captura de ubicación |
| `in_transit → delivered` | D | **Detiene** la captura y el acceso a ubicación |
| `at_pickup/picked_up/in_transit → failed` | D · O S | `failure_reason` obligatorio |
| `failed → returned` | D · O S | — |
| `accepted → unassigned` | O S (reasignar) · D (liberar antes de `picked_up`, con motivo) | — |

### 5.6 App del repartidor (`/driver/*`; DTOs reducidos)

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| GET | `/driver/deliveries` | D | — | `?scope=active|history`; solo las propias |
| GET | `/driver/deliveries/{id}` | D | — | Retiro (comercio), destino, notas, ítems resumidos |
| POST | `/driver/deliveries/{id}/transitions` | D | ✔ | `{to, reason?, failure_reason?}` según 5.5.1 |
| POST | `/driver/deliveries/{id}/locations` | D | ✔ (`client_batch_id`) | Lote de puntos; solo entrega **activa y propia** |
| PUT | `/driver/devices/{device_id}` | D | — | Registro de dispositivo y token push. **OPEN:** las notificaciones push no están en `docs/01`; confirmar con PM antes de implementar |

### 5.7 Seguimiento del cliente

| Método | Ruta | Rol | Idem | Descripción |
| --- | --- | --- | :-: | --- |
| POST | `/orders/{id}/tracking-link` | O S | ✔ | Crea (o rota) el enlace; devuelve la URL **una sola vez** |
| DELETE | `/tracking-links/{id}` | O S | — | Revoca de inmediato |
| GET | `/orders/{id}/tracking-link` | O S | — | Metadatos (estado, vencimiento, último acceso); **sin** URL |
| GET | `/public/tracking/{token}` | A | — | Estado público; admite `If-None-Match`; **polling** cada `poll_after_seconds` |

### 5.8 Salud y utilidades

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/healthz` | público | Proceso vivo (sin dependencias) |
| GET | `/readyz` | público (sin detalle) | PostgreSQL y Redis accesibles |
| GET | `/openapi.json` | solo no productivo | Esquema generado |

## 6. Ejemplos de payloads

### 6.1 Pedido (borrador de IA listo para revisión)

`GET /v1/orders/0b1f…` — respuesta `200`:

```json
{
  "id": "0b1f2c64-7d8e-4a52-9a3b-5d2f1c9e8a10",
  "number": "A-1042",
  "status": "awaiting_review",
  "version": 3,
  "source": "ai_draft",
  "conversation_id": "7c1d4e0a-9b2f-4c6d-8e3a-1f5b7a9c2d40",
  "contact": { "id": "c9a0…", "display_name": "Ana", "phone_e164": "+59899123456" },
  "fulfillment": {
    "type": "delivery",
    "address": {
      "text": "Treinta y Tres 120 esquina Sarandí, Tacuarembó",
      "lat": -31.7119,
      "lng": -55.9811,
      "source": "customer_location",
      "confidence": 0.82
    },
    "notes": "Timbre roto, llamar al llegar"
  },
  "items": [
    { "id": "i1", "name": "Muzzarella grande", "quantity": 2, "unit_price_minor": 45000, "notes": "sin cebolla", "confidence": 0.93, "catalog_item_id": null },
    { "id": "i2", "name": "Coca-Cola 1.5 L", "quantity": 1, "unit_price_minor": 12000, "notes": null, "confidence": 0.71, "catalog_item_id": null }
  ],
  "totals": { "currency": "UYU", "subtotal_minor": 102000, "delivery_fee_minor": 8000, "total_minor": 110000 },
  "payment": { "method": "cash", "informational": true, "change_for_minor": 200000 },
  "review": {
    "needs_review_reasons": ["low_confidence_item", "address_from_message_text"],
    "missing_fields": [],
    "source_batch_id": "5e8f0c1a-3b7d-4a9e-b1c2-0d4e6f8a1b3c"
  },
  "created_at": "2026-11-27T14:02:51Z",
  "updated_at": "2026-11-27T14:03:22Z"
}
```

Los precios y el catálogo dependen de `docs/04` y de la decisión de producto sobre catálogo (`catalog_item_id` queda nulo en el MVP si no hay catálogo cargado). **Pendiente.**

### 6.2 Confirmar un pedido (revisión humana)

```http
POST /v1/orders/0b1f2c64-7d8e-4a52-9a3b-5d2f1c9e8a10/transitions
Authorization: Bearer <jwt>
Idempotency-Key: 6f1b5c1e-3d3c-4c58-9a7e-2f9b1a0d7e11
If-Match: "3"
Content-Type: application/json

{ "to": "confirmed" }
```

Respuesta `200`:

```json
{
  "id": "0b1f2c64-7d8e-4a52-9a3b-5d2f1c9e8a10",
  "status": "confirmed",
  "version": 4,
  "delivery": { "id": "d7a1…", "state": "unassigned" }
}
```

Con datos esenciales faltantes (`422`):

```json
{
  "type": "https://api.llevi.example/problems/order-incomplete",
  "title": "Order is incomplete",
  "status": 422,
  "code": "order_incomplete",
  "request_id": "req_01JD3Y8Q2K7M9",
  "errors": [ { "field": "fulfillment.address", "code": "required", "message": "delivery address is required" } ]
}
```

### 6.3 Asignar un repartidor

```http
POST /v1/deliveries/d7a1…/assign
Idempotency-Key: 2a4c9d3e-…
Content-Type: application/json

{ "driver_id": "e3b0…", "mode": "assign" }
```

`200 → { "id": "d7a1…", "state": "accepted", "driver": { "id": "e3b0…", "first_name": "Martín" }, "version": 2 }`

### 6.4 Lote de ubicación del repartidor

```http
POST /v1/driver/deliveries/d7a1…/locations
Idempotency-Key: 9b2e…
Content-Type: application/json

{
  "client_batch_id": "9b2e5f10-6a3c-4d7b-8a1e-0c9d4f3b2a11",
  "points": [
    { "lat": -31.71201, "lng": -55.98102, "accuracy_m": 8.5, "speed_mps": 6.2, "recorded_at": "2026-11-27T14:20:05Z" },
    { "lat": -31.71234, "lng": -55.98071, "accuracy_m": 7.9, "speed_mps": 6.8, "recorded_at": "2026-11-27T14:20:15Z" }
  ]
}
```

- Máx. 50 puntos por lote; se rechazan puntos con `recorded_at` de más de 10 minutos de antigüedad **[propuesta]**.
- Respuesta `200`: `{ "accepted": 2, "tracking_active": true }`.
- Entrega no activa o ajena: `409 delivery_not_active` con `{ "stop_tracking": true }` ⇒ **la app debe detener la captura** (ARQ-12).

### 6.5 Crear enlace de seguimiento

`POST /v1/orders/0b1f…/tracking-link` → `201`:

```json
{
  "id": "t1a2…",
  "url": "https://t.llevi.example/s/Kq3v…43chars…",
  "expires_at": "2026-11-28T18:00:00Z",
  "revealed_once": true
}
```

El token **solo se muestra en esta respuesta**; en base queda su hash (ARQ-05b). Copiarlo de nuevo implica **rotar** (el enlace anterior deja de funcionar). Si se necesita volver a mostrarlo sin rotar hace falta guardar el token cifrado: **OPEN-ARQ-H** (compromiso entre comodidad y exposición ante una filtración de base; decide seguridad/PM).

### 6.6 Consulta pública del seguimiento

`GET /v1/public/tracking/Kq3v…` — `200`:

```json
{
  "order": { "number": "A-1042", "status_public": "on_the_way" },
  "merchant": { "name": "Pizzería Ejemplo" },
  "delivery": {
    "state_public": "in_transit",
    "eta_minutes": 12,
    "driver": { "first_name": "Martín" },
    "position": { "lat": -31.7123, "lng": -55.9807, "updated_at": "2026-11-27T14:20:15Z" }
  },
  "poll_after_seconds": 15,
  "expires_at": "2026-11-28T18:00:00Z"
}
```

Reglas de contenido:

- `status_public`: `received | confirmed | preparing | ready | on_the_way | delivered | cancelled` (mapeo desde los estados internos; **no** se exponen estados internos como `awaiting_review` o `failed`).
- `delivery.position` **solo** existe mientras la entrega está activa (`accepted … in_transit`); si no, el campo se omite.
- **Nunca** aparecen: teléfono del cliente/repartidor, dirección completa, datos de otros pedidos, ítems ni importes (si UX los pide se evalúa aparte, `OPEN-ARQ-E`).
- Cabeceras: `Cache-Control: no-store`, `Referrer-Policy: no-referrer`, `X-Robots-Tag: noindex`, `ETag` para `If-None-Match` (`304`).
- Token inexistente/vencido/revocado ⇒ `404 not_found` **idéntico** en los tres casos.

## 7. Webhook entrante genérico de mensajería

`POST /v1/webhooks/messaging/{provider}[/{channel_ref}]` — `provider ∈ {evolution, meta_cloud, fake}`.

- **Sin** autenticación de usuario: la autenticidad la verifica el adaptador del proveedor (`03` ARQ-09). `channel_ref` = id del canal de Llevi cuando el proveedor admite una URL por canal (Evolution); para proveedores con un webhook único por aplicación (Meta) el adaptador resuelve el canal desde el payload (p. ej. `phone_number_id`).
- Meta además exige un `GET` de verificación del webhook (*challenge*) en la misma ruta base **[S: confirmar con la doc de Meta al implementar]**.

**Secuencia del handler (en este orden, sin lógica de negocio):**

1. Leer el cuerpo **crudo** (tope de tamaño; `413` si lo excede).
2. Resolver el canal y **verificar autenticidad** (Meta: HMAC-SHA256 del cuerpo crudo con el *app secret* contra `X-Hub-Signature-256`, comparación en tiempo constante **[V]**; Evolution: mecanismo a confirmar en `docs/05`, `VALIDATION_PENDING`; `fake`: firma de prueba). Falla ⇒ `401` y **no** se persiste nada del cuerpo.
3. `INSERT … ON CONFLICT DO NOTHING` en `inbound_events` (`channel_id`, `external_event_id`, `raw_payload`, `received_at`, `status = 'received'`).
4. Si el evento es nuevo, encolar `message.inbound.process` (si el encolado falla, **igual se responde 200**: el reconciliador lo recupera).
5. Responder rápido.

**Respuestas:**

| HTTP | Cuerpo | Significado |
| --- | --- | --- |
| 200 | `{"status":"accepted","event_id":"…"}` | Persistido y encolado (o pendiente de reconciliar) |
| 200 | `{"status":"duplicate"}` | Ya recibido; no se crea nada nuevo |
| 200 | `{"status":"ignored"}` | Evento de tipo no relevante (p. ej. *presence*), igualmente persistido o descartado según política |
| 401 | problem+json | Firma/secreto inválido |
| 404 | problem+json | Canal desconocido |
| 413 | problem+json | Cuerpo excesivo |
| 429 | problem+json + `Retry-After` | Abuso evidente |
| 503 | problem+json | PostgreSQL no disponible: **el proveedor debe reintentar** (comportamiento de Evolution: **[S]** no verificado) |

Regla: el handler **nunca** devuelve 5xx por errores de negocio o de contenido (esos se registran y se manejan en el worker).

## 8. Esquemas de recursos clave (resumen)

> Tipos en notación TypeScript ilustrativa; la fuente de verdad serán los esquemas Zod de `packages/contracts`.

```ts
type OrderStatus = 'draft' | 'awaiting_review' | 'confirmed' | 'preparing' | 'ready'
                 | 'completed' | 'cancelled' | 'rejected';           // PROPOSED (D-07b)
type DeliveryState = 'unassigned' | 'offered' | 'accepted' | 'at_pickup' | 'picked_up'
                   | 'in_transit' | 'delivered' | 'failed' | 'returned'; // PROPOSED (D-07b)
type Role = 'owner' | 'staff' | 'driver';

interface ProblemJson { type: string; title: string; status: number; code: string;
  detail?: string; request_id: string; errors?: { field: string; code: string; message: string }[] }

interface Page<T> { data: T[]; page: { next_cursor: string | null; has_more: boolean } }
```

## 9. Eventos Realtime (hacia panel y app del repartidor)

**Mecanismo (ARQ-06):** Supabase Realtime, **Broadcast sobre canales privados**; los emiten **triggers de la base** al confirmarse la transacción (`realtime.broadcast_changes` / `realtime.send`) **[V]**. El cliente se suscribe con `supabase.channel(topic, { config: { private: true } })` y `supabase.realtime.setAuth()` **[V]**. El acceso se decide por RLS sobre `realtime.messages` **[V]**.

**Tópicos y autorización:**

| Tópico | Quién puede suscribirse | Regla (ilustrativa) |
| --- | --- | --- |
| `merchant:{merchant_id}` | owner, staff del comercio | `app.is_member(split_part(topic,':',2)::uuid, array['owner','staff'])` |
| `driver:{user_id}` | solo ese repartidor | `topic = 'driver:' \|\| (select auth.uid())::text` |
| *(no hay canal para el cliente final: usa polling, ARQ-06)* | — | — |

```sql
-- illustrative only
create policy realtime_merchant_topic on realtime.messages
  for select to authenticated
  using ( realtime.topic() like 'merchant:%'
          and app.is_member( split_part(realtime.topic(), ':', 2)::uuid, array['owner','staff'] ) );
```

**Sobre (envelope) común:**

```json
{
  "schema_version": 1,
  "event_id": "evt_01JD3Z0A7C",
  "type": "order.status_changed",
  "occurred_at": "2026-11-27T14:05:10Z",
  "merchant_id": "…",
  "entity": { "type": "order", "id": "0b1f…" },
  "data": { "from": "awaiting_review", "to": "confirmed", "version": 4 }
}
```

Reglas: **evento = aviso + ids + campos mínimos**; el cliente vuelve a consultar el detalle por el API/RLS. Los clientes deben tolerar **duplicados y desorden** (usar `version`/`occurred_at`) y **reconciliar** al reconectar (re-lista de la bandeja). Tamaño máx. del payload: 256 KB en Free / 3 MB en Pro **[V]**; los nuestros son de pocos KB.

**Catálogo de eventos:**

| `type` | Tópico | `data` (mínimo) | Disparador |
| --- | --- | --- | --- |
| `conversation.message_received` | merchant | `conversation_id`, `message_id`, `kind` (`text`/`audio`/`location`/…) | Mensaje normalizado guardado |
| `conversation.updated` | merchant | `conversation_id`, `needs_manual`, `unread_count` | Cambio de estado de la conversación |
| `order.created` | merchant | `order_id`, `source`, `status` | Borrador creado (IA o manual) |
| `order.updated` | merchant | `order_id`, `version`, `changed` (lista de campos) | Edición |
| `order.status_changed` | merchant | `order_id`, `from`, `to`, `version` | Transición |
| `delivery.created` | merchant | `delivery_id`, `order_id`, `state` | Al confirmar un pedido con envío |
| `delivery.status_changed` | merchant | `delivery_id`, `from`, `to`, `version` | Transición |
| `delivery.position` | merchant | `delivery_id`, `lat`, `lng`, `recorded_at` | Con *throttle* (≈ 1 cada 5 s) y **solo** si activa |
| `channel.status_changed` | merchant | `channel_id`, `state` (`connected`/`connecting`/`disconnected`/`banned`/`unknown`) | Cambio de conexión de WhatsApp |
| `delivery.offered` | driver | `delivery_id` | Se ofrece una entrega (Q-01) |
| `delivery.assigned` | driver | `delivery_id` | Asignación directa |
| `delivery.unassigned` | driver | `delivery_id`, `reason` | Se retira la entrega |
| `delivery.cancelled` | driver | `delivery_id` | Pedido/entrega cancelados |
| `delivery.updated` | driver | `delivery_id`, `version` | Cambió algo relevante (notas, dirección) |

## 10. Eventos internos (API ⇄ workers) y evento normalizado de mensaje

### 10.1 Jobs (BullMQ) — carga útil mínima

Reglas: solo **ids** y metadatos; **sin PII ni contenido** (los payloads de BullMQ se guardan en claro en Redis **[V]**); todos llevan `schema_version`, `request_id`/`correlation_id` y son idempotentes.

| Job | Payload | Notas |
| --- | --- | --- |
| `message.inbound.process` | `{ event_id, channel_id }` | `jobId = event_id` |
| `message.media.fetch` | `{ message_id }` | Descarga → Storage |
| `message.audio.transcribe` | `{ message_id }` | — |
| `conversation.batch.close` | `{ conversation_id }` | **Debounce:** `deduplication {id: conversation:{id}, ttl, extend: true, replace: true}` + `delay`; `replace` sobrescribe el job, por eso **solo** lleva `conversation_id` y el worker lee de PostgreSQL todo lo pendiente |
| `order.draft.extract` | `{ batch_id }` | — |
| `message.outbound.send` | `{ outbound_message_id }` | Solo con Q-06 |
| `reconcile.inbox` | `{}` | Programado cada minuto |
| `channel.health.check` | `{ channel_id }` | Programado |
| `retention.sweep` | `{ policy }` | Diario |
| `tracking.link.expire` | `{}` | Programado |

### 10.2 `InboundMessageEvent` v1 (evento interno normalizado)

Lo produce `MessagingProvider.normalizeInbound` en el **worker**. Es el único contrato que el dominio conoce, sea cual sea el proveedor.

```json
{
  "schema_version": 1,
  "event_id": "5c0e5b0a-7f0a-4f6b-9d0e-1c2d3e4f5a6b",
  "kind": "message",
  "provider": "evolution",
  "channel_id": "3d6b0f5e-0c1d-4e2a-9a8b-7c6d5e4f3a2b",
  "merchant_id": "9a8b7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "external_event_id": "3EB0A1B2C3D4E5F6",
  "external_message_id": "3EB0A1B2C3D4E5F6",
  "external_chat_id": "59899123456@s.whatsapp.net",
  "sender": { "external_contact_id": "59899123456@s.whatsapp.net", "phone_e164": "+59899123456", "display_name": "Ana" },
  "direction": "inbound",
  "type": "audio",
  "text": null,
  "audio": { "mime_type": "audio/ogg; codecs=opus", "duration_s": 14, "media_ref": { "kind": "provider_media_id", "value": "…" } },
  "location": null,
  "quoted_external_message_id": null,
  "sent_at": "2026-11-27T14:01:47Z",
  "received_at": "2026-11-27T14:01:49Z",
  "raw_ref": "inbound_events:5c0e5b0a-…"
}
```

- `type ∈ text | audio | location | image | document | video | sticker | reaction | unsupported`.
- Ejemplo de `location`: `{ "lat": -31.7119, "lng": -55.9811, "name": null, "address": null }`.
- `external_event_id` es la **clave de idempotencia**; `external_message_id` identifica el mensaje (pueden coincidir).
- Los identificadores del ejemplo de Evolution son **ilustrativos**: el formato real lo confirma `docs/05` **[S]**.
- `kind: "channel"` modela eventos que **no** son mensajes: `{ kind: "channel", type: "connection_update" | "delivery_receipt", … }` (estado de conexión, recibos), que alimentan `channel.status_changed` y los recibos de salientes.

### 10.3 Borrador estructurado de IA (`AiDraftOrder` v1, resumen)

Salida validada con esquema antes de persistir (`03` ARQ-13): `items[]`, `fulfillment`, `payment`, `notes`, y por campo `confidence` (0–1) más `missing_fields[]` y `needs_review_reasons[]`. Se guarda como borrador en `awaiting_review`; **no** puede contener ni provocar una confirmación. Forma definitiva: `docs/05` + `docs/04`.

## 11. Versionado y evolución

- Contratos fuente: esquemas Zod en `packages/contracts`; se genera OpenAPI y los tipos de los clientes.
- **Pruebas de contrato** en CI: el cliente web/móvil y el API se compilan contra los mismos esquemas; un cambio incompatible rompe el *build*.
- Eventos: `schema_version` por tipo; los consumidores ignoran campos desconocidos; versiones viejas se soportan ≥ 90 días.
- Mientras `docs/04` no esté cerrado, **estos nombres pueden cambiar sin aviso**; después se congela `/v1`.

## 12. Matriz de autorización por endpoint (resumen)

| Grupo | owner | staff | driver | anónimo | Notas |
| --- | :-: | :-: | :-: | :-: | --- |
| `/me` | ✔ | ✔ | ✔ | — | |
| `/merchant` (PATCH) · `/channels` (escritura) · `/members` · `/drivers` (escritura) | ✔ | — | — | — | Administración |
| `/channels` (lectura) · `/drivers` (lectura) | ✔ | ✔ | — | — | |
| `/conversations`, `/messages/{id}/media-url`, `/orders`, `/deliveries` (lectura y acciones del comercio) | ✔ | ✔ | — | — | Siempre limitado al `merchant_id` del principal |
| `/driver/*` | — | — | ✔ | — | Solo entregas **propias** |
| `/orders/{id}/tracking-link` · `/tracking-links/{id}` | ✔ | ✔ | — | — | |
| `/public/tracking/{token}` | — | — | — | ✔ | Token vigente |
| `/webhooks/messaging/*` | — | — | — | — | Autenticidad del proveedor |
| `/healthz`, `/readyz` | público | | | | |

## 13. Pendientes para cerrar este documento

1. **`docs/04` (Backend):** nombres y tipos definitivos, `version` por tabla, campos esenciales para `order_incomplete`, catálogo (¿existe en el MVP?), identificadores de contacto.
2. **`docs/05` (Integraciones/IA):** autenticidad y payloads reales de Evolution, descarga de medios, reintentos del proveedor, esquema final del borrador de IA.
3. **PM/UX:** Q-01 (modelo de repartidor ⇒ `offer`/`assign`), Q-06 (saliente), Q-07 (moneda/pagos/zona), expiración del enlace, qué datos ve el cliente y el repartidor (`OPEN-ARQ-E`), notificaciones push (¿entran en el MVP?), ventana de debounce (`OPEN-ARQ-D`).
4. **Seguridad (Fase 2):** revisión del esquema de enlaces de seguimiento (`OPEN-ARQ-H`) y de los límites de uso.
5. **Verificación pendiente:** reintentos de proveedores ante respuestas no-2xx; *handshake* de verificación del webhook de Meta.

## 14. Fuentes (consultadas 2026-11-27)

- Supabase — Realtime Broadcast y autorización con RLS: <https://supabase.com/docs/guides/realtime/broadcast>, <https://supabase.com/docs/guides/realtime/authorization>; límites: <https://supabase.com/docs/guides/realtime/limits> **[V]**.
- Supabase — Claves de API (`apikey`, publicable/secreta): <https://supabase.com/docs/guides/getting-started/api-keys> **[V]**.
- BullMQ — Deduplicación/debounce y *production checklist*: <https://docs.bullmq.io/guide/jobs/deduplication>, <https://docs.bullmq.io/guide/going-to-production> **[V]**.
- Meta — Webhooks de WhatsApp, firma `X-Hub-Signature-256`: <https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint> **[V]**.
- RFC 9457 (Problem Details for HTTP APIs) — estándar referenciado para el formato de error; no se re-leyó hoy **[S]**.
- Evolution API — sin documentación oficial verificada (ver `03` §15).
