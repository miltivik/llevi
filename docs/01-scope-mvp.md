# 01 — Alcance del MVP

> Versión 0.2 · **PROPOSED hasta que el fundador apruebe el gate G-1** (`15-repository-audit.md`). Evita que el MVP crezca sin control. Cambios de alcance se registran en `08-decisions-and-open-questions.md`.
>
> **Etiquetas:** `CONFIRMED` (confirmado por el fundador) · `PROPOSED` (recomendación del equipo) · `VALIDATION_PENDING` (requiere prueba o investigación) · `OPEN` (pregunta sin responder). En las tablas de requisitos, la columna *Depende de* marca los que **no se pueden cerrar** hasta resolver una decisión abierta.
>
> **Prioridad:** **E** = esencial (sin esto el MVP no demuestra su propuesta) · **S** = secundario (valioso, entra solo si el esencial está estable y verificado) · **F** = futuro (fuera del MVP).

## 1. Objetivo del MVP

Demostrar, con comercios reales y en un piloto acotado, que Llevi permite recorrer el flujo **mensaje → pedido → entrega → seguimiento** con menos errores y menos coordinación manual que hoy, sin cambiar la forma en que los clientes contactan al comercio.

Flujo mínimo: Recepción → Interpretación → Revisión → Confirmación → Preparación → Asignación → Entrega → Seguimiento → Finalización.

Regla de contención: **toda funcionalidad nueva necesita una justificación ligada al problema principal** (pedidos que se pierden o se arman mal, entrega coordinada a mano, cliente sin información). Si no la tiene, va a *futuro*.

## 2. Qué entra y qué no

### 2.1 Esencial (E)

Las 15 prioridades del MVP provistas por el fundador, traducidas a capacidades:

| # | Prioridad | Requisitos |
| --- | --- | --- |
| 1 | Crear y administrar un comercio | RF-01 |
| 2 | Autenticación y permisos | RF-02, RF-03 |
| 3 | Conectar un canal de mensajes | RF-04 |
| 4 | Recibir y guardar mensajes | RF-05 |
| 5 | Organizar conversaciones | RF-06, RF-07 |
| 6 | Interpretar mensajes y generar borradores | RF-08 |
| 7 | Revisar y confirmar pedidos | RF-10, RF-11 (y RF-09 como respaldo manual) |
| 8 | Administrar pedidos y estados | RF-12, RF-13, RF-14 |
| 9 | Registrar repartidores | RF-15 |
| 10 | Asignación manual | RF-16 |
| 11 | Estados de entrega desde el móvil | RF-17, RF-18 |
| 12 | Enlaces privados de seguimiento | RF-19 |
| 13 | Mostrar el estado al cliente | RF-20 |
| 14 | Compartir ubicación en entrega activa (**solo si la integración se valida**, D-08) | RF-21 |
| 15 | Historial básico de eventos | RF-22 |

Además, hay requisitos transversales esenciales: aviso de desconexión (RF-23), notificación en panel (RF-24) y los no funcionales (sección 5).

### 2.2 Secundario (S)

Entra solo si lo esencial está estable. Cada ítem tiene su justificación:

| Ítem | Justificación | Depende de |
| --- | --- | --- |
| **Responder por WhatsApp desde la bandeja de Llevi** (RF-25) | Evita alternar entre apps; pero implica mensajes salientes y más riesgo de cuenta | `OPEN` Q-06, D-02, D-03 |
| **Audio:** transcripción de notas de voz (RF-26) | Muchos pedidos informales llegan por audio (suposición del equipo) | D-02/D-03 (recepción de media), Q-03 (proveedor de IA) |
| **Ubicación enviada por el cliente** (pin de WhatsApp) (RF-27) | Reduce errores de dirección | D-02/D-03 |
| **Menú simple del comercio** como contexto de la IA y para precios (RF-28) | Mejora calidad del borrador; sin menú la IA trabaja con texto libre | `OPEN` (¿hace falta?) |
| **Reasignación** de repartidor y vista de carga por repartidor (RF-29) | Imprevistos operativos | — |
| **Aviso al cliente por WhatsApp** con el enlace de seguimiento enviado desde Llevi (RF-30) | Evita copiar y pegar; implica mensaje saliente | `OPEN` Q-06 |
| **Notificación push** al repartidor y al comercio (RF-31) | Mejora respuesta; el MVP puede resolverse con la app/panel abiertos | — |
| **Tiempo estimado (ETA)** en el seguimiento (RF-32) | Útil para el cliente; requiere mapas/rutas | D-09 |

