# 11 — Especificación de UX/UI

> Versión 0.1. Autor: UX/UI. Es una **propuesta de diseño**: nada de lo de acá es requisito salvo lo marcado `CONFIRMED`. Los wireframes viven en `design/wireframes/` (índice en `design/README.md`); los flujos y la matriz de estados, en `docs/02-user-flows.md`; los tokens, en `design/tokens/`.
>
> Etiquetas: `CONFIRMED` · `PROPOSED` · `VALIDATION_PENDING` · `OPEN`. Estados y enums en inglés (`snake_case`); textos de interfaz en español rioplatense (voseo).
>
> **No hay referencias visuales de interfaz aprobadas** (`design/references/ui/` y `logo/` están vacías; solo existe la hoja de branding de la nutria). Todo lo visual de acá deriva de esa hoja, de los tokens provisionales y de la maqueta `prototype/` (que es un mock, no una especificación). Ver §13.

## 1. Principios de diseño

De la dirección de marca (moderna, cercana, profesional, simple, con personalidad sin parecer infantil, orientada a velocidad y claridad operativa) y de las reglas del proyecto:

1. **Velocidad antes que completitud.** El panel no es un ERP: cada pantalla responde "¿qué tengo que hacer ahora?". Lo urgente arriba, lo histórico escondido.
2. **La IA propone, la persona decide.** Todo lo que sale de la IA se ve como tal (marca "Armado por IA · requiere tu revisión", `CONFIRMED` por D-04), muestra su incertidumbre y nunca se confirma solo. Los campos esenciales faltantes **bloquean** la confirmación.
3. **Pedido y entrega son dos cosas.** En toda pantalla aparecen como dos estados separados (dos chips), nunca fusionados en uno solo (`CONFIRMED`, D-07).
4. **Mostrar la verdad del sistema.** Si WhatsApp o el GPS están caídos, se ve en el momento, en un lugar fijo y sin tener que buscarlo. Nunca "Conectado" con datos viejos.
5. **Una acción principal por pantalla.** Sobre todo en el repartidor: un botón grande y un solo siguiente paso.
6. **Mínimo de datos hacia afuera.** La web del cliente muestra lo imprescindible; la ubicación solo existe mientras la entrega está activa.
7. **El humor, afuera del camino crítico.** La nutria acompaña en estados vacíos, éxitos y errores leves; no aparece en medio de una acción operativa ni distrae al repartidor en movimiento.
8. **Nada promete lo que no está validado.** El copy no dice "funciona con cualquier WhatsApp" (CLAUDE.md).

## 2. Arquitectura de información y navegación

### 2.1 Mapa general

```text
Llevi
├── A. Panel web del comercio (owner / staff)        escritorio primero, usable en tablet y celular
│   ├── Bandeja ........................ P-03 (+ P-04 revisión de borrador, P-11 ficha del cliente)
│   ├── Pedidos ........................ P-05 (tablero) · P-06 detalle · P-10 pedido manual
│   ├── Entregas ....................... P-07
│   ├── Repartidores ................... P-08
│   └── Configuración .................. P-09 (comercio · WhatsApp · equipo · preferencias)
│   (fuera del menú: P-01 ingreso, P-02 asistente de alta)
├── B. App móvil del repartidor (driver)             solo móvil, vertical
│   └── D-01 ingreso · D-02 permisos · D-03 Entregas · D-04 oferta · D-05 entrega activa
│       · D-06 no pude entregar · D-07 finalizada · D-08 historial y perfil
└── C. Seguimiento web del cliente (customer)        una página, sin menú, sin ingreso
    └── C-01 seguimiento (variantes por estado) · C-02 enlace inválido o vencido
```

### 2.2 Panel del comercio

**Navegación:** barra lateral en escritorio (≥1024 px); barra inferior de 5 ítems en tablet vertical y celular. Orden y razón (`PROPOSED`):

| Ítem | Contenido | Insignia | Por qué en este orden |
| --- | --- | --- | --- |
| Bandeja | Conversaciones + borradores por revisar | Cantidad de pedidos `awaiting_review` (ámbar) | Es la entrada del flujo; aterriza acá |
| Pedidos | Tablero por estado de pedido | Pedidos `confirmed` sin tocar (neutro) | Segundo paso natural |
| Entregas | Sin asignar, en curso, con problemas | Alertas (sin repartidor con pedido `ready`, `failed`) en rojo | Es donde se resuelven los problemas |
| Repartidores | Lista y disponibilidad | — | Consulta, no uso constante |
| Configuración | Comercio, WhatsApp, equipo, preferencias | Punto rojo si WhatsApp está caído | Poco frecuente; solo `owner` edita (`PROPOSED`) |

**Barra superior persistente:** logo · **indicador de WhatsApp** (punto + texto: "Conectado", "Reconectando…", "Desconectado"; clic → P-09b) · búsqueda global (cliente, teléfono, n.º de pedido) · sonido on/off · menú de usuario. Si WhatsApp está caído, además aparece el **banner global rojo** descripto en `docs/02` F9-f.

**Pantalla de aterrizaje:** `Bandeja` con el filtro "Por revisar". Si no hay nada pendiente, se muestra el estado vacío con acceso a `Pedidos`. Para un comercio que todavía no terminó el asistente: tarjeta "Te faltan N pasos" arriba de todo.

**Atajos de teclado** (`PROPOSED`): `↑`/`↓` cambia de conversación · `Enter` confirma el borrador cuando está habilitado · `Esc` cierra paneles · `/` enfoca la búsqueda · `G` luego `P` va a Pedidos.

### 2.3 App del repartidor

**Navegación:** barra inferior con 2 ítems (`Entregas`, `Perfil/Historial`) y, cuando hay una entrega activa, **la app abre directo en D-05** (el contexto activo manda sobre la navegación). La barra se oculta dentro de la entrega activa para que no compita con la acción principal (`PROPOSED`).

### 2.4 Seguimiento del cliente

Una sola página, sin menú ni ingreso. Estructura vertical fija: marca → estado principal → línea de tiempo → mapa (solo si corresponde) → resumen del pedido → contacto → pie. Detalle en `C-01`.

### 2.5 Permisos por rol en la UI (`PROPOSED`; la autoridad es RLS/backend)

