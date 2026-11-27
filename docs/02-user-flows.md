# 02 — Flujos de usuario

> Versión 0.2. Reemplaza el esqueleto v0.1 y el borrador de estados en español. Autor: UX/UI. Todo lo que no esté marcado `CONFIRMED` es una propuesta del equipo y **no es requisito** hasta que el líder y el usuario lo confirmen en `docs/08-decisions-and-open-questions.md`.
>
> Etiquetas: `CONFIRMED` (lo confirmó el usuario) · `PROPOSED` (propuesta del equipo) · `VALIDATION_PENDING` (requiere prueba/investigación) · `OPEN` (pregunta sin resolver).
> Los nombres de estados y enums van en inglés (`snake_case`); el texto que ve la persona va en español rioplatense.
> Las pantallas a las que se refiere cada flujo están en `docs/11-ux-specification.md` (IDs `P-xx` panel, `D-xx` repartidor, `C-xx` cliente) y en `design/wireframes/`.

## 0. Reglas que ya están acordadas

| Regla | Estado |
| --- | --- |
| Llevi no es un marketplace; WhatsApp es canal de entrada; el panel es el centro operativo | `CONFIRMED` (D-01, CLAUDE.md) |
| La IA produce **borradores**; una persona revisa y confirma. Nunca se confirma automáticamente | `CONFIRMED` (D-04) |
| Un pedido no se confirma con datos esenciales faltantes | acordado (principio de v0.1); **qué es "esencial" es `PROPOSED`** (§2.3) |
| Pedido y entrega son ciclos de vida separados | `CONFIRMED` (D-07) |
| El comercio trabaja tanto desde WhatsApp como desde la bandeja de Llevi | `CONFIRMED` (D-13 según `docs/15`) |
| El audio puede fallar sin bloquear el trabajo manual | acordado |
| El sistema informa cuando WhatsApp o el GPS se desconectan | acordado |
| El enlace de seguimiento usa un token no adivinable y no expone datos privados; la ubicación no queda expuesta cuando la entrega ya no está activa | `CONFIRMED` (CLAUDE.md) |
| La captura de ubicación del repartidor se detiene al terminar la entrega | `CONFIRMED` (CLAUDE.md) |
| Mensaje entrante duplicado no puede crear dos pedidos | `CONFIRMED` (CLAUDE.md) |

## 1. Actores y roles

| Actor | Rol en el sistema | Herramienta | Puede... |
| --- | --- | --- | --- |
| `owner` | Dueño/a del comercio | Panel web | Todo lo de `staff` + configuración, conexión de WhatsApp, equipo y repartidores |
| `staff` | Personal del comercio (cajero/a, encargado/a) | Panel web | Operar bandeja, pedidos y entregas; **no** cambia configuración ni conexión de WhatsApp (`PROPOSED`) |
| `driver` | Repartidor | App móvil | Ver **solo** sus entregas; cambiar el estado de sus entregas; compartir GPS mientras la entrega está activa |
| `customer` | Cliente final | WhatsApp + web de seguimiento | Escribir por WhatsApp; ver el seguimiento. **No** ejecuta transiciones en el MVP (`PROPOSED`: pedir cancelación o cambios se hace por WhatsApp y lo ejecuta el comercio) |
| `system` | Webhook, workers, IA | — | Crear borradores, crear entregas, cerrar pedidos por entrega completada. **Nunca** confirma un pedido (`CONFIRMED`, D-04) |

Cuestión abierta que condiciona el rol `driver`: ¿los repartidores son del comercio o de Llevi? (`OPEN`, Q-01). Los flujos contemplan los dos modelos con un ajuste `assignment_mode` (`PROPOSED`):

- `direct`: el comercio asigna y el repartidor ya queda comprometido (la entrega pasa de `unassigned` a `accepted`; no hay `offered`). Pensado para repartidores propios del comercio.
- `offer`: el comercio ofrece y el repartidor acepta o rechaza (`unassigned` → `offered` → `accepted`). Pensado para repartidores que no dependen del comercio.

## 2. Estados (`PROPOSED`, base común del equipo; D-07b sigue "propuesta inicial, validación pendiente")

> Esta lista **reemplaza** al borrador en español de la v0.1. El backend es quien valida las transiciones (`docs/04`, pendiente); lo de acá es lo que la UX necesita y espera. Resumen visual: `design/wireframes/07-estados-pedido-entrega.svg`.

### 2.1 Pedido (`order.status`)

| Estado | Significado | ¿Terminal? |
| --- | --- | --- |
| `draft` | Existe el pedido pero todavía no está listo para revisar (se está acumulando/interpretando, o se cargó manualmente y no se terminó) | no |
| `awaiting_review` | Borrador listo; espera que una persona lo revise y lo confirme | no |
| `confirmed` | Una persona lo confirmó. Es un compromiso con el cliente | no |
| `preparing` | El comercio lo está preparando | no |
| `ready` | Listo para retirar (por el cliente o por el repartidor) | no |
| `completed` | Entregado al cliente o retirado por el cliente | sí |
| `cancelled` | Cancelado **después de confirmarlo** (por el comercio, a pedido del cliente o por entrega fallida) | sí |
| `rejected` | El comercio descartó el borrador sin llegar a confirmarlo (no es un pedido válido, no puede atenderlo, era spam) | sí |