### 2.3 Futuro (F) — explícitamente fuera del MVP

Salvo justificación explícita aprobada por el fundador:

- Marketplace o catálogo público; competencia entre locales.
- Pagos complejos (cobro online, conciliación, propinas); el MVP solo puede registrar una forma de pago **informativa** (`OPEN`, Q-07).
- Facturación electrónica y contabilidad.
- Fidelización, promociones, cupones.
- Optimización de rutas y asignación automática de repartidores.
- IA autónoma (confirmar o responder sin revisión humana); predicción de demanda.
- Analítica compleja o tableros de BI.
- App nativa para clientes.
- Múltiples sucursales con lógica avanzada (un comercio = un local operativo en el MVP; `PROPOSED`).
- Red abierta de repartidores (Llevi como proveedor de repartidores).
- Funciones sociales; historial público de ubicaciones.
- Integraciones con POS, impresoras de comandas, plataformas de delivery de terceros.
- Promesa de compatibilidad con "cualquier WhatsApp" (`CONFIRMED` como regla en `CLAUDE.md`: no se promete).

## 3. Casos de uso

Actores: **Comercio** (dueño/a u operador/a), **Repartidor/a**, **Cliente**, **Sistema** (Llevi). Los flujos detallados viven en `02-user-flows.md`.

| ID | Caso de uso | Actor principal | Requisitos |
| --- | --- | --- | --- |
| UC-01 | Dar de alta el comercio, sus usuarios y conectar el canal | Comercio | RF-01 a RF-04 |
| UC-02 | Recibir un mensaje y verlo en la bandeja | Sistema / Comercio | RF-05 a RF-07, RF-24 |
| UC-03 | Revisar un borrador generado por IA y confirmarlo | Comercio | RF-08, RF-10, RF-11 |
| UC-04 | Crear o corregir un pedido a mano (sin IA o ante falla de IA) | Comercio | RF-09 |
| UC-05 | Rechazar un borrador o cancelar un pedido | Comercio | RF-13 |
| UC-06 | Llevar el pedido por preparación hasta listo | Comercio | RF-12 a RF-14 |
| UC-07 | Registrar repartidores y asignar uno a un pedido | Comercio | RF-15, RF-16 |
| UC-08 | Ejecutar la entrega desde el móvil | Repartidor | RF-17, RF-18, RF-21 |
| UC-09 | Seguir el pedido desde el enlace | Cliente | RF-19, RF-20 |
| UC-10 | Registrar una entrega fallida o devuelta | Repartidor / Comercio | RF-18 |
| UC-11 | Reaccionar a una desconexión del canal o del GPS | Sistema / Comercio | RF-23 |
| UC-12 | Consultar el historial de un pedido | Comercio | RF-22 |

## 4. Requisitos funcionales

Los **estados** usados abajo son los de la lista `PROPOSED` (D-07b), que **reemplaza** el borrador en español de `02-user-flows.md` (C-1 de `15-repository-audit.md`). La *separación* entre estados de pedido y de entrega está `CONFIRMED` (D-07); las listas concretas no.

- **Pedido:** `draft`, `awaiting_review`, `confirmed`, `preparing`, `ready`, `completed`, `cancelled`, `rejected`.
- **Entrega:** `unassigned`, `offered`, `accepted`, `at_pickup`, `picked_up`, `in_transit`, `delivered`, `failed`, `returned`.

Significados `PROPOSED` (a validar en `02`/`04`): `draft` = borrador que se está armando o que la IA creó; `awaiting_review` = listo para que una persona lo revise; `rejected` = el comercio descarta un pedido entrante **antes** de confirmarlo; `cancelled` = se anula **después** de confirmar; `offered`/`accepted` = ver RF-16/RF-17 (solo si los repartidores son de Llevi, Q-01).

### 4.1 Comercio, acceso y canal

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-01 | El sistema permite crear un comercio con datos mínimos (nombre, teléfono de contacto, dirección de retiro, zona horaria) y editarlos. Todo registro operativo pertenece a un `merchant_id` | E | Q-07 (zona horaria, moneda) |
| RF-02 | Los usuarios del comercio inician sesión y tienen rol. Roles `PROPOSED`: administrador/a (todo), operador/a (bandeja, pedidos, asignación), repartidor/a (solo sus entregas) | E | `OPEN`: método de acceso (correo/clave, enlace mágico, etc.); D-05 |
| RF-03 | Ningún usuario ve ni modifica datos de otro comercio. Un repartidor ve únicamente entregas asignadas a él | E | — |
| RF-04 | El administrador conecta el canal de mensajes del comercio y ve su estado (conectado / desconectado / error) | E | D-02, D-03 (proveedor), Q-05 (quién escanea el QR) |