| Pantalla / acción | `owner` | `staff` | `driver` | `customer` |
| --- | --- | --- | --- | --- |
| Bandeja, borradores, pedidos, entregas, repartidores (lectura) | sí | sí | — | — |
| Confirmar/rechazar/cancelar, avanzar preparación, asignar | sí | sí | — | — |
| Configuración, WhatsApp, equipo, alta de repartidores | sí | solo lectura | — | — |
| Sus entregas y cambio de estado | — | — | sí (solo las propias) | — |
| Seguimiento por token | — | — | — | sí (solo su pedido) |

La UI **pide al servidor qué acciones están permitidas** en cada pedido/entrega (`allowed_actions`) en vez de reimplementar la matriz de `docs/02` en el frontend. Evita divergencias.

## 3. Especificación por pantalla

Convención: **Propósito** · **Datos** · **Acciones** · **Estados** (vacío / carga / error / offline). "Offline" significa sin conexión del dispositivo. Los chips usan la tabla de §8.2 (colores y etiquetas).

### Panel web

#### P-01 Ingreso
- **Propósito:** entrar al panel. Método de autenticación `OPEN` (correo+contraseña, enlace mágico, etc.).
- **Datos:** credenciales. **Acciones:** ingresar, recuperar acceso.
- **Estados:** carga (botón con progreso); error genérico que no revela si el correo existe; offline: "Sin internet. Revisá tu conexión."; sesión vencida → vuelve a P-01 conservando la pantalla de destino.

#### P-02 Asistente de alta (`docs/02` F1)
- **Propósito:** dejar el comercio operativo; se puede retomar.
- **Datos:** nombre, dirección de retiro, teléfono, zona horaria, moneda (`OPEN`), conexión de WhatsApp, equipo, repartidores, `assignment_mode`.
- **Acciones:** completar paso, omitir WhatsApp, invitar, "Probar con un mensaje".
- **Estados:** vacío = todos los pasos pendientes; error de campo en línea sin perder lo tipeado; offline: guarda el paso actual en el dispositivo y avisa que no se envió.

#### P-03 Bandeja
- **Propósito:** ver conversaciones entrantes y trabajar los borradores sin salir de la pantalla. Wireframe `01`.
- **Layout (≥1280 px):** 3 columnas — lista de conversaciones (≈300 px) · hilo de mensajes · panel derecho con pestañas `Borrador` y `Cliente`.
- **Datos:** por conversación: nombre/teléfono del cliente, último mensaje, hora, no leídos, chip del pedido asociado (`awaiting_review` "Por revisar", `confirmed`…, o ninguno). Por mensaje: tipo (texto, audio + transcripción + estado, ubicación, no compatible), hora, sentido (entrante/saliente según Q-06).
- **Acciones:** filtrar (Por revisar / No leídas / Todas), abrir conversación, reproducir audio, ver/corregir transcripción, abrir ubicación en mapa, "Crear pedido desde esta conversación", responder (condicional a Q-06), pedir dato por WhatsApp (`wa.me`).
- **Estados:**
  - Vacío: nutria asomándose + "Todavía no llegó ningún mensaje" + CTA "Cargar un pedido a mano". Si WhatsApp no está conectado: "Conectá WhatsApp para recibir pedidos acá" + botón.
  - Carga: esqueletos de filas y burbujas (no spinner centrado).
  - Error: "No pudimos cargar las conversaciones" + Reintentar; el banner de WhatsApp aparece aparte si corresponde.
  - Offline: franja superior "Sin conexión" y lista en solo lectura con lo último cargado.

#### P-04 Revisión de borrador (panel derecho de P-03; pantalla completa en celular)
- **Propósito:** revisar, corregir y confirmar en pocos pasos. Wireframe `01`.
- **Datos (por campo):** valor, estado (`ok` / `uncertain` / `missing`), motivo de la duda, mensajes de origen. Campos: ítems (nombre, cantidad, nota), modalidad, dirección y/o ubicación, forma de pago, nombre, notas, total (si hay). Encabezado: "Armado por IA · requiere tu revisión".
- **Acciones:** editar campo; ± cantidad; agregar/quitar ítem; marcar "Revisado" en dudosos; tocar un campo para resaltar el mensaje de origen; **Confirmar pedido** (y **Confirmar y siguiente**); **Rechazar** (motivo); "Actualizar borrador" si hay mensajes nuevos.
- **Regla del botón Confirmar:** deshabilitado mientras haya `missing` o `uncertain` esenciales sin revisar. Debajo, una línea dice **qué** falta ("Falta: dirección · Revisar: pizzas"); no se explica con un gris mudo. Al enfocar el botón deshabilitado, el lector de pantalla lee ese motivo (`aria-describedby`).
- **Estados:**
  - Vacío (IA falló): banner "No pudimos armar el borrador. Cargalo a mano" + formulario en blanco con los mismos campos.
  - Carga: "Armando borrador…" con esqueletos por campo (los mensajes ya se ven).
  - Error al confirmar: toast rojo con motivo + botón Reintentar; el borrador no se pierde.
  - Conflicto: "Este pedido cambió mientras lo mirabas" + recarga.
  - Offline: edición permitida en pantalla pero **Confirmar** deshabilitado con motivo ("Sin conexión"); lo tipeado se conserva.

#### P-05 Pedidos (tablero)
- **Propósito:** ver todo el trabajo del día y moverlo. Wireframe `02`.
- **Layout:** columnas **Por revisar · Confirmados · En preparación · Listos** + columna plegable "Cerrados hoy" (completados, cancelados, rechazados). Filtros: modalidad (envío / retiro), repartidor, búsqueda.
- **Tarjeta:** n.º corto, cliente, resumen de ítems, hora y antigüedad ("hace 12 min"), total si existe, **chip de pedido** + **chip de entrega** (o "Retira en local"), repartidor asignado, acción principal contextual (uno solo): "Empezar a preparar" / "Marcar listo" / "Asignar" / "Retirado por el cliente".
- **Acciones:** avanzar con un toque; arrastrar entre columnas (atajo opcional, solo hacia adelante); abrir detalle (P-06); cancelar desde el detalle.
- **Estados:** vacío por columna ("Nada por revisar" con tilde); vacío total: nutria + "Todavía no hay pedidos hoy"; carga con esqueletos de tarjetas; error "No pudimos actualizar el tablero" + Reintentar; offline: tablero en solo lectura con franja de aviso.