### 2.2 Entrega (`delivery.status`)

Solo existe para pedidos con `fulfillment_type = delivery` ya confirmados. Los pedidos para retirar en el local no tienen entrega.

| Estado | Significado | ¿Terminal? |
| --- | --- | --- |
| `unassigned` | Creada al confirmar el pedido; nadie la tiene | no |
| `offered` | Ofrecida a un repartidor (solo en `assignment_mode = offer`) | no |
| `accepted` | Un repartidor se comprometió (en `direct`, queda así al asignar) | no |
| `at_pickup` | El repartidor avisa que llegó al comercio (paso opcional) | no |
| `picked_up` | El repartidor tiene el pedido | no |
| `in_transit` | En camino al cliente | no |
| `delivered` | Entregada al cliente | sí |
| `failed` | No se pudo entregar (con motivo obligatorio) | no: sigue a `returned` o a un reintento (`unassigned`) |
| `returned` | El pedido volvió al comercio tras una entrega fallida | sí |
| `cancelled` (extensión, ver nota) | La entrega se cerró antes del retiro porque se canceló el pedido | sí |

**Nota de brecha (`PROPOSED`, a resolver por el líder/backend):** la lista base del equipo no tiene un estado terminal para "la entrega se cerró porque el pedido se canceló antes del retiro". Se propone agregar `cancelled` a entrega. Alternativa sin ampliar la lista: usar `failed` con `failure_reason = order_cancelled`, a costa de mezclar un fallo operativo con una decisión del comercio y ensuciar las métricas. La UX funciona con cualquiera de las dos; la matriz de abajo usa `cancelled`.

**Ubicación del repartidor — ventanas** (`VALIDATION_PENDING`, D-08, a validar en dispositivo real):

| Quién | Ve la ubicación cuando la entrega está en | Fundamento |
| --- | --- | --- |
| Captura en la app del repartidor | `accepted`, `at_pickup`, `picked_up`, `in_transit` ("entrega activa") | `CONFIRMED` que se detiene al terminar; qué estados cuentan es `PROPOSED` |
| Comercio (panel) | los mismos cuatro | `PROPOSED` |
| Cliente (seguimiento) | solo `picked_up` e `in_transit`, con precisión reducida | `PROPOSED`; regla de no exponer fuera de entrega activa es `CONFIRMED` |

### 2.3 Datos esenciales para confirmar un pedido (`PROPOSED`; confirmar con PM en `docs/10`)

| Dato | ¿Bloquea la confirmación? | Notas |
| --- | --- | --- |
| Al menos 1 ítem con cantidad ≥ 1 | Sí | Texto libre o producto de menú si existe (`OPEN`: ¿hay catálogo en el MVP? `docs/01` no lo menciona) |
| Modalidad (`delivery` / `pickup`) | Sí | La IA puede inferirla; si no, queda "Falta" |
| Dirección **o** ubicación (solo en `delivery`) | Sí | Una ubicación compartida por WhatsApp alcanza; con texto de dirección alcanza |
| Forma de pago (informativa: efectivo / transferencia / tarjeta / otra) | Sí (`PROPOSED`) | Solo informativa, no se cobra desde Llevi (`OPEN`, Q-07). Le dice al repartidor si tiene que cobrar |
| Teléfono del cliente | Sí, pero siempre viene del canal | Si el canal es manual, se pide a mano |
| Nombre del cliente | No | Se completa con el nombre de perfil de WhatsApp si existe |
| Notas, hora pedida, importe total | No | El total es opcional si no hay catálogo; el panel no calcula lo que no sabe |

Campos que la IA marca como dudosos (`uncertain`) y son esenciales: no bloquean por existir, pero **exigen un "Revisado" explícito** antes de confirmar (§F5). `PROPOSED`; validar en el piloto si el costo en tiempo es aceptable.

### 2.4 Matriz de transiciones del pedido (`PROPOSED`)

Roles: `owner`, `staff`, `driver`, `system`. "Staff*" = `owner` o `staff`.