### 4.2 Mensajes y conversaciones

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-05 | Cada mensaje entrante de texto se guarda completo (original, remitente, hora, id externo). Un mensaje duplicado **no** crea otro registro ni otro pedido | E | D-02/D-03 |
| RF-06 | La bandeja lista conversaciones por contacto, ordenadas por actividad, con indicador de no leído y de si tienen pedido asociado | E | — |
| RF-07 | Al abrir una conversación se ve el historial completo y se puede crear un pedido a partir de ella. El comercio puede seguir atendiendo desde su WhatsApp habitual; lo que el comercio escriba por ahí **se refleja** en la bandeja si el proveedor lo permite | E (reflejo: ver nota) | `CONFIRMED` que el comercio trabaja desde WhatsApp y desde la bandeja. Que lo enviado desde el teléfono aparezca en la bandeja: `VALIDATION_PENDING` (D-02/D-03) |
| RF-25 | Responder al cliente por WhatsApp **desde** la bandeja de Llevi | S | `OPEN` Q-06 |
| RF-26 | Transcripción de audios entrantes; si falla, el audio queda visible y el trabajo manual sigue | S | D-02/D-03, Q-03 |
| RF-27 | Mostrar ubicación enviada por el cliente y usarla como dirección sugerida | S | D-02/D-03 |

### 4.3 Borradores y revisión humana

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-08 | A partir de los mensajes de una conversación, el sistema genera un borrador (ítems con cantidad y aclaraciones, modalidad delivery/retiro, dirección, contacto, observaciones). Los datos que no pudo determinar quedan **marcados como faltantes**, nunca inventados | E | Q-03 (proveedor de IA); D-06 (agrupación de mensajes) |
| RF-09 | El comercio puede crear y editar un pedido **sin IA** (respaldo): si la IA falla o no entiende, nadie queda bloqueado | E | — |
| RF-10 | La pantalla de revisión muestra el borrador junto a los mensajes originales y permite editarlo. Confirmar queda bloqueado mientras falten datos esenciales. Esenciales `PROPOSED`: al menos un ítem con cantidad; modalidad; dirección si es delivery; un contacto del cliente | E | Lista de esenciales: `PROPOSED` |
| RF-11 | **Ningún pedido pasa a `confirmed` sin una acción explícita de una persona del comercio.** Ni la IA ni un proceso automático confirman (`CONFIRMED`, D-04). Queda registrado quién confirmó | E | — |
| RF-28 | Menú simple del comercio (producto y precio) usado como contexto de la IA y para calcular un total | S | `OPEN`: ¿hace falta en el MVP? |

### 4.4 Pedidos y estados

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-12 | El panel lista los pedidos por estado, en tiempo real (sin recargar), con filtros mínimos (estado, delivery/retiro, fecha) y un detalle por pedido | E | D-05 (Realtime) |
| RF-13 | Transiciones válidas de pedido, solo por usuarios autorizados: `draft`→`awaiting_review`→`confirmed`→`preparing`→`ready`→`completed`; `awaiting_review`→`rejected`; `confirmed`/`preparing`/`ready`→`cancelled` (con motivo). No se permiten otras | E | D-07b `PROPOSED` |
| RF-14 | El estado del pedido y el de la entrega son independientes: cambiar uno no altera el otro, salvo reglas explícitas (por ejemplo, no se completa un pedido de delivery sin entrega `delivered`, `failed` o `returned` resuelta) | E | D-07b, `04` |