#### P-06 Detalle de pedido (drawer lateral, pantalla completa en celular)
- **Propósito:** ver todo de un pedido, asignar y resolver excepciones. Wireframe `03`.
- **Datos:** estado del pedido y de la entrega (dos bloques), ítems, notas, cliente, modalidad, dirección/ubicación, pago, línea de tiempo con hora y **quién** hizo cada cambio, repartidor y su última ubicación (solo mientras hay entrega activa), enlace de seguimiento (copiar / abrir en WhatsApp), conversación vinculada.
- **Acciones:** avanzar/deshacer paso; **asignar / reasignar / retirar oferta**; marcar retirado en nombre del repartidor; reintentar entrega; confirmar devolución; **cancelar** (motivo obligatorio); copiar aviso para el cliente.
- **Estados:** carga con esqueleto; error de acción en línea; sin mapa → "Última ubicación: hace 20 s · Abrir en mapas"; offline: solo lectura.

#### P-07 Entregas
- **Propósito:** vista operativa de entregas, con foco en excepciones. Wireframe `03` (mapa) y `02`.
- **Layout:** tres grupos — **Sin asignar** · **En curso** (`offered`…`in_transit`) · **Con problemas** (`failed`, sin repartidor con pedido listo, sin ubicación). Panel opcional de mapa con repartidores activos (si hay proveedor, D-09).
- **Acciones:** asignar, reasignar, ver detalle, reintentar, confirmar devolución.
- **Estados:** vacío "No hay entregas en curso"; error y offline como P-05; sin mapa → lista con última ubicación textual.

#### P-08 Repartidores
- **Propósito:** saber quién está disponible y gestionar altas. Depende de Q-01.
- **Datos:** nombre, estado (`activo/inactivo`), situación ("Libre", "En entrega #1040", "Sin conexión"), última señal, GPS ("Activo", "Sin señal").
- **Acciones (`owner`):** invitar, desactivar, reenviar invitación.
- **Estados:** vacío "Invitá a tu primer repartidor"; error/offline estándar.

#### P-09 Configuración
- **9a Comercio:** nombre, dirección, teléfono, zona horaria, moneda (`OPEN`).
- **9b WhatsApp** (wireframe `04`): estado de la conexión, número conectado, hora del último mensaje recibido, **Reconectar**, vincular (QR o alta oficial según D-02/D-03), aviso de riesgo en lenguaje simple.
- **9c Equipo:** invitar/quitar `staff`.
- **9d Preferencias:** sonido y avisos, `assignment_mode` (`OPEN`, Q-01), umbrales de antigüedad (`OPEN`).
- **Estados:** formularios con error en línea; offline: guardar deshabilitado con motivo.

#### P-10 Pedido manual
- Mismo formulario que P-04 con `origin = manual`; sin cabecera de IA; todos los campos en blanco con los mismos bloqueos. Se llega desde "Nuevo pedido" (barra del tablero) o "Crear pedido desde esta conversación".

#### P-11 Ficha del cliente (pestaña `Cliente` del panel derecho de P-03)
- **Datos (solo de ese comercio):** nombre, teléfono, cantidad de pedidos anteriores, últimos 5 pedidos (fecha, resumen, estado), direcciones usadas antes (para autocompletar).
- **Acciones:** usar una dirección anterior en el borrador. No hay CRM, etiquetas ni notas internas en el MVP (`PROPOSED`, fuera de `docs/01`).
- **Estados:** vacío "Primer pedido de este cliente".

### App del repartidor

#### D-01 Ingreso por invitación
- **Propósito:** entrar con el enlace de invitación del comercio. Método de ingreso `OPEN` (código por SMS/WhatsApp o correo).
- **Estados:** invitación vencida → "Pedile al comercio una invitación nueva"; offline → "Necesitás internet para ingresar".

#### D-02 Permisos
- **Propósito:** pedir ubicación (en primer plano y en segundo plano) y notificaciones **explicando para qué**: "Compartimos tu ubicación solo durante una entrega. Se apaga cuando terminás."
- **Acciones:** Permitir / Ahora no. Sin permiso de ubicación se puede usar la app (con aviso), pero el comercio y el cliente no verán el recorrido.
- **Estados:** denegado → tarjeta persistente "Activar ubicación" con acceso directo a ajustes. `VALIDATION_PENDING` (D-08): el comportamiento de segundo plano varía por fabricante.

#### D-03 Entregas (inicio)
- **Propósito:** ver qué tengo asignado y qué sigue. Wireframe `05`.
- **Datos:** entrega activa fijada arriba (comercio, destino general, estado, siguiente acción); lista de asignadas/ofrecidas ordenadas por urgencia; indicador de GPS.
- **Acciones:** abrir entrega; aceptar/rechazar ofrecida (modo `offer`).
- **Estados:** vacío con nutria "Sin entregas por ahora. Te avisamos cuando haya una."; carga con esqueletos; error "No pudimos actualizar" + deslizar para reintentar; offline: lista guardada + franja "Sin conexión".

#### D-04 Oferta (solo `offer`)
- **Propósito:** decidir rápido. **Datos:** comercio, retiro, destino general (barrio/zona, no dirección completa hasta aceptar — `PROPOSED`), cobro en efectivo si corresponde, **cuenta regresiva**. **Acciones:** Aceptar (primaria, abajo) / Rechazar.
- **Estados:** vencida → "La oferta venció"; error al aceptar ("Otro repartidor la tomó" / sin conexión: no se puede aceptar offline y se explica).

#### D-05 Entrega activa
- **Propósito:** guiar paso a paso con una acción principal. Wireframe `05`.
- **Datos:** barra de estado de GPS; paso actual y siguiente (retiro → entrega); tarjeta de destino (comercio al retirar; cliente al entregar): nombre, dirección, indicaciones, piso/timbre, **cuánto cobrar** y cómo; botón secundario **Navegar** (abre la app de mapas del teléfono) y **Llamar** (solo mientras está activa).
- **Acción principal (abajo, 56 px):** cambia con el paso — `Voy al local` → `Llegué al local` (opcional) → `Retiré el pedido` → `Salí a entregar` → `Entregado` (mantener presionado). Acción secundaria discreta: `No pude entregar`.
- **Estados:**
  - Esperando que el pedido esté listo: botón `Retiré el pedido` deshabilitado con "Esperando que lo terminen".
  - Sin GPS: franja roja fija con "Activar"; los botones siguen disponibles.
  - Offline: franja "Sin conexión: se envía cuando vuelva"; los cambios de paso quedan en cola con su hora (`PROPOSED`).
  - Error de envío: el paso se muestra como "Pendiente de enviar" con reintento automático; nunca se pierde el toque.
  - Cancelada por el comercio: pantalla "Cancelada por el comercio" + Aceptar (apaga GPS).