| ID | Transición | Quién | Condición / validación en servidor | Efectos |
| --- | --- | --- | --- | --- |
| TO-01 | (nada) → `draft` | `system` (acumulación de mensajes) o Staff* (pedido manual) | Una sola conversación abierta por borrador (invariante); idempotente por id de mensaje | Crea el pedido con `origin = whatsapp \| manual` |
| TO-02 | `draft` → `awaiting_review` | `system` | Terminó la interpretación (completa, parcial o fallida: si falló, el borrador queda vacío con marcas) | Notifica al panel (realtime, sonido opcional) |
| TO-03 | `draft` → `confirmed` | Staff* | **Solo `origin = manual`.** Mismas validaciones que TO-04. La IA/`system` nunca | Igual que TO-04 |
| TO-04 | `awaiting_review` → `confirmed` | Staff* | Esenciales completos (§2.3); esenciales dudosos marcados como revisados; el servidor revalida (no confía en el cliente) | Registra `confirmed_by` y hora; si `delivery` crea la entrega (`unassigned`); genera el token de seguimiento; dispara aviso al cliente según Q-06 |
| TO-05 | `awaiting_review` → `rejected` | Staff* | Motivo opcional (lista corta + nota) | Cierra el borrador; no genera entrega ni seguimiento |
| TO-06 | `draft` → `rejected` | Staff* | Idem | Descartar borrador |
| TO-07 | `confirmed` → `preparing` | Staff* | — | Actualiza seguimiento del cliente |
| TO-08 | `preparing` → `ready` | Staff* | — | Si hay repartidor asignado, le llega el aviso "listo para retirar" |
| TO-09 | `confirmed` → `ready` | Staff* | `OPEN`: atajo para comercios que no usan "en preparación" | Idem TO-08 |
| TO-10 | `ready` → `completed` | Staff* (retiro en local: "Retirado por el cliente") **o** `system` (al pasar la entrega a `delivered`) | En `delivery`, el comercio no puede cerrarlo a mano mientras la entrega está activa (`PROPOSED`) | Cierra el seguimiento |
| TO-11 | `confirmed` / `preparing` / `ready` → `cancelled` | Staff* | Motivo **obligatorio**. Bloqueado si la entrega está en `picked_up` o `in_transit` (hay que resolver la entrega primero: `failed` → `returned`) | Si la entrega está en `unassigned/offered/accepted/at_pickup` se cierra (TD-12); avisa al repartidor; el seguimiento muestra "Cancelado" |
| TO-12 | `preparing` → `confirmed`; `ready` → `preparing` | Staff* | Deshacer un paso por error. Bloqueado si la entrega está en `picked_up`+ | Auditoría |

Terminales: `completed`, `cancelled`, `rejected`. Desde un terminal no se vuelve atrás (un error se corrige creando un pedido nuevo).

### 2.5 Matriz de transiciones de la entrega (`PROPOSED`)

| ID | Transición | Quién | Condición / validación en servidor | Efectos |
| --- | --- | --- | --- | --- |
| TD-01 | (nada) → `unassigned` | `system` | Al ejecutarse TO-03/TO-04 con `fulfillment_type = delivery` | Aparece en "Sin asignar"; chip `warning` si el pedido ya está `ready` |
| TD-02 | `unassigned` → `offered` | Staff* | `assignment_mode = offer`; el repartidor está activo en el comercio | Push al repartidor; arranca el vencimiento de la oferta (tiempo `OPEN`) |
| TD-03 | `unassigned` → `accepted` | Staff* | `assignment_mode = direct` | Push al repartidor; entrega visible en su app |
| TD-04 | `offered` → `accepted` | `driver` (el ofrecido) | La oferta sigue vigente | Se activa la captura de ubicación |
| TD-05 | `offered` → `unassigned` | `driver` (rechaza) o `system` (vence) o Staff* (retira la oferta) | Motivo opcional al rechazar | Alerta al comercio "Ofrecida y rechazada/vencida": hay que elegir otro |
| TD-06 | `accepted` → `unassigned` | Staff* (reasigna) o `driver` (libera antes del retiro, con motivo) | El `driver` solo mientras no esté `picked_up`. `OPEN`: si en `direct` el repartidor puede liberar | Corta la captura de ubicación; alerta al comercio |
| TD-07 | `accepted` → `at_pickup` | `driver` | Paso opcional ("Llegué al local") | Aviso al comercio |
| TD-08 | `accepted` / `at_pickup` → `picked_up` | `driver`; o Staff* "en nombre del repartidor" (si el teléfono falla) | `order.status = ready` | Seguimiento del cliente pasa a "En camino". La acción en nombre de otro queda en auditoría |
| TD-09 | `picked_up` → `in_transit` | `driver` | — | Se habilita el mapa del cliente (ubicación aproximada) |
| TD-10 | `in_transit` → `delivered` | `driver` | Confirmación deliberada ("mantener para confirmar") | `order` → `completed` (TO-10); **se detiene la captura**; el mapa del cliente deja de existir |
| TD-11 | `picked_up` / `in_transit` → `failed` | `driver` | Motivo **obligatorio**: cliente no responde, dirección incorrecta, cliente rechazó, accidente/imprevisto, otro | **Se detiene la captura**; alerta al comercio; el pedido queda en `ready` con alerta |
| TD-12 | `unassigned` / `offered` / `accepted` / `at_pickup` → `cancelled` | `system` (por TO-11) | Extensión propuesta, ver nota de §2.2 | Corta la captura; avisa al repartidor |
| TD-13 | `failed` → `returned` | `driver` ("Devolví el pedido") o Staff* (confirma que lo recibió) | — | El comercio decide cancelar el pedido (TO-11) |
| TD-14 | `failed` → `unassigned` | Staff* | Reintento. El contador de intentos sube | Nueva asignación posible; el seguimiento al cliente vuelve a "Preparando/Listo" con mensaje neutro |

Terminales: `delivered`, `returned`, `cancelled`.

### 2.6 Qué ejecuta cada rol (resumen)

| Rol | Pedido | Entrega |
| --- | --- | --- |
| `owner` / `staff` | TO-01 (manual), TO-03…TO-09, TO-10 (retiro), TO-11, TO-12 | TD-02, TD-03, TD-05 (retirar oferta), TD-06 (reasignar), TD-08 (en nombre del repartidor), TD-13 (confirmar recepción), TD-14 |
| `driver` | — (ninguna) | TD-04, TD-05 (rechazar), TD-06 (liberar), TD-07…TD-11, TD-13 |
| `system` | TO-01 (WhatsApp), TO-02, TO-10 (por entrega) | TD-01, TD-05 (vencimiento), TD-12 |
| `customer` | — (ninguna en el MVP) | — |