### 4.5 Repartidores y entregas

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-15 | El comercio registra repartidores (nombre, teléfono, activo/inactivo) y les da acceso a la app móvil | E | Q-01 (¿del comercio o de Llevi?) |
| RF-16 | El comercio asigna manualmente un repartidor a un pedido de delivery confirmado. Se crea una entrega en `unassigned` y pasa a `offered` o `accepted` según Q-01. Ver ítems S: reasignación (RF-29) | E | Q-01 |
| RF-17 | En la app, el repartidor ve sus entregas asignadas (retiro, destino, resumen del pedido, contacto del cliente solo mientras la entrega está activa) y avanza el estado: `offered`→`accepted`→`at_pickup`→`picked_up`→`in_transit`→`delivered` | E | Q-01 (`offered`/`accepted` solo con repartidores de Llevi; con repartidores propios, `PROPOSED`: la asignación equivale a `accepted`). Plataforma móvil (Android/iOS): `OPEN` |
| RF-18 | El repartidor puede marcar `failed` (con motivo) o `returned`. El comercio ve el motivo | E | — |
| RF-29 | Reasignar una entrega y ver cuántas entregas activas tiene cada repartidor | S | — |

### 4.6 Seguimiento y ubicación

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-19 | Al confirmarse un pedido de delivery, el sistema genera un enlace de seguimiento con **token no adivinable**, propio de ese pedido. El comercio puede copiarlo y compartirlo (por ejemplo, con un enlace `wa.me` precargado, que no requiere API saliente; `PROPOSED`) | E | — |
| RF-20 | La página de seguimiento, sin iniciar sesión ni instalar nada, muestra solo: nombre del comercio, estado entendible por el cliente y, durante la entrega activa, la posición del repartidor. **No** muestra teléfono del cliente ni de otros, dirección completa de otros pedidos, ni datos de otros pedidos | E | Mapa: D-09 |
| RF-21 | Durante la entrega activa la app comparte la ubicación del repartidor; la captura **se detiene** al terminar la entrega (`delivered`, `failed` o `returned`) y no se conserva un historial público | E, **condicionado**: solo si la integración se valida | D-08 (GPS en segundo plano en dispositivo real), D-09 |
| RF-30 | Enviar al cliente el enlace de seguimiento por WhatsApp desde Llevi | S | `OPEN` Q-06 |
| RF-32 | Tiempo estimado de llegada | S | D-09 |
| — | Duración de validez del enlace tras finalizar el pedido | E | `OPEN` (propuesta: deja de mostrar datos sensibles al cerrar; plazo a definir) |

### 4.7 Historial, avisos y operación

| ID | Requisito | Prio | Depende de |
| --- | --- | --- | --- |
| RF-22 | Se registra un historial de eventos por pedido (creación, edición del borrador, confirmación con autor, cambios de estado de pedido y de entrega, asignación, cancelación, fallas), con fecha, hora y actor. Los eventos no se editan ni se borran desde la interfaz | E | — |
| RF-23 | El panel avisa de forma visible cuando el canal de mensajes se desconecta o falla y cuando el repartidor deja de reportar ubicación en una entrega activa. Mientras tanto se puede seguir trabajando a mano | E | D-02/D-03, D-08 |
| RF-24 | El panel avisa de mensajes nuevos y pedidos pendientes de revisión sin recargar (indicador y, de ser posible, sonido) | E | D-05 |
| RF-31 | Notificaciones push al repartidor y al comercio | S | — |

## 5. Requisitos no funcionales

Los **objetivos numéricos son suposición del equipo** (`PROPOSED`): se calibran contra mediciones reales en pruebas y piloto. No son compromisos con clientes ni SLA.

### 5.1 Rendimiento operativo

| ID | Requisito | Objetivo `PROPOSED` | Depende de |
| --- | --- | --- | --- |
| RNF-01 | El endpoint que recibe mensajes solo valida, guarda/encola y responde; no procesa ni llama a la IA | Responde en pocos segundos de forma consistente (objetivo a fijar en prueba) | D-06 |
| RNF-02 | Un mensaje entrante aparece en la bandeja poco después de recibirse | Objetivo inicial: la gran mayoría en menos de 10 s, medido en el piloto | Proveedor de WhatsApp |
| RNF-03 | El borrador está disponible poco después de que cese la ráfaga de mensajes del cliente | Depende de la ventana de agrupación (D-06) y de la IA (Q-03); se fija con mensajes reales | D-06, Q-03 |
| RNF-04 | Confirmar un borrador correcto requiere pocas acciones | Objetivo: 2 clics o menos desde la pantalla de revisión | — |
| RNF-05 | El panel es utilizable en una computadora del local y en celular/tablet; la app del repartidor funciona con datos móviles de calidad media | `OPEN`: dispositivos reales del comercio y de los repartidores | Q-02 |
| RNF-06 | Mensajes idempotentes: reprocesar o recibir dos veces el mismo mensaje no duplica pedidos | 0 pedidos duplicados por reproceso (`CONFIRMED` como regla de `CLAUDE.md`) | — |