#### D-06 No pude entregar
- **Propósito:** registrar el motivo sin escribir. **Datos:** lista (cliente no responde · dirección incorrecta · cliente rechazó · imprevisto · otro) + nota opcional. **Acciones:** Confirmar (mantener presionado) / Volver. Luego: "Devolver al local" → `Devolví el pedido`.

#### D-07 Entrega finalizada
- **Propósito:** cierre claro. **Datos:** "¡Listo!" + "Apagamos tu ubicación." + resumen (hora, comercio). **Acciones:** "Próxima entrega" (si hay) / "Volver al inicio". Es el lugar donde aparece la nutria (éxito).

#### D-08 Historial y perfil
- **Datos:** entregas de hoy (sin importes de otros comercios), estado de permisos, versión, cerrar sesión. **Estados:** vacío "Todavía no hiciste entregas hoy".

### Seguimiento del cliente

#### C-01 Seguimiento
- **Propósito:** responder "¿cómo va mi pedido?" sin instalar nada. Wireframe `06`.
- **Datos públicos mínimos** (`PROPOSED`, a revisar por seguridad): nombre del comercio, n.º corto, ítems y cantidad, total si existe, tipo de entrega, nombre de pila del repartidor, ubicación aproximada **solo** en `picked_up`/`in_transit`, hora de última actualización. **Nunca:** teléfonos, dirección completa (solo calle sin número o "A domicilio"), otros pedidos, historial o ruta.
- **Variantes:** `confirmed`, `preparing`, `ready` (retiro y envío), `in_transit` (con mapa), `delivered` (sin mapa), `cancelled`, entrega con problema. Los textos están en `docs/02` F8.
- **Acciones:** "Escribir al comercio" (enlace `wa.me` al número del comercio; no revela datos del cliente). Sin cancelar ni editar.
- **Estados:** carga con esqueleto del estado; error "No pudimos actualizar" + último dato conocido; offline: "Sin conexión. Mostrando lo último que supimos (hace 3 min)"; sin ubicación disponible: estado sin mapa + "Todavía no tenemos la ubicación del repartidor".

#### C-02 Enlace inválido o vencido
- Mensaje único para token inexistente, vencido o mal formado: "Este enlace no es válido o venció." + "Si estás esperando un pedido, escribile al comercio." Sin pistas de si el pedido existe. Vencimiento del token: `OPEN`.

## 4. Flujos críticos resueltos tarea por tarea

Se cuentan **interacciones** (toques/clics/teclas) desde que la persona está mirando la pantalla de origen. Metas `PROPOSED`; se miden en el piloto.

### T1 — Revisar y confirmar un borrador (Staff*)

| Caso | Pasos | Interacciones |
| --- | --- | --- |
| **A. Borrador limpio** | 1) Llega el aviso; el primer borrador de la cola ya está abierto. 2) Lee el resumen contra el mensaje resaltado. 3) **Confirmar** (`Enter` o clic). Aparece el toast con "Avisar al cliente" | **3** (1 si ya estaba abierto) |
| **B. Falta la dirección** | 1) Abrir el borrador. 2) El campo "Dirección" está en ámbar con "Falta"; si el cliente mandó ubicación, se ofrece "Usar ubicación recibida" (1 clic); si no, "Pedir dato por WhatsApp" (abre `wa.me` con texto sugerido) o escribirla. 3) Campo completo → el botón se habilita. 4) **Confirmar** | **4–5** |
| **C. Dato dudoso (IA no estaba segura)** | 1) Abrir. 2) El ítem dudoso ("2 grandes: ¿muzzarella o napolitana?") muestra sus alternativas. 3) Elegir alternativa o "Revisado". 4) **Confirmar** | **4** |
| **D. Audio sin transcribir** | 1) Abrir. 2) Escuchar el audio o "Abrir en WhatsApp". 3) Cargar los ítems a mano (campos ya presentes, vacíos). 4) **Confirmar** | depende del pedido |
| **E. IA caída** | Igual a D; banner "No pudimos armar el borrador" | depende |

Reglas comunes: nunca hay diálogo de "¿Seguro?" al confirmar (se corrige cancelando desde el pedido); el toast de confirmación dura 8 s y ofrece "Copiar aviso con el enlace" y "Abrir en WhatsApp" (o envío automático si Q-06 = sí); **Confirmar y siguiente** salta al próximo `awaiting_review`.

### T2 — Asignar repartidor (Staff*)

1) En la tarjeta del pedido (`confirmed`/`preparing`/`ready`) clic en **Asignar**. 2) Elegir repartidor en el selector (muestra "Libre / En entrega / Sin conexión"). Fin: **2 interacciones**. En modo `offer`, la tarjeta pasa a "Ofrecida a Joaquín" y mantiene un contador. Reasignar: mismos 2 pasos (+ confirmación suave si ya fue aceptada).

### T3 — Avanzar la preparación

Un toque por paso en la tarjeta ("Empezar a preparar", "Marcar listo"). Deshacer el último paso desde el detalle. Para pedidos de retiro, el último botón es "Retirado por el cliente".

### T4 — Completar una entrega (Repartidor)

Desde la notificación: 1) abrir · 2) **Aceptar** (solo `offer`) · 3) **Navegar** (se va a la app de mapas) · 4) **Retiré el pedido** · 5) **Salí a entregar** · 6) **Entregado** (mantener ~0,6 s). **Seis acciones, ninguna requiere escribir.** Entre una y otra, el repartidor no tiene que buscar nada: la pantalla siempre muestra el siguiente paso.

### T5 — Cliente mira su pedido

Abre el enlace: **0 interacciones** para ver el estado. Se actualiza solo.

### T6 — Reconectar WhatsApp (`owner`)