---

## F1 — Alta y configuración de un comercio

- **Actor:** `owner`. En el piloto, asistido por el equipo de Llevi (`PROPOSED`; depende de Q-05: quién escanea el QR). El asistente se diseña para poder pasar a autoservicio sin rehacerlo.
- **Disparador:** invitación del equipo (piloto) o registro propio (futuro, `OPEN`). Método de ingreso (correo + contraseña, enlace mágico, etc.): `OPEN`.
- **Precondiciones:** el comercio existe como `merchant`; el `owner` aceptó la invitación.
- **Qué ve el actor** (pantalla `P-02`, asistente con lista de pasos que se puede retomar):
  1. **Cuenta:** ingreso y verificación.
  2. **Datos del comercio:** nombre, dirección de retiro (con ubicación en el mapa si hay proveedor, D-09), teléfono de contacto, zona horaria y moneda (`OPEN`, Q-07; valores por defecto sugeridos: `America/Montevideo`, UYU, **a confirmar**).
  3. **Conectar WhatsApp** → F2. Se puede **omitir**: el panel funciona sin WhatsApp cargando pedidos a mano (`PROPOSED`), pero se avisa que la bandeja queda vacía.
  4. **Equipo y repartidores:** invitar a `staff`; dar de alta repartidores (nombre + teléfono o correo; el repartidor recibe un enlace de invitación). Elegir cómo se asignan las entregas (`assignment_mode`; `OPEN`, Q-01).
  5. **Probar:** "Mandá un mensaje de prueba a tu WhatsApp y mirá cómo aparece acá." Llevi no promete que funcione con cualquier número (CLAUDE.md): el texto habla de "el número de tu comercio" y menciona que el piloto es con comercios seleccionados.
- **Qué cambia en el sistema:** crea `merchant` (`merchant_id`), membresía `owner`, configuración (zona horaria, moneda, `assignment_mode`), invitaciones y altas de repartidores, y un indicador de avance del asistente. Todo registro posterior lleva `merchant_id` (RLS).
- **Si falla:**
  - Invitación vencida o ya usada → pantalla "Pedile al equipo de Llevi una invitación nueva"; no revela si el correo existe.
  - Datos inválidos → error en el campo, sin perder lo escrito.
  - Abandona a mitad → la lista de pasos queda guardada; la primera pantalla del panel muestra "Te faltan 2 pasos".
  - Falla el mapa/geocodificación (D-09) → se acepta la dirección como texto y se avisa que no se pudo ubicar.
- **Pendiente:** menú/catálogo de productos (`OPEN`): no está en `docs/01`; condiciona qué ve la IA al interpretar y cómo se calcula el total.

## F2 — Conexión de WhatsApp

- **Actor:** `owner` (no `staff`, `PROPOSED`).
- **Disparador:** paso 3 del asistente (F1) o `Configuración → WhatsApp`; también al recibir una alerta de desconexión (F9-f).
- **Qué ve el actor** (`P-09b`, wireframe `04`): una pantalla única **independiente del proveedor**; cambia solo el paso de vinculación según D-02/D-03 (ambas `VALIDATION_PENDING`):
  - **Variante A, vinculación por QR** (Evolution API, candidata prioritaria del prototipo): "Abrí WhatsApp en el teléfono del comercio → Dispositivos vinculados → Escaneá este código". El código se renueva solo y se ve un cuenta regresiva.
  - **Variante B, alta oficial** (Meta Cloud API / Coexistence, elegibilidad sin verificar): flujo guiado de alta. No se diseña en detalle hasta tener D-03.
  - **Estados de la conexión** (`PROPOSED`, nombres de UI; el backend define los reales): `not_connected`, `pairing`, `connected`, `reconnecting`, `disconnected`, `error`.
  - Mensaje de riesgo, en lenguaje simple y sin prometer compatibilidad con "cualquier WhatsApp": "Estamos probando esta conexión con comercios del piloto." El detalle de riesgos de cuenta vive en `docs/05`.
- **Qué cambia en el sistema:** guarda la instancia/credencial del proveedor (los secretos nunca llegan al navegador), registra el webhook, inicia un chequeo de salud periódico y deja el número del comercio asociado a `merchant_id`. Los mensajes viejos **no** se importan (`OPEN`: no prometer historial).
- **Si falla:**
  - El QR vence → se genera otro; si falla tres veces, se ofrece "Probar de nuevo" y un enlace de ayuda.
  - El teléfono está sin internet o sin batería → estado `reconnecting` con texto "Revisá que el teléfono del comercio tenga internet".
  - El número se desvincula o el proveedor lo bloquea → estado `disconnected`/`error` + banner global permanente en el panel (F9-f). Nunca se muestra "Conectado" si el último latido es viejo.
  - Se vincula un número equivocado → se muestra el número conectado antes de confirmar el alta ("Estás conectando +598 …").

## F3 — Recepción de texto, audio y ubicación