### 5.2 Seguridad

| ID | Requisito |
| --- | --- |
| RNF-07 | Aislamiento por comercio: toda tabla operativa con `merchant_id` (o relación explícita) y RLS activa. `CONFIRMED` como regla de `CLAUDE.md` |
| RNF-08 | Se valida la autenticidad de cada webhook antes de procesarlo (`CONFIRMED`). Los que no pasan la validación se descartan y se registran |
| RNF-09 | Secretos solo por variables de entorno; nunca en el repositorio (`CONFIRMED`) |
| RNF-10 | Token de seguimiento no adivinable (aleatorio con entropía alta, `PROPOSED`: al menos 128 bits), por pedido, sin información en su estructura; con protección básica contra enumeración (límite de intentos) |
| RNF-11 | Toda comunicación por HTTPS |
| RNF-12 | Los permisos se verifican en el servidor, no solo en la interfaz (por ejemplo, un repartidor no puede ver entregas ajenas aunque conozca el id) |

### 5.3 Privacidad

| ID | Requisito |
| --- | --- |
| RNF-13 | El seguimiento público expone solo lo mínimo (RF-20). No expone teléfono, dirección de otros pedidos ni ubicación fuera de la entrega activa (`CONFIRMED`) |
| RNF-14 | La ubicación del repartidor se captura solo durante una entrega activa y se detiene al terminar (`CONFIRMED`). Si se conserva un historial interno de ubicación y por cuánto tiempo: `OPEN` |
| RNF-15 | Los mensajes de clientes contienen datos personales. Quién puede verlos dentro del comercio, plazo de retención y borrado: `OPEN` (a definir en `09`/`14`). Uruguay tiene normativa de protección de datos personales (Ley N.º 18.331); el equipo **no tiene** asesoramiento legal incorporado: `VALIDATION_PENDING` antes del piloto |
| RNF-16 | Enviar mensajes o audios a un proveedor de IA es una transferencia de datos personales a un tercero: el proveedor y sus condiciones (retención, entrenamiento) deben conocerse antes del piloto. `OPEN` (Q-03) |
| RNF-17 | El comercio debe estar informado de los riesgos de la integración de WhatsApp elegida (por ejemplo, riesgo para la cuenta si se usa una vía no oficial) antes de conectar. `PROPOSED`; ver `07-go-to-market.md` |

### 5.4 Disponibilidad y degradación

No hay SLA comprometido. Lo exigible, en cambio, es **cómo se degrada**:

| ID | Requisito | Objetivo `PROPOSED` |
| --- | --- | --- |
| RNF-18 | Si falla la IA, el comercio puede crear el pedido a mano (RF-09) y no se pierde el mensaje original | Sin pérdida de mensajes recibidos |
| RNF-19 | Si el canal de WhatsApp se desconecta, el sistema avisa (RF-23) y el comercio sigue operando pedidos ya cargados | Aviso visible |
| RNF-20 | Si falla el GPS, las entregas siguen con estados manuales | Sin bloqueo de la entrega |
| RNF-21 | Perder la cola o el caché (Redis) no pierde pedidos confirmados: PostgreSQL es la fuente de verdad (`CONFIRMED` como regla de `CLAUDE.md`) | 0 pedidos confirmados perdidos |
| RNF-22 | Disponibilidad objetivo, ventanas de mantenimiento y respaldo de datos | `OPEN`: depende de Q-02, Q-04 y presupuesto |

### 5.5 Costo

| ID | Requisito |
| --- | --- |
| RNF-23 | Medir durante el piloto el **costo variable por pedido** (IA, mensajería, mapas, almacenamiento). Sin esa medición no se puede evaluar el modelo de negocio (D-10) |
| RNF-24 | El diseño debe evitar costos que crezcan sin control (por ejemplo, llamar a la IA en cada mensaje suelto sin agrupar; mapas con consultas continuas innecesarias). Presupuesto máximo por comercio y por mes: `OPEN` |

### 5.6 Otros

| ID | Requisito |
| --- | --- |
| RNF-25 | Interfaz y copy en español rioplatense. Zona horaria `America/Montevideo` por defecto (`PROPOSED`, Q-07) |
| RNF-26 | Trazabilidad: fallas de recepción, de IA y de conexión quedan registradas para diagnosticar durante el piloto |

## 6. Criterios de aceptación