Banner rojo → **Reconectar** → (QR) escanear con el teléfono del comercio → "Conectado" y el banner desaparece. Meta: 3 interacciones propias. Mientras tanto, "Cargar pedido a mano" sigue disponible.

### T7 — Cancelar un pedido (Staff*)

Detalle (P-06) → **Cancelar pedido** → elegir motivo (obligatorio) → **Confirmar cancelación**. **3 interacciones.** Si la entrega ya fue retirada, el botón se reemplaza por "Resolver entrega" con una explicación.

### T8 — Entrega no realizada (Repartidor)

**No pude entregar** → elegir motivo → mantener para confirmar → **Devolví el pedido** al volver al local. 4 interacciones; sin escribir.

## 5. Qué necesita la UI del backend (datos que hay que garantizar)

Esto es lo que el diseño asume y que hay que verificar contra el modelo de datos (`docs/04`, pendiente):

| Necesidad de la UI | Detalle |
| --- | --- |
| **Salida de la IA por campo** | Por cada campo del borrador: `value`, `status` (`ok` / `uncertain` / `missing`), `reason` (texto corto para mostrar), `source_message_ids[]`, y alternativas sugeridas cuando es dudoso. Sin esto no se puede mostrar incertidumbre ni resaltar el origen |
| **Versionado del borrador** | `version` para control optimista y para "Actualizar borrador" proponiendo diferencias sin pisar ediciones |
| **Acciones permitidas** | `allowed_actions[]` por pedido y por entrega, calculado en el servidor según rol y estado |
| **Clave de idempotencia** | En confirmar, cancelar y cambios de estado del repartidor (reintentos y cola offline) |
| **Mensajes** | Tipo (`text` / `audio` / `location` / `unsupported`), estado de medio y de transcripción (`pending` / `ok` / `failed`), texto de la transcripción editable, coordenadas y nombre en ubicación, `direction` (in/out), hora del proveedor |
| **Conversación** | `unread_count`, último mensaje, pedido abierto asociado, existencia de mensajes posteriores al borrador |
| **Cliente** | Historial por comercio (pedidos previos, direcciones usadas). Nada entre comercios |
| **Pedido** | `short_code` legible, `fulfillment_type`, `payment_method` (informativo), `notes`, dirección en texto + coordenadas, total opcional, `origin`, `reviewed_by`/`confirmed_at`, `reject_reason`/`cancel_reason` |
| **Entrega** | repartidor, `attempt`, `failure_reason`, `offer_expires_at`, hora de cada transición y **quién** la hizo (auditoría; incluye "en nombre de") |
| **Repartidor** | `status`, `last_seen_at`, `gps_status` (`active` / `no_signal` / `denied`), `last_location_at`, entrega activa actual |
| **WhatsApp** | `connection_state`, `last_heartbeat_at`, `last_inbound_at`, número conectado, motivo de caída |
| **Configuración** | `assignment_mode`, zona horaria, moneda, umbrales de antigüedad, qué campos son esenciales (si es configurable) |
| **Seguimiento público** | Endpoint por token que devuelve **solo** el conjunto mínimo de C-01, ubicación únicamente si la entrega está activa y con precisión reducida, y un `updated_at`. Política de vencimiento del token |
| **Tiempo real** | Canal por comercio para bandeja/tablero; canal por entrega para el repartidor; el cliente por token. Reconexión con estado de "última sincronización" |
| **Notificaciones push (repartidor)** | Proveedor y manejo de tokens (`docs/03`/`12`) |
| **Motivos** | Listas cerradas (enum) para rechazo, cancelación y fallo de entrega |

## 6. Responsive

| Experiencia | Anchos | Comportamiento |
| --- | --- | --- |
| Panel | **≥1280:** 3 columnas en Bandeja; tablero de 4 columnas + "Cerrados hoy" plegada; drawer lateral | Densidad de escritorio (14 px) |
| | **1024–1279:** Bandeja en 2 columnas (lista + hilo); el borrador abre como panel deslizante de ~420 px | Tablero 4 columnas con tarjetas compactas |
| | **768–1023 (tablet):** navegación inferior; Bandeja en 2 niveles (lista → hilo con borrador en una hoja inferior); tablero con scroll horizontal por columnas, una a la vez con segmentos arriba | Targets 44 px |
| | **<768 (celular):** una columna; navegación inferior; Bandeja → hilo → borrador como pantallas apiladas con botón "Volver"; la acción **Confirmar** queda fija abajo | Texto base 16 px |
| Repartidor | 320–430 px vertical (tablet y horizontal: no objetivo del MVP) | Una columna; acción primaria fija abajo, a 16 px del borde (zona del pulgar); respeta zonas seguras (notch y barra de gestos) |
| Cliente | 320 px a escritorio | Contenido en columna única de ancho máximo ≈ 480 px, centrada en pantallas grandes; mapa de alto fijo (≈ 200 px) |

El wireframe `08` muestra la Bandeja en tablet y celular. El wireframe `07` resume los estados y los roles.

## 7. Estados globales (patrón único para toda la interfaz)

| Estado | Patrón | Regla |
| --- | --- | --- |
| **Carga** | Esqueleto con la forma del contenido; spinner solo en botones | No mostrar esqueleto si responde en menos de 300 ms; no mover el layout al llegar los datos |
| **Vacío** | Ilustración liviana de la nutria + 1 línea de explicación + 1 CTA | El CTA siempre lleva a una acción real. El vacío "bueno" (nada pendiente) se celebra sobriamente |
| **Error recuperable** | Qué pasó + qué hacer + botón Reintentar; en línea, junto a lo que falló | Sin códigos técnicos ni culpa al usuario |
| **Error de permiso** | "No tenés permiso para esto" + a quién pedírselo | Los controles prohibidos se ocultan; si se muestran, deshabilitados con motivo |
| **Offline** | Franja fija arriba, color `neutral`/`warning`, con hora del último dato | Panel: lectura sí, acciones de estado no. Repartidor: cola local de pasos. Cliente: último dato con hora |
| **Desconexión de servicio** (WhatsApp, GPS, mapas) | Banner específico, persistente hasta resolverse, con acción directa | Ver `docs/02` F9 |
| **Sesión vencida** | Vuelve a ingreso conservando destino | No pierde borradores en edición (se guardan localmente) |

## 8. Sistema de componentes

Todos usan los tokens de `design/tokens/`. Nomenclatura en inglés para el código (`PascalCase`), etiquetas en español.