- **Actor:** `customer` (por WhatsApp) → `system`. El comercio lo ve en la bandeja.
- **Disparador:** mensaje entrante al número del comercio.
- **Qué hace el sistema** (CLAUDE.md: el webhook **solo valida, encola y responde rápido**):
  1. Valida la autenticidad del webhook; si es inválido, lo descarta y lo registra (no se muestra en el panel).
  2. Guarda el mensaje original en PostgreSQL con su id externo único (idempotencia: duplicado = ignorado) y lo encola.
  3. El worker normaliza por tipo: **texto** (se guarda); **audio** (descarga el medio al almacenamiento, transcribe, guarda transcripción con su estado); **ubicación** (lat/lng, nombre/dirección si vienen); **otros** (imagen, sticker, documento): se guardan como `unsupported` y se muestran como "Adjunto no compatible: verlo en WhatsApp" (`PROPOSED`).
  4. Publica en tiempo real a los paneles del comercio.
- **Qué ve el actor** (`P-03`, bandeja): la conversación sube a la cima con contador de no leídos; el hilo muestra cada mensaje con su tipo:
  - **Texto**: burbuja normal.
  - **Audio**: reproductor + transcripción debajo con la etiqueta "Transcripción automática (puede tener errores)". Estados del mensaje: `transcribiendo…`, `transcripción lista`, `no se pudo transcribir`.
  - **Ubicación**: tarjeta con pin, dirección si existe y botón "Abrir en mapa". Sin proveedor de mapas (D-09) se muestra la tarjeta con coordenadas y el enlace.
  - **No compatible**: aviso con "Abrir en WhatsApp".
- **Qué cambia en el sistema:** filas de `message` (con `merchant_id`), medios guardados, transcripción, `unread_count`, y se inicia o extiende la ventana de acumulación (F4).
- **Si falla:**
  - Mensaje duplicado → se ignora; no hay segundo pedido.
  - Descarga del audio falla → "No se pudo bajar el audio" + "Reintentar" + "Escuchar en WhatsApp"; el trabajo manual no se bloquea.
  - Transcripción falla o devuelve vacío → el audio queda reproducible, el borrador se arma con lo demás y el campo correspondiente queda "Falta".
  - Audio muy largo o no soportado → mismo tratamiento; el límite lo define `docs/05` (`OPEN`).
  - Mensajes fuera de orden → se ordenan por hora del proveedor; el panel no reordena visualmente lo ya leído sin aviso.
  - Mensaje sin intención de pedido ("hola", "¿abren hoy?") → queda como conversación sin borrador; el comercio puede usar "Crear pedido desde esta conversación" (`PROPOSED`).

## F4 — Acumulación de mensajes y creación del borrador

- **Actor:** `system` (la IA propone) → Staff* (revisa en F5).
- **Disparador:** primer mensaje de una conversación sin borrador abierto, o mensaje nuevo mientras no hay pedido confirmado.
- **Qué hace el sistema** (D-06 `PROPOSED`, provisional): agrupa los mensajes de la misma conversación en una ventana (debounce con tope máximo; duraciones `OPEN`, `docs/05`) antes de interpretarlos. Al cerrarse la ventana interpreta texto + transcripciones + ubicación y arma un borrador estructurado: ítems con cantidad, modalidad, dirección/ubicación, forma de pago, notas. **Por cada campo** devuelve: valor, si falta, si es dudoso y los mensajes de origen (ver "Qué necesita la UI del backend" en `docs/11`). El pedido pasa `draft` → `awaiting_review` (TO-02).
- **Qué ve el actor:**
  - Mientras se acumula: en la conversación, un indicador sutil "Armando borrador…" (no bloquea nada).
  - Al terminar: el borrador aparece en el panel derecho de la bandeja y en la columna "Por revisar" de `Pedidos`, con la marca "Armado por IA · requiere tu revisión" (`CONFIRMED`, D-04) y el contador del menú se actualiza.
  - **Si llegan mensajes después del borrador** (todavía `awaiting_review`): aviso "Llegaron 2 mensajes nuevos" + botón "Actualizar borrador". La actualización **propone cambios** (resaltados) y **nunca pisa** lo que la persona ya editó (`PROPOSED`).
  - **Si llegan después de confirmar:** no se toca el pedido; se avisa "Mensaje nuevo sobre el pedido #1042" y la persona decide (editar a mano o cancelar y crear otro).
- **Qué cambia en el sistema:** crea/actualiza `order` en `draft`/`awaiting_review` con `origin = whatsapp`, registra qué mensajes lo originaron y la versión de interpretación. Invariante: un solo borrador abierto por conversación.
- **Si falla:**
  - La IA falla o tarda de más → el pedido queda `awaiting_review` **vacío** con banner "No pudimos armar el borrador. Cargalo a mano; los mensajes están a la izquierda." (el trabajo manual nunca se bloquea).
  - La IA devuelve datos inconsistentes (cantidad 0, ítem desconocido) → esos campos salen como `uncertain`/`missing`, no se inventan.
  - Reprocesamiento duplicado (reintento del worker) → idempotente: no genera un segundo borrador.
  - Cae Redis/BullMQ → los mensajes ya están en PostgreSQL; al volver se reprocesan. El panel muestra los mensajes aunque no haya borrador.

## F5 — Revisión y confirmación del pedido