Formato: *Dado* (contexto) / *Cuando* (acción) / *Entonces* (resultado verificable). Los criterios que dependen de una integración externa deben registrarse como **verificados con servicios reales** o **verificados con simulación** (identificada como tal); no se mezclan.

### 6.1 Por funcionalidad

**RF-01 Comercio**
- AC-01.1: Dado un administrador autenticado, cuando crea un comercio con los datos mínimos, entonces el comercio existe y los usuarios y datos que cree después quedan asociados a su `merchant_id`.
- AC-01.2: Cuando faltan datos mínimos, entonces no se crea y se indica cuáles faltan.

**RF-02, RF-03 Acceso y aislamiento**
- AC-02.1: Un usuario sin sesión no accede a ninguna pantalla ni dato operativo.
- AC-02.2: Dados dos comercios A y B con datos, cuando un usuario de A consulta pedidos, conversaciones, repartidores o entregas (por interfaz y por consulta directa a la API), entonces no obtiene ningún registro de B.
- AC-02.3: Un repartidor solo lista y abre entregas asignadas a él; abrir por id una entrega ajena es rechazado.
- AC-02.4: Un operador no puede modificar la configuración reservada al administrador.

**RF-04, RF-23 Canal y desconexión**
- AC-04.1: Dado un canal conectado, el panel muestra "conectado". Cuando se desconecta, el panel muestra el estado de desconexión de forma visible en un tiempo razonable (a medir) sin recargar.
- AC-04.2: Mientras el canal está caído, el comercio puede crear y operar pedidos manuales.

**RF-05 Recepción idempotente**
- AC-05.1: Dado un mensaje entrante válido, entonces existe un registro con su contenido original, remitente, hora e id externo.
- AC-05.2: Dado el mismo mensaje entregado dos veces (mismo id externo), entonces hay un único registro y un único efecto.
- AC-05.3: Un webhook con firma/credencial inválida no crea ningún registro y queda registrado como rechazado.
- AC-05.4: El endpoint responde sin esperar a la interpretación por IA (se comprueba haciendo la IA lenta o fallida: la respuesta del endpoint no cambia).

**RF-06, RF-07 Bandeja**
- AC-06.1: Dados mensajes de tres contactos, la bandeja muestra tres conversaciones, la de actividad más reciente primero, con indicador de no leído hasta que se abre.
- AC-06.2: Dados mensajes del mismo contacto en ráfaga, aparecen en una sola conversación y en orden.
- AC-07.1: Abrir una conversación muestra el historial completo y la acción "crear pedido".
- AC-07.2: Un mensaje escrito por el comercio desde su WhatsApp aparece en la conversación (`VALIDATION_PENDING`: solo exigible si el proveedor lo soporta; si no, se documenta la limitación).

**RF-08 Borrador por IA**
- AC-08.1: Dado un conjunto de mensajes de prueba con un pedido claro, el borrador contiene los ítems y cantidades indicados y queda en `awaiting_review`, nunca en `confirmed`.
- AC-08.2: Dado un mensaje sin dirección y pedido de delivery, el campo dirección queda marcado como faltante (no inventado).
- AC-08.3: Dado un fallo del proveedor de IA, la conversación sigue disponible y se puede crear el pedido a mano.
- AC-08.4: Sobre un conjunto de casos de prueba en español rioplatense definido y versionado (a armar con mensajes reales del piloto, con consentimiento), se reporta el % de borradores correctos y los tipos de error. Umbral de aceptación: `OPEN` (a acordar con el fundador antes del piloto).

**RF-09, RF-10, RF-11 Revisión y confirmación**
- AC-10.1: La pantalla de revisión muestra el borrador y los mensajes originales a la vez; todo campo es editable.
- AC-10.2: Con un dato esencial faltante, la acción "confirmar" está deshabilitada o es rechazada por el servidor, indicando qué falta.
- AC-11.1: No existe ningún camino (interfaz, API, trabajo en segundo plano, reintento) por el que un pedido pase a `confirmed` sin una acción explícita de un usuario autenticado del comercio. Se verifica con una prueba que intenta confirmar desde procesos del sistema y desde un usuario de otro comercio.
- AC-11.2: Al confirmar, el historial registra el usuario y la hora.
- AC-09.1: Un pedido creado sin IA recorre el mismo flujo de revisión y confirmación.