### 8.1 Catálogo

| Componente | Variantes y estados | Notas |
| --- | --- | --- |
| `Button` | `primary` (lima + texto verde), `secondary` (neutral), `ghost`, `danger`; tamaños `md` (44) y `driver` (48/56); estados hover, foco, presionado, **disabled con motivo visible**, loading | Un solo `primary` por pantalla |
| `HoldButton` | Variante del repartidor para acciones irreversibles | Anillo de progreso 600 ms; si se suelta antes, se cancela; alternativa accesible: toque + diálogo de confirmación (para lectores de pantalla y motricidad reducida) |
| `StatusChip` | `order.*` y `delivery.*` según §8.2; siempre ícono + texto | Dos chips por pedido (nunca fusionados) |
| `FieldFlag` | `ok`, `uncertain`, `missing` — ícono, color, texto ("Revisá" / "Falta") | Va dentro del campo; no depende solo del color |
| `Field` | texto, selector, cantidad (stepper), dirección con sugerencias | Etiqueta siempre visible (no solo placeholder); error en línea |
| `MessageBubble` | `text`, `audio`, `location`, `unsupported`, `system` (ej. "Pedido confirmado"); entrante/saliente | El audio muestra reproductor + transcripción rotulada como automática |
| `ConversationRow` | normal, no leído, con borrador por revisar, seleccionada | Insignia de pedido |
| `DraftPanel` | cabecera IA, lista de campos, pie con Confirmar y motivo | Es la pantalla P-04 |
| `OrderCard` | por columna; compacta/expandida | Una acción primaria contextual |
| `DeliveryBlock` | estado, repartidor, última ubicación, acciones | Reutilizado en tarjeta, detalle y Entregas |
| `DriverPicker` | lista con situación del repartidor | Ordena: libres primero |
| `Timeline` / `Stepper` | vertical compacta (cliente en móvil y detalle de pedido con "quién y cuándo"); horizontal solo si hay ancho (escritorio) | Estados: hecho, actual, pendiente. El prototipo usaba una barra horizontal de 5 pasos: en 320 px los rótulos no entran |
| `MapPanel` | con proveedor, **con respaldo sin mapa** | Etiqueta "ubicación aproximada" y hora de actualización |
| `Banner` | `info`, `warning`, `danger`; fijo o descartable | Banner de WhatsApp: fijo, no descartable |
| `Toast` | éxito, error; con acción | Éxitos 4–8 s; errores no se auto-cierran |
| `EmptyState` | con nutria, texto, CTA | Ilustración liviana, no bloquea |
| `Skeleton` | fila, tarjeta, campo | |
| `Sheet` / `Dialog` / `Drawer` | hoja inferior (móvil), diálogo (confirmaciones destructivas), drawer lateral (detalle) | Foco atrapado, `Esc` cierra, devuelve el foco |
| `ReasonPicker` | lista cerrada + nota opcional | Rechazo, cancelación, fallo de entrega |
| `GpsIndicator` | `active`, `no_signal`, `denied` | Siempre visible en la entrega activa |
| `ConnectionIndicator` | WhatsApp: `connected`, `reconnecting`, `disconnected` | En la barra superior del panel |
| `PermissionCard` | explica y pide permiso | App del repartidor |
| `CopyField` | enlace de seguimiento con "Copiar" | |

### 8.2 Estados a color, ícono y etiqueta (`PROPOSED`)

El color sale de `design/tokens/visual-tokens.md` §3. **Cada estado lleva ícono y texto además del color.**

| Estado | Semántica | Ícono (descripción) | Etiqueta |
| --- | --- | --- | --- |
| order `draft` | neutral | lápiz | Borrador |
| order `awaiting_review` | warning | ojo / lupa | Por revisar |
| order `confirmed` | progress | tilde | Confirmado |
| order `preparing` | progress | olla / reloj | En preparación |
| order `ready` | success (borde lima) | bolsa | Listo |
| order `completed` | success | tilde doble | Completado |
| order `cancelled` | neutral, tachado | cruz | Cancelado |
| order `rejected` | danger | prohibido | Rechazado |
| delivery `unassigned` | neutral (warning si el pedido está `ready`) | persona con signo "+" | Sin asignar |
| delivery `offered` | warning | campana | Ofrecida |
| delivery `accepted` | progress | persona con tilde | Aceptada / Asignada |
| delivery `at_pickup` | progress | tienda | En el local |
| delivery `picked_up` | progress | caja | Retirada |
| delivery `in_transit` | progress (énfasis) | scooter | En camino |
| delivery `delivered` | success | casa con tilde | Entregada |
| delivery `failed` | danger | alerta | No entregada |
| delivery `returned` | neutral | flecha de retorno | Devuelta |

Los íconos concretos dependen del set a elegir (`OPEN`); lo que se fija es el **concepto**.

## 9. Microinteracciones y feedback

| Momento | Feedback | Duración / regla |
| --- | --- | --- |
| Llega un borrador | Fila entra desde arriba; insignia del menú "late" una vez; sonido suave si está activado; el título de la pestaña muestra "(2) Llevi" | 200 ms; sonido opcional, apagado por defecto en el primer uso hasta que la persona lo active (los navegadores bloquean audio sin gesto previo) |
| Campo que se completa | Pasa de ámbar a neutro con un tilde; el contador "Falta: …" se actualiza | 150 ms |
| Botón Confirmar pasa a habilitado | Se rellena de lima; pequeño énfasis | 150 ms; sin parpadeo |
| Pedido confirmado | El botón muestra tilde; el borrador "se va" hacia la lista de Confirmados; toast "Pedido #1042 confirmado" con **Copiar aviso** / **Abrir en WhatsApp** | 300 ms; toast 8 s |
| Avance de preparación | La tarjeta cambia de columna con una transición corta; no se pierde de vista | 200 ms |
| Asignación | El chip cambia a "Ofrecida"/"Asignada" con el nombre; si la oferta vence, el chip pasa a ámbar | Inmediato |
| Entrega retirada/en camino (repartidor) | Vibración corta + "Deshacer" 5 s | El envío real se difiere esos 5 s (`PROPOSED`) |
| `Entregado` (repartidor) | Anillo de progreso al mantener presionado; vibración y pantalla D-07 | 600 ms |
| GPS | Punto verde pulsante "GPS activo"; al terminar, "Apagamos tu ubicación" | Ver F7 |
| Pérdida de conexión | Franja que baja desde arriba; al volver, "Conectado de nuevo" 2 s | |
| Actualización del cliente | El estado cambia con un fundido; el pin del repartidor se desplaza suave entre posiciones y muestra "hace X s" | 300 ms; sin animación si hay `prefers-reduced-motion` |