- **Actor:** Staff*.
- **Disparador:** aparece un borrador `awaiting_review` (aviso visual y sonoro opcional) o la persona abre la conversación.
- **Qué ve el actor** (`P-03` + `P-04`; wireframe `01`): al abrir, el borrador queda al lado del hilo. Cada campo muestra su estado:
  - `ok` (verde suave): la IA lo extrajo con claridad.
  - `uncertain` (ámbar, con ícono "?"): la IA no está segura; muestra por qué ("Dijo 'dos grandes', ¿muzzarella o napolitana?"). Se resuelve con un toque en "Revisado" o editando.
  - `missing` (ámbar fuerte + etiqueta "Falta"): dato esencial que no apareció.
  - Cada campo se puede tocar para **resaltar el mensaje de origen** en el hilo.
  - El botón **Confirmar pedido** está deshabilitado mientras haya `missing` o `uncertain` esenciales sin revisar, y debajo dice exactamente qué falta: "Falta: dirección · Revisar: pizzas (1)". No se puede confirmar con esenciales faltantes (principio acordado).
  - Acciones: editar cualquier campo, agregar/quitar ítems, **Rechazar** (TO-05) con motivo, "Pedir el dato por WhatsApp" (ver más abajo, según Q-06).
- **Camino corto** (meta de diseño: **3 interacciones** para un borrador sin dudas): (1) abrir/seleccionar el borrador (el primero de la cola ya viene abierto), (2) leer el resumen contra el mensaje, (3) **Confirmar** (Enter). "Confirmar y pasar al siguiente" evita volver a la lista. Con un dato faltante: +1 a +2 (completar el campo).
- **Pedir el dato que falta** (`OPEN`, Q-06):
  - Si el MVP **incluye responder desde la bandeja**: caja de respuesta con atajos ("¿Me pasás la dirección?").
  - Si **no**: botón "Pedir dato por WhatsApp" que abre WhatsApp con el texto sugerido (enlace `wa.me`) y copia al portapapeles. El comercio contesta desde su WhatsApp (ya es parte de su modo de trabajo, `CONFIRMED`).
- **Qué cambia en el sistema al confirmar (TO-04):** `awaiting_review` → `confirmed`; registra quién y cuándo; si es `delivery` crea la entrega `unassigned` (TD-01); genera el token del seguimiento; muestra el aviso para el cliente: o lo envía Llevi (Q-06 sí) o el panel ofrece "Copiar aviso con el enlace" / "Abrir en WhatsApp" (Q-06 no). El pedido aparece en `Pedidos → Confirmados`.
- **Si falla:**
  - El servidor rechaza por esenciales faltantes (el cliente se desincronizó) → se marcan los campos y no se confirma.
  - Error de red al confirmar → el borrador queda como estaba; botón "Reintentar"; el reintento usa clave de idempotencia (no crea dos pedidos).
  - Otra persona lo cambió/confirmó primero → aviso "Este pedido cambió mientras lo mirabas" y se recarga; no se pisa.
  - Rechazo por error → no hay deshacer: el borrador rechazado se puede reabrir como borrador nuevo desde la conversación (`PROPOSED`).

## F6 — Preparación y asignación de repartidor

- **Actor:** Staff*.
- **Disparador:** pedido `confirmed`.
- **Qué ve el actor** (`P-05` tablero, `P-06` detalle; wireframes `02` y `03`): tarjetas de pedido en columnas **Por revisar · Confirmados · En preparación · Listos**, cada una con **dos chips separados**: estado del pedido y estado de la entrega (o "Retira en local").
  - Avanzar el pedido: **un toque** en el botón de la tarjeta ("Empezar a preparar", "Marcar listo"); arrastrar entre columnas es un atajo opcional.
  - Asignar repartidor: botón "Asignar" en la tarjeta o en el detalle → selector con cada repartidor y su situación ("Libre", "En entrega #1040", "Sin conexión"). Se puede asignar **antes** de que el pedido esté listo.
  - Según `assignment_mode`: `direct` → el repartidor queda `accepted`; `offer` → queda `offered` hasta que responda.
  - Pedidos para retirar: al marcarlos `ready` el botón pasa a "Retirado por el cliente" (TO-10).
- **Qué cambia en el sistema:** TO-07, TO-08; TD-02/TD-03; avisos push al repartidor; el seguimiento del cliente cambia de paso.
- **Si falla:**
  - Nadie disponible / oferta rechazada o vencida → la entrega vuelve a `unassigned`; la tarjeta muestra chip `warning` "Sin repartidor" (se acentúa si el pedido está `ready`). No hay reasignación automática (`PROPOSED`).
  - El repartidor perdió la conexión o no tiene GPS → se ve en el selector y en la tarjeta ("Sin señal hace 4 min").
  - Se asignó al repartidor equivocado → "Reasignar" (TD-06) antes del retiro; el anterior recibe aviso.
  - Un pedido tarda más de lo esperado en cada columna → indicador de antigüedad (minutos) en la tarjeta; el umbral es de configuración (`OPEN`).

## F7 — Retiro y entrega