**RF-12, RF-13, RF-14 Pedidos y estados**
- AC-12.1: Cuando un pedido cambia de estado (por otro usuario), la lista de otro usuario conectado se actualiza sin recargar.
- AC-13.1: Cada transición válida de la lista se ejecuta y queda en el historial; cada transición no válida (por ejemplo, `draft`→`completed`) es rechazada por el servidor.
- AC-13.2: Cancelar exige un motivo.
- AC-14.1: Cambiar el estado de la entrega no cambia el estado del pedido (salvo reglas explícitas) y viceversa; ambos se muestran por separado en el detalle.

**RF-15, RF-16 Repartidores y asignación**
- AC-15.1: El comercio crea un repartidor y este puede iniciar sesión en la app móvil y ver solo lo suyo.
- AC-16.1: Dado un pedido de delivery confirmado, al asignar un repartidor existe una entrega asociada en el estado inicial que corresponda y el repartidor la ve en su app.
- AC-16.2: No se puede asignar un repartidor de otro comercio ni a un pedido no confirmado.

**RF-17, RF-18 Entrega desde el móvil**
- AC-17.1: El repartidor ejecuta la secuencia de estados válida hasta `delivered`; cada cambio aparece en el panel del comercio y en el historial.
- AC-17.2: El repartidor no puede saltar a un estado inválido (por ejemplo, `delivered` sin `picked_up`).
- AC-18.1: Marcar `failed` exige motivo y el comercio lo ve.
- AC-17.3: Con mala conectividad, el cambio de estado se reintenta o se informa al repartidor que no se envió (no se pierde en silencio).

**RF-19, RF-20 Seguimiento del cliente**
- AC-19.1: Al confirmarse un pedido de delivery existe un enlace único; dos pedidos distintos tienen enlaces distintos.
- AC-19.2: Un token alterado o inventado devuelve "no encontrado" sin pistas (misma respuesta que uno inexistente).
- AC-20.1: Abrir el enlace sin sesión ni app muestra el estado actual y se actualiza cuando cambia.
- AC-20.2: La respuesta de la página y de su API, inspeccionada, **no contiene** teléfono del cliente, teléfono del repartidor (salvo decisión posterior explícita), dirección de otros pedidos ni datos de otros comercios.
- AC-20.3: Fuera de la entrega activa, no se muestra ubicación del repartidor.
- AC-20.4: Tras superar el límite de intentos con tokens inválidos, el origen es limitado.

**RF-21 Ubicación (condicionado)**
- AC-21.1: Con la entrega en `in_transit`, la posición del repartidor llega al seguimiento con una frecuencia acordada (a medir en dispositivo real, D-08).
- AC-21.2: Al pasar a `delivered`, `failed` o `returned`, la app deja de capturar y enviar ubicación (se verifica en dispositivo real: sin envíos posteriores).
- AC-21.3: Si D-08 no se valida, el MVP se entrega sin RF-21 y los criterios de seguimiento por estado (AC-20.1) siguen vigentes.

**RF-22 Historial**
- AC-22.1: Para un pedido recorrido de punta a punta, el historial lista en orden cronológico todos los eventos con actor y hora.
- AC-22.2: Desde la interfaz no se puede editar ni borrar un evento.

**RF-24 Avisos**
- AC-24.1: Con el panel abierto, un mensaje nuevo o un borrador pendiente se indica sin recargar.

### 6.2 Escenario end-to-end de 12 pasos

Es el criterio de éxito del MVP. Se ejecuta en un entorno de pruebas con **datos de prueba** y se registra, paso por paso, si fue con **servicios reales** (WhatsApp, IA, dispositivo móvil con GPS) o **simulados**. Hasta que no se corra con servicios reales, no se declara el MVP funcional.