**Reglas generales:** toda acción da respuesta visible en menos de 100 ms (optimista cuando es seguro, con estado "enviando" cuando no); las animaciones no bloquean la acción siguiente; con `prefers-reduced-motion` se reemplazan por cambios de opacidad. Háptico y sonido son siempre opcionales y nunca el único canal.

## 10. Copy y tono (`PROPOSED`)

Español rioplatense, voseo, frases cortas, verbos de acción ("Confirmá", "Asigná", "Reintentá"). Cercano pero sin diminutivos ni exclamaciones en acciones operativas. La nutria puede aparecer en frases de éxito/vacío ("¡Listo!", "Todo al día").

| Contexto | Hacer | Evitar |
| --- | --- | --- |
| IA | "Armado por IA · requiere tu revisión" | "Pedido tomado automáticamente", "La IA confirmó" |
| WhatsApp | "Conectá el número de tu comercio" · "Estamos probando esta conexión con comercios del piloto" | "Funciona con cualquier WhatsApp" (CLAUDE.md) |
| Fallos | "No pudimos transcribir el audio. Escuchalo o cargá el pedido a mano." | "Error 500", "Algo salió mal" sin salida |
| Cliente | "Tu pedido va en camino" | Datos internos ("repartidor #3 aceptó") |
| Estados vacíos | Una línea + una acción | Párrafos |

## 11. Accesibilidad

Objetivo `PROPOSED`: **WCAG 2.2 nivel AA** en las tres experiencias.

- **Contraste:** texto normal ≥ 4,5:1; texto grande y componentes no textuales ≥ 3:1. Los pares de la paleta están medidos en `visual-tokens.md` §8. Restricciones derivadas: la **lima** no se usa como texto ni como ícono sobre claro (1,73:1) y la **salvia** no se usa para texto chico (4,13:1); el ámbar y el rojo del prototipo se corrigieron para texto.
- **Nunca solo color:** todo estado lleva ícono y texto (§8.2). Los campos `missing`/`uncertain` llevan etiqueta ("Falta", "Revisá") además del ámbar; el botón deshabilitado dice por qué.
- **Tamaños táctiles:** panel y cliente ≥ 44×44 px; **repartidor ≥ 48 px, acción principal ≥ 56 px**, con ≥ 8 px entre objetivos (WCAG 2.5.8 exige 24 px; se apunta más alto por uso en movimiento y con guantes).
- **Uso con una mano (repartidor):** acciones principales y secundarias en el 40 % inferior de la pantalla, alineadas al centro/derecha; sin gestos que exijan dos manos ni arrastres de precisión; sin dependencias de deslizar para completar un paso (el "mantener presionado" tiene alternativa de toque + confirmación); texto ≥ 16 px; datos clave (dirección, cobro) en 20 px+; modo con luz de día como base y **modo oscuro `OPEN`** para la noche.
- **Teclado (panel):** orden de foco lógico, foco visible (anillo de 2 px), todos los controles alcanzables, atajos descriptos en §2.2 y desactivables; sin trampas de foco salvo en diálogos (con `Esc`).
- **Lectores de pantalla:** nuevo borrador anunciado en una región `aria-live="polite"`; chips con texto accesible ("Pedido: por revisar. Entrega: sin asignar"); campos con etiqueta asociada; el reproductor de audio con controles etiquetados y la **transcripción como texto** al lado; imágenes de la nutria decorativas (`alt=""`), salvo que transmitan estado.
- **Texto ampliable:** funcional hasta 200 % sin pérdida de contenido; no usar alturas fijas en tarjetas.
- **Movimiento:** respeta `prefers-reduced-motion`; nada parpadea más de 3 veces por segundo.
- **Idioma y formato:** `lang="es-UY"`; fechas y horas en formato local (24 h), importes con separadores locales y símbolo de moneda (Q-07).
- **Mapas:** nunca son la única fuente: siempre hay dirección en texto y ubicación textual ("hace 20 s") (el mapa no es accesible para lectores de pantalla).
- **Errores:** en línea, asociados al campo, con instrucción de corrección.

## 12. Qué se reutiliza y qué no del prototipo (`prototype/index.html`)

El prototipo es **una maqueta con datos ficticios, sin backend**, de una sola página; no es especificación ni código de producto (`prototype/README.md`, `docs/15` C-7). No se modifica. Queda como **referencia visual** de lo siguiente.

| Pantalla / elemento del prototipo | Decisión | Motivo |
| --- | --- | --- |
| Bandeja de 3 columnas (lista · hilo · borrador) | **Se reutiliza como referencia de layout** | Resuelve bien la revisión sin cambiar de pantalla; ver wireframe `01` |
| Tarjeta de borrador con chip "Armado por IA", campos ámbar "faltantes" y botón deshabilitado | **Se reutiliza el concepto** | Se amplía con estado `uncertain`, mensajes de origen y motivo del bloqueo |
| Burbujas de audio con transcripción y tarjeta de ubicación | **Se reutiliza** | Se agregan estados de transcripción y "no compatible" |
| Chips de estado separados para pedido y entrega en la tarjeta | **Se reutiliza** | Refleja la regla de estados separados |
| Barra de pasos del seguimiento del cliente | **Se reutiliza** como referencia de `Stepper` | Se ajusta a los estados nuevos y a modalidad retiro/envío; pasa a vertical en 320 px |
| Marco de teléfono + una acción primaria grande del repartidor | **Se reutiliza el concepto** | Se re-diseña como pantalla guiada por pasos con `HoldButton` y barra de GPS |
| Paleta, radios (16 px) y sombra | **Se reutiliza** | Ahora formalizados en `tokens.css`, con contrastes corregidos |
| Imágenes de la nutria (`prototype/assets/*`, recortes de la hoja) | **Solo como referencia** | Son recortes de baja resolución de la hoja; faltan exportaciones definitivas (§13) |
| Estados en español (`en_preparacion`, `en_camino`…) | **No** | Reemplazados por los estados `PROPOSED` en inglés |
| Tablero de 4 columnas sin "Por revisar" y sin "Cerrados" | **No** | Se agrega "Por revisar" y se plegan los cerrados |
| Ítems "Repartidores" y "Productos" deshabilitados | **No** | "Repartidores" pasa a P-08; "Productos" queda `OPEN` (fuera de `docs/01`) |
| Un único repartidor visible en su app y asignación por `<select>` | **No** | El selector real muestra situación y disponibilidad |
| "Llega en ~12 min" (ETA) | **No** | Es un dato inventado; requiere proveedor de rutas (D-09). No se promete ETA |
| Mapa dibujado con emojis; íconos con emojis | **No** | Se reemplazan por `MapPanel` y un set de íconos (`OPEN`) |
| Confirmar enviando automáticamente "¡Listo!, pedido confirmado" al cliente | **No** | Es un mensaje saliente; depende de Q-06 |
| Pago como campo bloqueante sin discusión | **No como está** | Pasa a ser esencial **informativo** `PROPOSED`, a confirmar con PM |
| Tipografía por CDN de Google | **No para producción** | Autoalojar si se adopta (privacidad y disponibilidad) |
| Tamaño base 14 px también en móvil | **No** | Móvil usa 16 px |
| El mapa del seguimiento se muestra siempre en "en camino" | **Se ajusta** | Solo en `picked_up`/`in_transit`; no hay mapa si no está activa |