- **Actor:** `driver`.
- **Disparador:** push "Nueva entrega" o "Te ofrecieron una entrega".
- **Qué ve el actor** (`D-03`…`D-07`; wireframe `05`):
  1. **Oferta** (solo `offer`): pantalla completa con comercio, distancia aproximada, destino general y el vencimiento; **Aceptar** / **Rechazar** (TD-04/TD-05).
  2. **Entrega activa:** una sola pantalla guiada por pasos, con **una acción principal grande abajo** que cambia según el paso:
     `Voy al local` (navegar en la app de mapas del teléfono) → `Llegué al local` (opcional, TD-07) → `Retiré el pedido` (TD-08; si el pedido aún no está `ready` se ve "Esperando que lo terminen" y el botón sigue deshabilitado) → `Salí a entregar` (TD-09) → `Entregado` (TD-10, **mantener presionado** ~0,6 s).
  3. Datos visibles: comercio y dirección de retiro; nombre del cliente, dirección, indicaciones y, si es en efectivo, **cuánto cobrar**. El teléfono del cliente se ve **solo mientras la entrega está activa**, detrás de un botón "Llamar" (`PROPOSED`, a revisar por seguridad en `docs/09`).
  4. **No pude entregar** (TD-11): lista de motivos + nota opcional + confirmar. Luego, "Devolver al local" → `Devolví el pedido` (TD-13).
  5. **Entrega finalizada:** pantalla breve "¡Listo!" que confirma "El GPS se apagó" y ofrece la próxima entrega si hay.
- **Qué cambia en el sistema:** TD-04…TD-13; el estado visible al cliente y al comercio cambia en tiempo real; durante la entrega activa la app envía puntos de ubicación asociados a la entrega; **al terminar (delivered/failed) la captura se detiene** y el servidor deja de aceptar puntos de esa entrega.
- **Si falla:**
  - Sin internet → los cambios de paso se guardan localmente con su hora y se sincronizan al volver (`PROPOSED`); la app muestra "Sin conexión: se envía cuando vuelva" y los botones siguen funcionando. Los puntos de GPS viejos se descartan: solo importa el último.
  - GPS sin señal o permiso revocado → franja roja fija "Sin ubicación: el comercio y el cliente no te ven" + botón "Activar"; la entrega **no se bloquea** (el repartidor puede seguir trabajando).
  - Toque accidental → las acciones reversibles (`Retiré`, `Salí`) muestran "Deshacer" 5 s antes de enviarse; las irreversibles (`Entregado`, `No pude entregar`) exigen mantener presionado o confirmar.
  - La app se cierra a mitad → al reabrir vuelve directo a la entrega activa (`D-05`).
  - El comercio canceló el pedido antes del retiro → la entrega se cierra (TD-12), la app muestra "Cancelada por el comercio" y apaga el GPS.
  - Batería/ahorro de energía matan el GPS en segundo plano → `VALIDATION_PENDING` (D-08): requiere pruebas en dispositivos reales; mientras tanto la UI declara el estado "Sin señal".

## F8 — Seguimiento web del cliente

- **Actor:** `customer`. Sin instalar nada, sin iniciar sesión.
- **Disparador:** el cliente abre el enlace con token que recibió tras la confirmación (cómo le llega el enlace depende de Q-06).
- **Qué ve el actor** (`C-01`, wireframe `06`): una página móvil con el comercio, el pedido y una línea de tiempo:

  | Situación | Mensaje principal (`PROPOSED`) | Mapa |
  | --- | --- | --- |
  | `confirmed` | "Recibimos tu pedido" | no |
  | `preparing` | "Lo están preparando" | no |
  | `ready` + `delivery` | "Tu pedido está listo y está esperando al repartidor" | no |
  | `ready` + `pickup` | "Tu pedido está listo para retirar" | no |
  | `picked_up` / `in_transit` | "Tu pedido va en camino" | **sí**, ubicación aproximada con hora de la última actualización |
  | `delivered` / `completed` | "¡Entregado! Buen provecho" | **no** (el mapa desaparece) |
  | `cancelled` | "El comercio canceló tu pedido" + enlace para contactar | no |
  | `failed` | Mensaje neutro: "Tuvimos un problema con la entrega. El comercio se va a comunicar con vos" | no |

- **Información pública mínima** (`PROPOSED`, a revisar por seguridad en `docs/09`/`14`): nombre del comercio, número corto del pedido, ítems con cantidad, total si existe, tipo de entrega, **nombre de pila** del repartidor. **Nunca:** teléfono del cliente ni del repartidor, dirección completa (se muestra solo la calle sin número o "A domicilio"), datos de otros pedidos, historial de ubicaciones, coordenadas exactas ni ruta recorrida.
- **Qué cambia en el sistema:** nada (solo lectura). La página se actualiza por tiempo real o consulta periódica; el servidor valida el token en cada consulta de estado y de ubicación, y **devuelve ubicación solo si la entrega está activa**; la ubicación se entrega con precisión reducida y sin guardar historial público (`docs/01`).
- **Si falla:**
  - Enlace inválido o vencido → "Este enlace no es válido o venció" sin dar pistas de si el pedido existe (`C-02`). Vencimiento del token: `OPEN` (seguridad).
  - Sin internet → se conserva el último estado con aviso "Sin conexión, mostrando lo último que supimos (hace 3 min)".
  - Sin ubicación disponible durante `in_transit` → se muestra el estado sin mapa y "Todavía no tenemos la ubicación del repartidor".
  - El proveedor de mapas falla (D-09) → se oculta el mapa; el estado sigue funcionando.
  - El enlace se reenvía a terceros → por eso la información pública es mínima y la ubicación está limitada a la ventana activa.