| # | Paso | Evidencia verificable |
| --- | --- | --- |
| 1 | El comercio inicia sesión en el panel | Sesión iniciada con un usuario del comercio; solo ve datos de su comercio (AC-02.x) |
| 2 | Llega un mensaje de un cliente al canal conectado | Mensaje guardado una sola vez con su id externo (AC-05.1, AC-05.2) |
| 3 | El mensaje aparece en la bandeja | Conversación visible con indicador de no leído (AC-06.1) |
| 4 | Se genera un borrador | Borrador en `awaiting_review` con campos faltantes marcados (AC-08.x) |
| 5 | El comercio revisa y confirma | Pedido `confirmed` solo por acción explícita; historial con autor (AC-11.x) |
| 6 | El pedido aparece en el panel de pedidos | Visible en tiempo real con su estado (AC-12.1) |
| 7 | El comercio asigna un repartidor | Entrega creada y visible para el repartidor (AC-16.1) |
| 8 | El repartidor gestiona la entrega desde el móvil | Secuencia de estados válida; cada cambio visible en el panel (AC-17.1) |
| 9 | El cliente recibe el enlace de seguimiento | Enlace único generado y entregado al cliente (copiado/compartido por el comercio, o enviado desde Llevi si RF-30 existe) (AC-19.1) |
| 10 | El cliente consulta el seguimiento | Estado visible sin sesión ni app, sin datos privados (AC-20.1, AC-20.2); ubicación solo en entrega activa si RF-21 está validado |
| 11 | El repartidor finaliza la entrega | Entrega `delivered`; captura de ubicación detenida (AC-21.2 si aplica) |
| 12 | El panel refleja la finalización y conserva el historial | Pedido `completed`, entrega `delivered`; historial completo y no editable (AC-22.1, AC-22.2) |

Criterios transversales del escenario: ningún paso requiere intervención técnica (consola, base de datos); si en el paso 4 se simula la falla de la IA, el flujo se completa creando el pedido a mano (AC-08.3, AC-09.1); y las pruebas negativas (mensaje duplicado, token inválido, usuario de otro comercio) fallan como se espera.

## 7. Dependencias de decisiones abiertas

| Decisión o pregunta | Requisitos afectados | Qué pasa si no se resuelve |
| --- | --- | --- |
| D-02 / D-03 (proveedor de WhatsApp) | RF-04, RF-05, RF-07, RF-23, RF-25 a RF-27, RNF-17 | No hay recepción real; solo se puede verificar con simulación |
| Q-01 (repartidores propios o de Llevi) | RF-15, RF-16, RF-17 (`offered`/`accepted`) | Se diseña la app para el caso simple (propios) y se deja `offered` fuera hasta confirmar |
| Q-03 (proveedor de IA) | RF-08, RF-26, RNF-03, RNF-16 | Sin borradores reales; solo respaldo manual |
| Q-06 (responder desde la bandeja) | RF-25, RF-30 | Se asume **solo recibir**; el comercio responde desde su WhatsApp |
| D-08 (GPS en segundo plano) | RF-21, RNF-14 | El MVP sale sin ubicación en vivo |
| D-09 (mapas) | RF-20 (mapa), RF-32 | Seguimiento solo por estados |
| D-10 (modelo de negocio) | RNF-23, RNF-24 | Sin precio; el piloto mide costo |
| D-07b (estados) | RF-13, RF-14, RF-17 | Se usa la lista `PROPOSED` hasta validar con flujos reales |
| Q-02 (tamaño del piloto) | RNF-05, RNF-22 | Se dimensiona para un comercio chico |
| Q-07 (moneda, pago, zona horaria) | RF-01, RNF-25 | Se asumen pesos uruguayos y pago solo informativo (`PROPOSED`) |
| Método de acceso / autenticación | RF-02 | Se asume el que facilite Supabase Auth (D-05, `PROPOSED`) |

## 8. Aclaraciones

- **Evolution API** con WhatsApp normal es la candidata prioritaria del prototipo, pero sigue siendo un **objetivo a validar** (estabilidad, riesgos de cuenta, viabilidad comercial), no una capacidad garantizada ni prometible a clientes.
- "Proveedor probado" significa que el flujo de Llevi se verificó con ese proveedor antes de ofrecerlo a un comercio.
- La IA solo propone. No hay confirmación automática (D-04).
- Todo trabajo fuera de este documento requiere decisión explícita registrada en `08`.

## 9. Preguntas abiertas nuevas de este documento

1. ¿Qué datos son **esenciales** para confirmar un pedido (lista de RF-10)?
2. ¿Cuánto debe estar disponible el enlace de seguimiento después de finalizado el pedido?
3. ¿Se necesita menú cargado en el MVP o la IA trabaja con texto libre (RF-28)?
4. ¿El repartidor puede ver el teléfono del cliente? ¿El cliente el del repartidor? (el MVP asume que el cliente no ve ningún teléfono)
5. ¿Qué umbral de calidad del borrador es aceptable para empezar el piloto (AC-08.4)?
6. ¿Qué historial de ubicación, si alguno, se conserva internamente?
7. ¿Entregas a retiro (sin repartidor) entran en el MVP o solo delivery? Propuesta: el pedido de retiro existe sin entrega asociada (`PROPOSED`).