## 13. Referencias visuales que faltan (no se inventan)

Existe únicamente `design/references/mascot/branding-sheet-v1.webp` (nutria con gorra y hoodie verdes con "L", wordmark "Llevi", valores, paleta, lema, tarjeta de seguimiento de ejemplo). Falta:

1. **Logo/wordmark** en vector o PNG con transparencia (hoy solo está dentro de la hoja; el prototipo lo usa recortado con un filtro).
2. **Poses de la nutria exportadas** en alta resolución y fondo transparente, con variantes para: estado vacío, éxito, error leve, esperando, "asomándose", y una versión sin gorra si se necesita.
3. **Ícono de la app del repartidor** y favicon en tamaños de tienda.
4. **Set de íconos** de interfaz (hoy se usan emojis en el prototipo).
5. **Referencias de UI** (`design/references/ui/` vacía): ninguna pantalla aprobada, ni de panel, ni de repartidor, ni de seguimiento.
6. **Estilo de mapa** (colores de calles, pin del repartidor, pin del comercio) a definir junto con el proveedor (D-09).
7. **Modo oscuro** (paleta) para el repartidor de noche.
8. **Confirmación formal de la paleta y la tipografía** (siguen provisionales, D-11b) y definición de los semánticos success/warning/danger, que **no vienen de la hoja** sino que son derivados.
9. **Ejemplos de tono de voz** aprobados para los mensajes que se vean fuera del panel (aviso al cliente, textos de seguimiento).

## 14. Decisiones propuestas y preguntas abiertas

### Propuestas para `docs/08` (todas `PROPOSED`)

| ID sugerido | Propuesta |
| --- | --- |
| UX-01 | Catálogo de estados de pedido y entrega, matrices de transición y rol que ejecuta cada una (`docs/02` §2) |
| UX-02 | Agregar `cancelled` como estado terminal de entrega (o usar `failed` + `failure_reason = order_cancelled`) |
| UX-03 | `assignment_mode` configurable por comercio: `direct` o `offer` (según Q-01) |
| UX-04 | Datos esenciales para confirmar: ítem(s), modalidad, dirección/ubicación (envío), forma de pago informativa; teléfono desde el canal |
| UX-05 | Campos dudosos esenciales requieren "Revisado" explícito antes de confirmar |
| UX-06 | Nuevos mensajes sobre un borrador **proponen** cambios y nunca pisan lo editado; después de confirmar no modifican el pedido |
| UX-07 | MVP mínimo **sin envío desde la bandeja**: enlace `wa.me` + copiar (condicional a Q-06) |
| UX-08 | Ventanas de ubicación: captura desde `accepted` hasta el fin; cliente solo en `picked_up`/`in_transit`, precisión reducida (`VALIDATION_PENDING`, D-08) |
| UX-09 | Información pública mínima del seguimiento (C-01) y mensaje único de enlace inválido |
| UX-10 | Navegación del repartidor con app de mapas externa (no ruta embebida) |
| UX-11 | Cola local de pasos del repartidor sin conexión y "Deshacer 5 s" para pasos reversibles |
| UX-12 | Cliente sin acciones en el MVP (cancelar/editar se hace por WhatsApp) |
| UX-13 | `owner` configura; `staff` opera |
| UX-14 | Objetivo de accesibilidad WCAG 2.2 AA; tokens de contraste corregidos |
| UX-15 | El panel pide `allowed_actions` al servidor, no duplica la matriz |

### Preguntas abiertas

1. Q-01: ¿repartidores del comercio o de Llevi? (define `direct`/`offer` y la pantalla D-04)
2. Q-06: ¿el MVP responde por WhatsApp desde la bandeja? (también define cómo le llega el enlace de seguimiento al cliente)
3. ¿Hay menú/catálogo en el MVP? (`docs/01` no lo menciona; condiciona el borrador y el total)
4. ¿Qué campos son esenciales exactamente? (en particular, ¿forma de pago?)
5. ¿Se permite saltar `preparing` (TO-09)?
6. ¿El repartidor puede liberar una entrega ya aceptada en modo `direct`?
7. ¿Vencimiento del token de seguimiento y duración de la oferta?
8. ¿Cómo ingresa el repartidor (SMS/WhatsApp/correo)?
9. ¿El comercio quiere un aviso automático al cliente tras confirmar? (Q-06)
10. ¿Costo de envío y hora pedida por el cliente entran en el pedido? No están en `docs/01`.
11. ¿Quién escanea el QR en el piloto? (Q-05)

### Supuestos propios

- El comercio opera mayormente desde una computadora o tablet en el local; el celular es de apoyo.
- El repartidor usa Android o iOS recientes con datos móviles; no hay objetivo de tablet.
- La ventana de acumulación de mensajes es corta (segundos); su duración la define `docs/05`.
- Un comercio tiene un solo número de WhatsApp y una sola sede en el MVP.