## F9 — Cancelaciones, errores y desconexiones

Cada fila describe qué detecta el sistema, qué ve cada persona y cómo se sale.

| # | Situación | Qué ve el comercio | Qué ve el repartidor / cliente | Qué hace el sistema y cómo se sale |
| --- | --- | --- | --- | --- |
| a | **El comercio cancela** un pedido `confirmed`/`preparing`/`ready` (TO-11) | Diálogo con motivo obligatorio; si la entrega está en `picked_up`+ se bloquea con "Resolvé primero la entrega" | Repartidor: entrega cancelada, GPS apagado. Cliente: "Cancelado" | TO-11 + TD-12. Si ya había aviso al cliente, se sugiere avisarle por WhatsApp (`OPEN` Q-06: manual o automático) |
| b | **El cliente pide cancelar** por WhatsApp | La conversación muestra el mensaje; el comercio cancela desde el pedido | Igual a (a) | El cliente no cancela desde el seguimiento en el MVP (`PROPOSED`) |
| c | **Se rechaza un borrador** (TO-05) | Motivo (no es un pedido / no puede atenderlo / duplicado / otro) | Nada | El borrador queda `rejected`; no hay entrega ni seguimiento |
| d | **Entrega fallida** (TD-11) | Alerta fuerte en `Entregas` y en la tarjeta: motivo del repartidor, acciones: **Reintentar** (TD-14), **Confirmar devolución** (TD-13), **Cancelar pedido** (TO-11) | Repartidor: "Devolver al local"; cliente: mensaje neutro | El pedido queda `ready` con alerta hasta que alguien decida |
| e | **Oferta rechazada o vencida** (TD-05) | Chip "Rechazada por Joaquín" / "Sin respuesta"; la entrega vuelve a "Sin asignar" | Repartidor: la oferta desaparece | No hay reasignación automática |
| f | **WhatsApp se desconecta** | **Banner global rojo y persistente** en todo el panel: "WhatsApp desconectado desde las 20:41. No estás recibiendo mensajes." + botón "Reconectar" (→ F2). La bandeja muestra el último mensaje recibido y la hora | — (el cliente no se entera) | Alerta al `owner` (correo/push, `OPEN` canal). Al reconectar, se muestra "Reconectado" y se reconcilian mensajes perdidos **si el proveedor lo permite** (`OPEN`, `docs/05`). Mientras tanto, se pueden cargar pedidos a mano |
| g | **GPS perdido o permiso revocado** | En `Entregas` y en la tarjeta: "Sin ubicación hace X min" (no marca la entrega como fallida) | Repartidor: franja roja con "Activar". Cliente: se oculta el mapa y queda el estado | La entrega sigue; solo se degrada la ubicación |
| h | **Falla la IA o la transcripción** | Banner en el borrador: "No pudimos armar/transcribir…" con "Reintentar" y la opción manual | — | Se reintenta con tope; el trabajo manual nunca se bloquea |
| i | **Mensaje duplicado** | Nada visible | — | Se ignora por id externo único; no crea otro borrador |
| j | **Panel sin conexión** | Franja "Sin conexión: los cambios no se guardan". Las acciones se deshabilitan; no se encolan acciones de pedidos en el panel (evita estados contradictorios) | — | Reintento automático y recarga de datos al volver |
| k | **Conflicto de edición** (dos personas sobre el mismo pedido) | "Este pedido cambió mientras lo mirabas" + recarga | — | Control de versión optimista en el servidor |
| l | **Proveedor de mapas caído** (D-09) | Los mapas se reemplazan por "Última ubicación: hace 20 s" + "Abrir en mapas" | Repartidor: navegación en app externa, no se ve afectada; cliente: sin mapa | Degradación, no bloqueo |
| m | **Pedido sin repartidor al quedar `ready`** | Chip `warning` + alerta en `Entregas` | Cliente: "Listo, esperando repartidor" | Sin acción automática |

---

## Dependencias de preguntas abiertas

| Pregunta | Flujos afectados | Supuesto de diseño mientras tanto |
| --- | --- | --- |
| Q-01 ¿Repartidores propios o de Llevi? | F6, F7 | Se soportan `direct` y `offer`; el asistente elige uno |
| Q-06 ¿El MVP responde por WhatsApp desde la bandeja? | F5, F8, F9 | Se diseña el mínimo **sin** envío: enlace `wa.me` + copiar. La caja de respuesta queda especificada pero marcada como condicional |
| Q-07 Moneda, pagos, zona horaria | F1, F5 | UYU, `America/Montevideo` y pago informativo; a confirmar |
| D-02 / D-03 Proveedor de WhatsApp | F2, F3, F9-f | UI independiente del proveedor |
| D-08 GPS en segundo plano | F7, F9-g | La UI declara siempre el estado real del GPS |
| D-09 Proveedor de mapas | F1, F6, F7, F8 | Todo mapa tiene respaldo sin mapa; la navegación del repartidor usa la app de mapas del teléfono |
| Catálogo/menú | F1, F4, F5 | El borrador funciona con ítems de texto libre; con menú, la IA y el total mejoran |
| Vencimiento del token y de ofertas, ventana de acumulación | F4, F7, F8 | A definir en `docs/05`, `docs/09` y `docs/12`/`13` |
