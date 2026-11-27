# 03 — Arquitectura técnica

> **Versión 0.2** · 2026-11-27 · Autor: Arquitecto / Tech Lead (Agente 3). Fase de **diseño y documentación**: no hay código ni carpetas de aplicación (`apps/`, `packages/`, `infra/`) hasta que el alcance (G-1) esté aprobado.
> Contratos de API y eventos: [`12-api-contracts.md`](12-api-contracts.md). Entornos, costes y despliegue: [`13-deployment-and-infrastructure.md`](13-deployment-and-infrastructure.md). Modelo de datos definitivo: `04-data-model.md` (pendiente, Fase 2). Integraciones de WhatsApp e IA: `05-integrations.md` (en paralelo).

## 0. Cómo leer este documento

**Etiquetas de estado.** Solo es `CONFIRMED` lo que confirmó el usuario. Mapeo con `08-decisions-and-open-questions.md`: `CONFIRMED` = Confirmada · `PROPOSED` = Propuesta · `VALIDATION_PENDING` = Pendiente de validación · `OPEN` = pregunta abierta sin recomendación firme.

**En este documento no hay decisiones nuevas en estado `CONFIRMED`.** Lo vigente y confirmado viene de `docs/08`: D-01 (no es un marketplace), D-04 (la IA nunca confirma pedidos) y la separación de estados pedido/entrega (D-07). `docs/15` registra además D-13 (el comercio opera desde WhatsApp y desde la bandeja de Llevi), todavía no volcada a `docs/08`.

**Lo comprobado vs. lo supuesto.** Cada afirmación sobre límites, precios o capacidades de terceros lleva el marcador **[V]** (verificada hoy, 2026-11-27, en documentación primaria; ver §15) o **[S]** (supuesto / de memoria / no verificado: hay que comprobarlo antes de depender de ella) o **[L]** (verificada ejecutando el comando en este contenedor; ver doc 13 §9).

**Plantilla de decisión.** Cada decisión `ARQ-xx` indica: Contexto · Decisión · Alternativas · Motivo · Impacto · Riesgos. Los `ARQ-xx` son identificadores de este documento; el líder los consolida en `docs/08`.

## 1. Resumen

Llevi se construye como un **monolito modular en TypeScript** dentro de un monorepo: una web Next.js (panel del comercio y seguimiento del cliente), una app Expo (repartidor) y **un servicio Node propio** con dos procesos (API HTTP + workers BullMQ). Supabase aporta PostgreSQL (fuente de verdad), Auth, Storage privado y Realtime. Redis es solo cola/coordinación. WhatsApp y la IA entran por **interfaces de proveedor** con implementaciones intercambiables y una implementación simulada para desarrollo.

La decisión más importante de este documento es **ARQ-01**: el backend de negocio vive en un servicio Node separado (no en route handlers de Next.js ni en Edge Functions), porque los workers de BullMQ necesitan procesos de larga duración y Edge Functions tiene límites que no los admiten **[V]**.

### 1.1 Componentes (propuesta; conserva la tabla vigente de v0.1)

| Componente | Propuesta | Estado |
| --- | --- | --- |
| Web del comercio | Next.js (App Router) | PROPOSED (D-05) |
| App del repartidor | Expo / React Native (SDK 58 es el vigente en la doc de Expo **[V]**) | PROPOSED (D-05) |
| Seguimiento del cliente | Next.js, misma app, otro hostname | PROPOSED (ARQ-02) |
| Backend de negocio | **Servicio Node propio**: API HTTP + workers | PROPOSED (ARQ-01) |
| Base de datos | Supabase PostgreSQL | PROPOSED (D-05) |
| Autenticación y permisos | Supabase Auth + RLS + autorización en el backend | PROPOSED (D-05, ARQ-04/05) |
| Tiempo real | Supabase Realtime (Broadcast privado con RLS) | PROPOSED (ARQ-06) |
| Archivos (audios/adjuntos) | Supabase Storage, buckets privados | PROPOSED (ARQ-10) |
| WhatsApp | Interfaz `MessagingProvider`; Evolution API candidata prioritaria del prototipo; Meta Cloud API potencial | PROPOSED (ARQ-08) · D-02/D-03 VALIDATION_PENDING |
| Cache, cola, debounce | Redis + BullMQ | PROPOSED (D-06, ARQ-07) |
| IA | Interfaz `AiProvider` (transcripción + extracción) con revisión humana | PROPOSED (ARQ-13) · proveedor OPEN |
| Mapas | Interfaz `MapsProvider`; proveedor por evaluar | OPEN (D-09, ARQ-18) |

## 2. Arquitectura general

### 2.1 Diagrama lógico (vigente desde v0.1)

```text
Cliente (WhatsApp)
      │
      ▼
[Proveedor WhatsApp] ──webhook──▶ [API: valida firma + encola]
                                        │
                                        ▼
                                  [Redis / BullMQ]  (acumulación, debounce, jobs)
                                        │
                                        ▼
                         [Worker: transcribe, interpreta → borrador]
                                        │
                                        ▼
                              [Supabase PostgreSQL]  ◀── fuente de verdad
                                   │          │
                         Realtime  │          │ RLS
                                   ▼          ▼
                     Panel comercio (Next.js)   App repartidor (Expo)
                                   │
                                   ▼
                     Seguimiento cliente (Next.js, token)
```

Ajuste respecto de v0.1: el webhook **persiste primero en PostgreSQL** (bandeja de entrada `inbound_events`) y después encola. Así perder Redis no pierde mensajes (ver §6).

### 2.1b Reglas vigentes (heredadas de v0.1, sin cambios)

1. **Webhook liviano:** solo valida autenticidad, persiste/encola y responde. No procesa.
2. **PostgreSQL es la fuente de verdad.** Los mensajes originales se guardan en PostgreSQL; Redis agrupa los mensajes entrantes antes de procesarlos (enfoque provisional, D-06). Redis es cache y cola; perder Redis no debe perder pedidos confirmados.
3. **Aislamiento entre comercios:** toda tabla operativa lleva `merchant_id` (o relación de acceso explícita) y RLS activa. Mensajes de distintos comercios nunca se mezclan.
4. **Adaptador de WhatsApp:** el dominio no depende de un proveedor concreto; Evolution API y Meta Cloud API entran detrás de la misma interfaz.
5. **Idempotencia:** cada mensaje entrante tiene id externo único; reprocesarlo no crea duplicados.
6. **Pedido y entrega** son entidades con estados separados.
7. **Secretos** solo por variables de entorno.

### 2.2 Diagrama de contenedores

```mermaid
flowchart LR
  subgraph Usuarios
    CLI["Cliente final<br/>WhatsApp"]
    CWEB["Navegador del cliente<br/>seguimiento por enlace"]
    PANEL["Navegador del comercio<br/>owner / staff"]
    DRV["App repartidor<br/>Expo"]
  end

  WA["Proveedor de mensajeria<br/>Evolution API / Meta Cloud API / Fake"]

  subgraph Llevi["Servicios propios"]
    WEB["apps/web<br/>Next.js: panel + seguimiento"]
    API["apps/api<br/>Node: API HTTP + webhooks"]
    WRK["apps/api<br/>Node: workers BullMQ<br/>mismo codigo, otro proceso"]
    RED[("Redis<br/>cola, debounce, locks<br/>NO es fuente de verdad")]
  end

  subgraph SB["Supabase"]
    PG[("PostgreSQL<br/>fuente de verdad + RLS")]
    AUTH["Auth"]
    ST["Storage privado<br/>audios y adjuntos"]
    RT["Realtime<br/>Broadcast privado"]
  end

  AI["Proveedor de IA<br/>transcripcion + extraccion"]
  MAPS["Proveedor de mapas<br/>por evaluar"]

  CLI <--> WA
  WA -- "webhook" --> API
  WRK -- "enviar mensaje" --> WA
  PANEL --> WEB
  CWEB --> WEB
  WEB -- "SSR + proxy de sesion" --> API
  PANEL -- "lecturas con RLS + Realtime" --> SB
  PANEL -- "mutaciones" --> API
  DRV -- "mutaciones + ubicacion" --> API
  DRV -- "notificaciones Realtime" --> RT
  CWEB -- "polling con token" --> API
  API --> PG
  API --> RED
  API --> ST
  WRK --> RED
  WRK --> PG
  WRK --> ST
  WRK --> AI
  API --> MAPS
  PG -- "triggers: realtime.send" --> RT
  WEB --> AUTH
  DRV --> AUTH
  API -- "valida JWT" --> AUTH
```

### 2.3 Qué corre dónde

| Pieza | Runtime / host (propuesto) | Procesos | Notas |
| --- | --- | --- | --- |
| `apps/web` (Next.js) | Vercel o contenedor Node (ver ARQ-16) | SSR + route handlers **finos** | Sin lógica de negocio ni acceso con clave secreta de Supabase. Dos hostnames: `app.*` (panel) y `t.*` (seguimiento) |
| `apps/api` — proceso `http` | Contenedor Node 22 siempre encendido | 1–2 réplicas | Webhooks, API REST `/v1`, emisión de eventos |
| `apps/api` — proceso `worker` | Contenedor Node 22 siempre encendido | 1 réplica en el piloto | Consumidores BullMQ, schedulers (reconciliador, retención, salud de canales) |
| Redis | Contenedor/servicio gestionado con AOF y `noeviction` | 1 | BullMQ lo exige **[V]** (ARQ-07) |
| PostgreSQL, Auth, Storage, Realtime | Supabase (proyecto por entorno) | — | Staging y producción en proyectos distintos |
| App repartidor | Dispositivo del repartidor; builds con EAS | — | Ubicación en segundo plano exige *development build*, no Expo Go **[V]** |
| Supabase Edge Functions | **No se usan en el MVP** | — | Ver ARQ-01 |

## 3. Decisiones de arquitectura

### ARQ-01 — Dónde vive el backend de negocio · PROPOSED

- **Contexto.** Hace falta: recibir webhooks y responder rápido, ejecutar jobs de larga duración (descarga de audio, transcripción, extracción con IA, agrupación con *debounce*, reintentos), emitir eventos y aplicar reglas de negocio (transiciones de estado, asignación). `docs/03` v0.1 ya propone Redis + BullMQ.
- **Decisión.** Un **servicio Node.js (TypeScript) propio**, un único código con dos puntos de entrada: `http` (API + webhooks) y `worker` (BullMQ). Next.js queda como capa de presentación (SSR, manejo de cookie de sesión, páginas); sus route handlers no contienen reglas de negocio.
- **Alternativas.**
  - **A. Todo en route handlers de Next.js.** Descartada: en plataformas serverless no hay proceso persistente para un `Worker` de BullMQ (conexiones bloqueantes a Redis, *graceful shutdown*), el ciclo de vida lo decide la plataforma y se acopla la lógica de negocio al despliegue de la web. Next.js sí es adecuado para handlers finos **[V: la documentación de route handlers describe solicitud/respuesta, no workers]**.
  - **B. Supabase Edge Functions.** Descartada para el MVP. Límites **[V]** (`supabase.com/docs/guides/functions/limits`, actualizado 2026-11-20): memoria 256 MB, **CPU máxima 2 s por worker**, *wall clock* 150 s en Free / 400 s en planes pagos, sin Web Worker API ni librerías que requieran multihilo; 500.000 invocaciones/mes en Free y 2 millones en Pro. Eso no calza con workers BullMQ de larga duración ni con transcripciones largas. Sí podría servir más adelante como **receptor mínimo de webhooks** independiente del hosting del API (ver riesgo de disponibilidad del webhook), pero agrega un segundo runtime (Deno) sin necesidad hoy.
  - **C. Orquestación gestionada** (p. ej. colas/workflows de la plataforma web). Descartada por ahora: Vercel Queues/Workflows aparecen en su página de precios marcados *Beta* **[V]**; implica *lock-in* y contradice D-06.
  - **D. Microservicios separados** (API, ingestión, notificaciones). Descartada: sobreingeniería para un piloto.
- **Motivo.** Cumple las reglas del repo (webhook liviano; Redis no permanente), mantiene un solo lenguaje y un solo repositorio, y permite escalar el `worker` por separado más adelante sin reescribir.
- **Impacto.** Hay que operar un servicio siempre encendido (coste fijo bajo, ver §10 y doc 13). Los clientes no hablan con Supabase para mutar datos de negocio, solo para leer/escuchar (ARQ-03).
- **Riesgos.** El API es un punto único de falla para webhooks (mitigación: reconciliador + 200 rápido, ARQ-09). Un framework HTTP concreto (Fastify o Hono) se elige al crear el proyecto; no se justifica NestJS en el MVP.

### ARQ-02 — Monolito modular en monorepo (solo propuesta de estructura) · PROPOSED

- **Contexto.** Tres experiencias + backend comparten tipos, contratos y reglas de estado.
- **Decisión.** Un monorepo pnpm (pnpm 10 disponible en el entorno) con `apps/` y `packages/` compartidos (estructura en §13). Una sola app Next.js con **route groups** para panel y seguimiento, servida bajo dos hostnames para que las cookies de sesión del panel **no** existan en el origen del seguimiento. Si más adelante conviene aislar más, se separa `apps/tracking` sin tocar el resto.
- **Alternativas.** Repos separados (se duplican contratos); `apps/tracking` separada desde el inicio (más piezas que desplegar; se posterga); Turborepo/Nx desde el día 1 (opcional; se evalúa cuando los tiempos de CI lo pidan).
- **Motivo.** Menos fricción para un equipo chico; contratos tipados de punta a punta (Zod → tipos TS → OpenAPI).
- **Impacto.** Si el piloto no aprueba G-1, nada de esto se crea. Mientras tanto es solo propuesta.
- **Riesgos.** Expo + monorepo pnpm requiere configuración cuidadosa de Metro (hoisting); se resuelve en el *spike* del primer vertical. **[S]**

### ARQ-03 — Quién lee y quién escribe · PROPOSED

- **Contexto.** Supabase permite acceso directo a tablas con RLS desde el navegador/app; las reglas de negocio (transiciones, idempotencia, efectos secundarios) necesitan un lugar controlado.
- **Decisión.**
  - **Mutaciones de negocio: siempre por el API** (`/v1`).
  - **Lecturas de owner/staff** (listas, detalle, bandeja) y **escucha de eventos**: directamente contra Supabase con RLS activa y Realtime.
  - **Repartidor: sin acceso directo a tablas.** Lee y escribe por el API con DTOs reducidos (menos superficie de datos personales). Realtime solo para avisos (`driver:{id}`).
  - **Seguimiento del cliente: solo por el API** (endpoint público con token), nunca contra Supabase.
- **Alternativas.** (a) Todo por el API (BFF puro): más código y latencia, sin aprovechar RLS ni Realtime. (b) Todo por Supabase directo + funciones RPC: menos servicios, pero la lógica asíncrona (webhooks, IA) igual necesita un servicio; dos modelos de acceso distintos para repartidor/cliente.
- **Motivo.** Mantiene la lógica de negocio en un solo lugar y aprovecha RLS/Realtime donde son seguras y simples.
- **Impacto.** Toda política RLS debe cubrir **lectura** correcta; las políticas de escritura directa de los clientes se **deniegan** por defecto (solo el API/worker escribe).
- **Riesgos.** Dos caminos de acceso a los datos ⇒ doble verificación en las pruebas (ver §4.4).

### ARQ-04 — Multi-tenant · PROPOSED

- **Contexto.** CLAUDE.md: cada registro operativo lleva `merchant_id` o una relación de acceso explícita; nunca mezclar datos entre comercios; RLS activa en toda tabla con datos de comercios.
- **Decisión.** **Base compartida, esquema compartido, `merchant_id` en toda tabla operativa, RLS habilitada y *forzada*.** Membresía en una tabla `merchant_members(merchant_id, user_id, role)`; las políticas usan una función auxiliar estable `is_member(merchant_id, roles[])`. Defensa en profundidad:
  1. RLS en la base (lectura directa de owner/staff y todo lo que el API haga en nombre de un usuario).
  2. El API **deriva `merchant_id` del principal autenticado**, nunca del cuerpo ni de parámetros del cliente.
  3. La clave secreta de Supabase (`sb_secret_…`, rol `service_role`) **omite RLS** **[V]** y solo la usan workers y tareas de sistema; cada consulta del worker se hace a través de una capa de acceso que exige `merchant_id`.
  4. Prueba automática en CI: toda tabla de `public` tiene RLS activa y una suite con dos comercios verifica que A no ve ni escribe nada de B.
- **Alternativas.** Esquema por comercio o base por comercio (aislamiento más fuerte, pero migraciones y conexiones se multiplican: sobreingeniería a esta escala). *Claims* con la lista de comercios dentro del JWT vía *Custom Access Token Hook* (rápido en RLS, pero las revocaciones tardan hasta el refresco del token) **[V: el hook existe y permite agregar/quitar claims]**: se descarta para el MVP, se puede reconsiderar si el rendimiento lo exige.
- **Motivo.** Es el patrón estándar con Supabase, barato y suficientemente fuerte con las pruebas del punto 4. La membresía en tabla permite revocar acceso de inmediato.
- **Impacto.** Cada tabla nueva debe nacer con `merchant_id`, RLS y su prueba de aislamiento. Las tablas sin dueño directo (p. ej. un evento de webhook) llevan `channel_id → merchant_id`.
- **Riesgos.** Una política mal escrita filtra datos; el ítem 4 y la revisión de políticas son obligatorios. Rendimiento de RLS con subconsultas: usar el patrón `(select auth.uid())` y medir **[S]**. Mecanismo exacto con el que el API ejecuta consultas “como el usuario” (RPC con el JWT del usuario vs. conexión directa con `SET LOCAL ROLE`): **OPEN**, lo define `docs/04` (backend).

Ejemplo ilustrativo (no es migración):

```sql
-- illustrative only; definitive DDL lives in docs/04 and supabase/migrations
create function app.is_member(m uuid, allowed text[] default null)
returns boolean language sql stable security definer set search_path = '' as $$
  select exists (
    select 1 from public.merchant_members mm
    where mm.merchant_id = m
      and mm.user_id = (select auth.uid())
      and (allowed is null or mm.role = any (allowed))
  );
$$;

alter table public.orders enable row level security;
alter table public.orders force row level security;
create policy orders_read on public.orders
  for select to authenticated
  using (app.is_member(merchant_id, array['owner','staff']));
-- no insert/update/delete policies for authenticated: writes go through the API
```

### ARQ-05 — Autenticación y autorización por rol · PROPOSED

- **Contexto.** Roles: `owner`, `staff` (panel), `driver` (app) y **acceso anónimo por token de seguimiento** (cliente). Queda abierto si los repartidores son del comercio o de Llevi (Q-01).
- **Decisión.**
  - **owner / staff**: Supabase Auth (email + contraseña o enlace mágico; MFA básica disponible en el plan Free **[V]**). El `owner` administra miembros, canal de WhatsApp y repartidores; `staff` opera pedidos.
  - **driver**: usuario de Supabase Auth invitado por un `owner`; perfil `drivers` ligado a uno o más comercios. Sin acceso directo a tablas (ARQ-03).
  - **Cliente**: **sin cuenta.** Acceso por **token de seguimiento opaco** (ARQ-05b abajo). No se usan *anonymous sign-ins* de Supabase para clientes.
  - **Autorización**: el API valida el JWT de Supabase y resuelve `principal = {user_id, merchant_id, role}` desde la membresía en base (no del JWT). Cada endpoint declara los roles permitidos (doc 12). El API **nunca** acepta `merchant_id` del cliente.
  - **Claves**: el navegador y la app usan la clave **publicable** (`sb_publishable_…`); la **secreta** vive solo en API/worker. Supabase anuncia la deprecación de las claves `anon` y `service_role` para **principios de 2027** **[V]** ⇒ los nombres de variables del proyecto usan *publishable/secret* (ver doc 13).
- **Alternativas.** Login de cliente por teléfono/OTP (fricción alta, contradice “sin instalar nada”); *anonymous sign-ins* para clientes (RLS no puede validar el token del enlace sin código extra y se amplía la superficie).
- **Motivo.** Mínimo de piezas nuevas; el cliente no tiene estado de sesión que proteger.
- **Impacto.** Hay que construir invitaciones (owner invita staff/driver) y revocación inmediata (borrar membresía).
- **Riesgos.** Q-01 puede cambiar el modelo del repartidor (de “perfil por comercio” a “repartidor de plataforma que atiende varios comercios”): se deja `merchant_drivers` como tabla de relación explícita para soportar ambos.

**Matriz de permisos por rol** (resumen; el detalle por endpoint está en doc 12):

| Recurso / acción | owner | staff | driver | anónimo (token) |
| --- | :-: | :-: | :-: | :-: |
| Configurar comercio, canal WhatsApp, miembros, repartidores | ✔ | — | — | — |
| Ver bandeja de conversaciones y mensajes | ✔ | ✔ | — | — |
| Revisar, editar, confirmar/rechazar pedido | ✔ | ✔ | — | — |
| Transiciones de preparación (`preparing`, `ready`, `completed`) | ✔ | ✔ | — | — |
| Cancelar pedido | ✔ | ✔ (con motivo) | — | — |
| Asignar/reasignar repartidor | ✔ | ✔ | — | — |
| Ver entregas propias; aceptar/rechazar; avanzar estados de entrega | — | — | ✔ (solo las suyas) | — |
| Enviar ubicación | — | — | ✔ (solo entrega activa propia) | — |
| Ver ubicación en vivo de una entrega | ✔ | ✔ | — | ✔ (solo su entrega activa) |
| Crear / revocar enlace de seguimiento | ✔ | ✔ | — | — |
| Descargar audio/adjunto de un mensaje | ✔ | ✔ | — | — |

#### ARQ-05b — Token de seguimiento · PROPOSED

- **Decisión.** Token de **≥ 256 bits** de un generador criptográficamente seguro (32 bytes → base64url, 43 caracteres). En base se guarda **solo su hash SHA-256** (no el token), con `order_id`/`delivery_id`, `merchant_id`, `expires_at`, `revoked_at`, `last_seen_at`. Un enlace por pedido; se puede **rotar** (nuevo token, el anterior queda revocado) y **revocar** manualmente. Expira un tiempo después de finalizar el pedido (valor OPEN para PM/UX; propuesta de partida: 24 h).
- **Respuesta pública mínima**: número de pedido, estado público simplificado, nombre del comercio, ETA, nombre de pila del repartidor (OPEN para UX) y **posición del repartidor solo mientras la entrega está activa**. Nunca teléfono ni dirección completa de nadie, ni datos de otros pedidos.
- **Endurecimiento**: `Cache-Control: no-store`, `Referrer-Policy: no-referrer`, `X-Robots-Tag: noindex`; *rate limit* por IP y por token; el log **redacta** el token de la ruta; respuesta idéntica (404) para token inexistente, vencido o revocado (no revela cuál).
- **Riesgos.** Un enlace reenviado muestra el estado a quien lo tenga: es inherente al modelo “enlace privado”; por eso se limita la información y se permite revocar.

### ARQ-06 — Tiempo real · PROPOSED (seguimiento del cliente: OPEN)

- **Contexto.** El panel necesita ver mensajes/pedidos nuevos y cambios de entrega al instante; el repartidor necesita avisos de asignación; el cliente necesita ver avance y posición.
- **Decisión.**
  - **Panel y app del repartidor:** Supabase Realtime con **Broadcast sobre canales privados** (`private: true`). La autorización se hace con políticas RLS sobre `realtime.messages` **[V]** y los eventos los emiten **triggers de la base** (`realtime.broadcast_changes` / `realtime.send`) para que solo salgan cuando el *commit* ocurrió **[V: ejemplo en la doc de Broadcast]**. Tópicos: `merchant:{merchant_id}` y `driver:{user_id}`. Los payloads llevan ids y campos cambiados mínimos; el cliente vuelve a leer el detalle (evita filtrar datos por el canal y respeta el límite de tamaño).
  - **Seguimiento del cliente:** **polling cada 10–15 s con ETag** contra el API (simple, revocable, sin canal público). SSE o Realtime se evalúan después.
- **Alternativas.** *Postgres Changes* directo (la doc lo incluye en todos los planes **[V]**; se prefiere Broadcast con autorización por escalabilidad y control del payload **[S: argumento de escalabilidad no re-verificado hoy]**). Canal público de Broadcast con un tópico secreto para el seguimiento (el secreto actúa como *bearer* y no se puede revocar una suscripción ya abierta).
- **Motivo.** Menos superficie de datos expuesta y mismo modelo de autorización que el resto.
- **Impacto.** Límites de Realtime **[V]** (`…/realtime/limits`, 2026-10-29): Free 200 conexiones concurrentes y 100 mensajes/s; Pro 500 y 500 msg/s; payload de Broadcast 256 KB (Free) / 3 MB (Pro). Cuota mensual: 2 M mensajes (Free), 5 M (Pro). Sobrado para el piloto (ver §10.2).
- **Riesgos.** El polling tiene latencia de hasta 15 s en el seguimiento; se acepta para el MVP. Si el cliente exigiera movimiento “fluido”, se abre una decisión nueva.

### ARQ-07 — Cola, agrupación (*debounce*) y fuente de verdad · PROPOSED (D-06) · alternativa de backend de cola: OPEN

- **Contexto.** D-06: PostgreSQL guarda los mensajes originales y datos persistentes; Redis agrupa mensajes entrantes antes de procesarlos. Los clientes mandan ráfagas (“hola”, audio, “sin cebolla”, ubicación) que deben convertirse en **un** borrador.
- **Decisión.**
  - **Bandeja de entrada transaccional** en PostgreSQL: `inbound_events` (payload crudo + estado) y `messages` (normalizados). El webhook **escribe en PostgreSQL y responde**; el *encolado* viene después y es **recuperable** por un *reconciliador* periódico (job BullMQ programado) que reencola lo que quedó en estado `received`. Perder Redis retrasa el procesamiento, no pierde mensajes.
  - **Debounce con la deduplicación de BullMQ en modo debounce** **[V]** (`ttl` + `extend: true` + `replace: true` + `delay`): un job `conversation.batch.close` por conversación, con `deduplication.id = conversation:{id}`. **Importante:** `replace` sobrescribe los datos del job, por lo que el job lleva **solo `conversation_id`**; al ejecutarse, el worker lee de PostgreSQL **todos** los mensajes pendientes de esa conversación. Así ningún mensaje se pierde aunque se reemplace el job.
  - **Tope de espera** (`max_wait`): como el debounce se extiende con cada mensaje, se calcula el `delay` con `min(ventana, max_wait − tiempo_transcurrido)` usando `batch_opened_at` guardado en la conversación, para que una ráfaga larga no posponga el borrador indefinidamente. Valores de ventana y tope: **OPEN** (PM/UX; punto de partida a medir con mensajes reales: ventana 8–12 s, tope 45–60 s).
  - **Audios**: el cierre del lote espera a que los audios pendientes estén transcritos o venza un tiempo de gracia; si la transcripción falla, el lote sigue sin ese audio y el mensaje queda marcado “audio sin transcribir” (el trabajo manual no se bloquea; coherente con `docs/02`).
  - **Idempotencia del lote**: `message_batches` con clave única; `orders.source_batch_id` único ⇒ un job duplicado no puede crear dos borradores.
  - **Ajustes de producción de BullMQ** **[V]** (`docs.bullmq.io/guide/going-to-production`): Redis con **persistencia AOF** y `maxmemory-policy = noeviction` (“la única configuración que garantiza el comportamiento correcto”); `maxRetriesPerRequest: null` en workers; cierre ordenado ante `SIGINT/SIGTERM`; limpieza automática de jobs terminados; **no guardar datos sensibles en el payload del job** (se guardan en claro en Redis).
- **Alternativas.**
  - **BullMQ con backend PostgreSQL** (existe como opción en la documentación actual de BullMQ **[V]**): misma API `Queue/Worker`, elimina Redis y permite encolar **en la misma transacción** que el `INSERT` del mensaje. La documentación indica que Redis sigue siendo el backend por defecto y “más probado”, y que el rendimiento de procesamiento en PostgreSQL ronda **1,5–2× menos** jobs/s en su prueba de laboratorio **[V]**. Para el volumen del piloto (§10.2) el rendimiento sobra; el interrogante es la **madurez**. Se propone un *spike* barato (cambiar la fábrica del backend) antes de fijar infraestructura ⇒ **OPEN-ARQ-A**.
  - **pg-boss / Graphile Worker** (colas nativas de PostgreSQL): no investigadas en esta fase **[S]**.
  - **Sin cola** (procesar en el handler): prohibido por CLAUDE.md.
- **Motivo.** Mantiene D-06, aprovecha el modo debounce nativo y hace que PostgreSQL sea la fuente de verdad del estado de procesamiento.
- **Impacto.** Hay que operar Redis (persistencia, memoria, alertas). Versión de BullMQ: el *changelog* muestra 5.81.0 (2026-07-23) y existe guía de migración v5→v6 **[V]** ⇒ se fija la mayor vigente al crear el proyecto.
- **Riesgos.** Redis gestionado con cobro por comando puede resultar caro con BullMQ (consulta continua) **[S]**: preferir plan de precio fijo. Licencia de Redis: 7.2 y anteriores BSD-3; 7.4–7.8 RSALv2/SSPLv1; 8+ tri-licencia incluyendo AGPLv3; Valkey es BSD-3 **[V]** ⇒ fijar imagen/versión y revisar con asesoría legal si se redistribuye. El entorno actual trae `redis-server` 7.0.15 (BSD).

### ARQ-08 — Abstracción de proveedores de mensajería · PROPOSED

- **Contexto.** D-02 (Evolution API, candidata prioritaria del prototipo) y D-03 (Meta Cloud API/Coexistence) siguen en validación; los riesgos de cuenta y de condiciones de uso los documenta `docs/05`.
- **Decisión.** El dominio solo conoce la interfaz `MessagingProvider` (ver §8) y un **evento interno normalizado** `InboundMessageEvent` (doc 12). Hay tres implementaciones previstas: `evolution` (prototipo), `meta_cloud` (futuro) y `fake` (simulación local/CI, siempre rotulada como simulada en logs y UI de desarrollo). Cada canal (`whatsapp_channels`) guarda su `provider`, su configuración (credenciales **cifradas** a nivel aplicación) y su estado de conexión.
- **Alternativas.** Acoplar el dominio a Evolution (más rápido, pero bloquea a Meta y complica el piloto si el proveedor falla); usar un agregador de terceros (otro intermediario con coste y datos de clientes en tránsito: no evaluado).
- **Motivo.** Permite cambiar de proveedor por canal sin tocar pedidos, y probar todo el flujo sin WhatsApp real.
- **Impacto.** El identificador de contacto es **opaco** (`external_contact_id`); el teléfono E.164 es opcional, porque no está comprobado que todos los proveedores entreguen siempre un número **[S]**.
- **Riesgos.** La interfaz puede quedar “mínimo común denominador”; se mitiga con *capabilities* declaradas por proveedor (p. ej. ventana de 24 h, plantillas, recibos de entrega).

### ARQ-09 — Webhook entrante genérico · PROPOSED · autenticidad de Evolution: VALIDATION_PENDING

- **Contexto.** Regla: *“el webhook solo valida, encola y responde rápido”*; *“validá la autenticidad de los webhooks antes de procesarlos”*.
- **Decisión.** `POST /v1/webhooks/messaging/{provider}[/{channel_ref}]`. Secuencia fija: (1) leer el cuerpo **crudo** con tope de tamaño; (2) resolver el canal (por `channel_ref` o por el adaptador); (3) **verificar autenticidad** con el adaptador; (4) `INSERT … ON CONFLICT DO NOTHING` en `inbound_events` con clave única `(channel_id, external_event_id)`; (5) encolar (si falla, igual responder 2xx: el reconciliador lo recupera); (6) responder `200` rápido. Cero lógica de negocio y cero llamadas a terceros en el handler. La descarga de medios, la transcripción y la normalización completa ocurren en el worker.
- **Verificación por proveedor.**
  - **Meta Cloud API:** firma HMAC-SHA256 del cuerpo crudo con el *app secret* en el encabezado `X-Hub-Signature-256` **[V]** (`developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint`). Se compara con tiempo constante.
  - **Evolution API:** **no se verificó** si ofrece firma HMAC ni qué encabezados personalizados permite **[S]** (el especialista de integraciones lo cubre en `docs/05`). Mecanismo mínimo propuesto hasta confirmarlo: secreto aleatorio por canal en la ruta + encabezado secreto si es configurable + red privada o lista de IPs permitidas entre Evolution y el API. **No salir a producción con solo un secreto en la URL sobre Internet público sin aceptación explícita del riesgo.**
  - **fake:** firma propia de prueba.
- **Alternativas.** Receptor en Edge Function que solo persista el evento (independiza la disponibilidad del webhook del hosting del API); se posterga.
- **Impacto/Riesgos.** Si PostgreSQL no responde, se devuelve 5xx para que el proveedor **reintente** (Meta reintenta ante respuestas no exitosas **[S]**; **Evolution podría no reintentar** **[S]**: ese caso es una pérdida posible, mitigada con alertas y, a mediano plazo, un receptor de respaldo). Los mensajes de un mismo proveedor pueden llegar duplicados, desordenados o con retraso: la clave única y los timestamps del proveedor lo absorben.

### ARQ-10 — Audios y adjuntos en Supabase Storage · PROPOSED

- **Decisión.** Bucket **privado** `message-media`. Ruta `{merchant_id}/{conversation_id}/{message_id}.{ext}`. El worker descarga el medio del proveedor y lo sube con la clave secreta; el panel obtiene **URLs firmadas de corta vida** (p. ej. 5 minutos) emitidas por el API **[V: buckets privados sirven archivos con JWT sujeto a RLS o con URL firmada hasta su vencimiento]**; políticas en `storage.objects` por prefijo de carpeta = `merchant_id` de una membresía **[V: ejemplo con `storage.foldername(name)`]**. Lista de tipos MIME permitidos, tope de tamaño (el límite de subida del plan Free es 50 MB **[V]**; los audios de WhatsApp son pequeños), nombre de objeto generado por el servidor, **nunca** buckets públicos. Retención con job programado (ver ARQ-17).
- **Alternativas.** Guardar audios como `bytea` en PostgreSQL (infla la base y los backups); S3 propio (otro proveedor sin necesidad).
- **Motivo.** Está en el stack, tiene control de acceso integrado y las URLs firmadas evitan exponer rutas.
- **Impacto.** Cuotas **[V]**: Free 1 GB; Pro 100 GB incluidos, luego US$0,0213/GB; egreso 5 GB (Free) / 250 GB (Pro). Un piloto de audios cortos queda muy por debajo (§10.2).
- **Riesgos.** Si el proveedor entrega el medio solo en base64 dentro del webhook (hay reportes de fallas de medios base64 en Evolution **[S]**, issue público), hay que prever un paso de “obtener medio” con reintentos y un estado `media_unavailable` que no bloquee el flujo. Los backups de base **podrían no incluir los objetos de Storage** **[S: verificar en la doc de backups]** ⇒ plan propio en doc 13.

### ARQ-11 — Máquinas de estados · PROPOSED (D-07b)

- **Contexto.** Pedido y entrega tienen estados **separados** (D-07, confirmada). Las listas concretas son propuesta (D-07b); `docs/04` las fija con transiciones y roles.
- **Decisión.** Cada máquina se define **una sola vez** en `packages/domain` (función pura `canTransition(from, to, actor)`) y se aplica en una **única operación transaccional** del servidor que (a) valida la transición y los permisos, (b) cambia el estado con control de concurrencia optimista (`version`), (c) inserta un evento en `order_status_events` / `delivery_status_events` y (d) dispara el aviso Realtime. La base protege la integridad (restricción `CHECK` de valores permitidos y bloqueo de escritura directa a las tablas de estado desde clientes).

```mermaid
stateDiagram-v2
  direction LR
  [*] --> draft
  draft --> awaiting_review: borrador listo
  awaiting_review --> confirmed: humano confirma
  awaiting_review --> rejected: humano rechaza
  draft --> rejected
  confirmed --> preparing
  preparing --> ready
  ready --> completed
  confirmed --> cancelled
  preparing --> cancelled
  ready --> cancelled
  rejected --> [*]
  completed --> [*]
  cancelled --> [*]
```

```mermaid
stateDiagram-v2
  direction LR
  [*] --> unassigned: pedido confirmado con envio
  unassigned --> offered: se ofrece a un repartidor
  offered --> accepted
  offered --> unassigned: rechaza o vence
  accepted --> at_pickup
  at_pickup --> picked_up
  picked_up --> in_transit
  in_transit --> delivered
  accepted --> unassigned: se reasigna
  at_pickup --> failed
  picked_up --> failed
  in_transit --> failed
  failed --> returned
  delivered --> [*]
  returned --> [*]
```

- **Invariantes entre máquinas (propuestas):** la entrega solo se crea al pasar el pedido a `confirmed` cuando el pedido requiere envío (`docs/02`); `picked_up` exige pedido en `ready`; el pedido no pasa a `completed` si tiene una entrega no terminal; cancelar un pedido con entrega activa cancela/retorna la entrega en la misma transacción. Si Q-01 resuelve que los repartidores son del comercio y no aceptan/rechazan, `offered`/`accepted` colapsan en un único estado “asignada” (decisión pendiente; ver preguntas abiertas).
- **Alternativas.** Estados como texto libre sin validar; librería de máquinas de estados (XState): se evalúa solo si la lógica crece.
- **Riesgos.** Estas listas **no son definitivas**; si `docs/04` o PM/UX las cambian, se ajustan aquí y en doc 12.

### ARQ-12 — Ubicación del repartidor · PROPOSED (D-08 VALIDATION_PENDING)

- **Decisión.** La app captura ubicación **solo mientras hay una entrega activa propia** (`accepted` … `in_transit`), con `expo-location` + `TaskManager`; el servidor rechaza puntos de entregas no activas con `409 delivery_not_active` y responde `stop_tracking: true`, de modo que **el cliente y el servidor se detienen por separado** al terminar. Se guarda la **última posición** (una fila por entrega) y un **historial corto** con retención acotada (ARQ-17); nada de historial público. Realtime hacia el comercio con *throttle* en el servidor (p. ej. 1 evento cada 5 s por entrega); el cliente final recibe la última posición vía polling del seguimiento, y **solo** mientras la entrega está activa.
- **Hechos verificados sobre Expo [V]** (`docs.expo.dev/versions/latest/sdk/location`): la ubicación en segundo plano **no** funciona en Expo Go (hace falta *development build*); requiere definir la tarea en el ámbito superior con `TaskManager.defineTask`; en iOS hace falta el modo de fondo `location` y el permiso “Always”; en Android, `ACCESS_BACKGROUND_LOCATION` y el servicio en primer plano (`FOREGROUND_SERVICE_LOCATION` desde Android 14) **exigen enviar la app a revisión de Google Play** para pedir esos permisos. Esto es una **dependencia del calendario del piloto**.
- **No verificable aquí:** comportamiento real en segundo plano en dispositivos concretos (D-08) y ahorro de batería. Se prueba en el primer *spike* con dispositivos reales.
- **Riesgos.** Fabricantes Android que matan procesos en segundo plano **[S]**; permisos denegados por el repartidor; un seguimiento sin datos debe degradarse con elegancia (“sin ubicación reciente”).

### ARQ-13 — IA detrás de una interfaz · PROPOSED · proveedor: OPEN (Q-03)

- **Decisión.** Interfaz `AiProvider` con dos capacidades: `transcribe(audio) → texto` y `extractOrder(contexto) → borrador estructurado`. El borrador se valida con un esquema (Zod/JSON Schema): ítems, cantidades, observaciones, dirección/ubicación, método de entrega, método de pago informativo, y por cada campo un **nivel de confianza** y una lista `missing_fields`/`needs_review_reasons`. **Nunca** confirma ni cambia estados de pedido más allá de `draft → awaiting_review`; ninguna herramienta de IA tiene efectos secundarios. El texto del cliente se trata como **entrada no confiable** (inyección de instrucciones): salida solo estructurada, emparejamiento con el catálogo hecho en código, no por el modelo. Fallo de IA ⇒ la conversación queda marcada `needs_manual` y el comercio crea el pedido a mano (el flujo manual **siempre** existe).
- **Alternativas.** Un único proveedor “todo en uno” sin interfaz (más rápido, más difícil de cambiar o de simular en CI).
- **Impacto.** Cada llamada registra proveedor, modelo, versión de *prompt*, latencia y tokens (sin PII en logs) para controlar coste y calidad. Detalle de proveedores, costes y calidad: `docs/05`. Los datos personales de clientes viajan a un tercero: ver ARQ-17.

### ARQ-14 — Observabilidad y logs · PROPOSED

- **Decisión.** Logs estructurados JSON (p. ej. `pino`) con **ids de correlación**: `request_id`, `merchant_id`, `channel_id`, `conversation_id`, `message_id`, `order_id`, `delivery_id`, `job_id`, `provider`. **Sin PII en logs**: teléfonos enmascarados (`+598 99 ••• 456`), sin cuerpos de mensajes ni direcciones, tokens de seguimiento redactados. El `request_id` se propaga API → job → worker → respuesta del error (`request_id` en el problema JSON, doc 12).
  - **Métricas mínimas** (Prometheus u OpenTelemetry; BullMQ ofrece métricas, Prometheus y OpenTelemetry **[V]**): `webhook_received_total{provider,result}`, `webhook_duration_seconds`, `inbound_to_draft_seconds`, `queue_depth{queue}`, `queue_oldest_job_age_seconds`, `jobs_failed_total{queue}`, `ai_requests_total{result}`, `transcription_failures_total`, `channel_status{status}`, `driver_location_lag_seconds`, `outbox_unprocessed_count` (filas `received` sin procesar).
  - **Alertas mínimas**: canal de WhatsApp desconectado o silencioso (sin eventos por N minutos en horario comercial), cola con retraso, fallas de IA sostenidas, `outbox_unprocessed_count` > 0 durante > 5 min, ausencia de latidos de un repartidor con entrega activa, Redis sin AOF / memoria alta, espacio de Storage/DB cercano al límite.
  - **Retención de logs de plataforma [V]:** Supabase conserva 1 día (Free) o 7 días (Pro); reenviar logs a un *drain* cuesta US$60/mes por drenaje en Pro ⇒ los logs de **nuestro** servicio se envían a una herramienta de logs/errores aparte (elección y coste: **OPEN-ARQ-B**; no se evaluaron precios de Sentry/Logtail/etc.).
  - **Auditoría de negocio**: tablas de eventos de estado y de acciones sensibles (quién confirmó/rechazó, quién revocó un enlace) con `actor_id`, para trazabilidad (también es un insumo de soporte).
- **Objetivos de servicio de partida (a confirmar con PM, **[S]**):** webhook p95 < 500 ms; mensaje recibido → borrador visible p95 < 60 s sin contar la ventana de debounce.

### ARQ-15 — Entornos y simulación · PROPOSED

Ver §11 y doc 13. Principio: **todo lo simulado se rotula como simulado** (`provider=fake`, banner de entorno, datos de prueba marcados) y nunca se presenta como real en informes.

### ARQ-16 — Hosting · OPEN (Q-04) · recomendación PROPOSED en doc 13

- **Contexto.** Hace falta un host para `api` y `worker` (siempre encendidos), Redis y la web. Costes verificados en doc 13.
- **Recomendación de partida (PROPOSED):** Supabase **Pro** para staging→producción (los backups y la ausencia de pausa por inactividad solo existen en planes pagos **[V]**; Free pausa tras 1 semana sin actividad y no tiene backups automáticos); Next.js en un host comercial (Vercel **Hobby es solo uso personal no comercial** **[V]** ⇒ Pro para producción, o un contenedor Node); `api`/`worker`/Redis en una plataforma de contenedores con precio predecible (candidatas: Render, Railway, Fly.io, o un VPS). La elección final depende de Q-02 (tamaño del piloto), Q-04 y de la **ubicación de los datos personales** (ARQ-17).
- **Riesgo clave.** Latencia y residencia de datos desde Uruguay hacia regiones de los proveedores: **no verificado** qué regiones cercanas ofrece cada uno **[S]**.

### ARQ-17 — Datos personales, retención y residencia · OPEN (requiere asesoría legal y PM)

- **Contexto.** Se manejan teléfonos, direcciones, ubicaciones en vivo, audios de voz y contenido de conversaciones. La Ley 18.331 (Uruguay) **prohíbe transferir datos personales a países u organismos sin nivel de protección adecuado**, con excepciones (consentimiento inequívoco, necesidad contractual, etc.) y la posibilidad de autorización de la URCDP con garantías/cláusulas contractuales (art. 23, `impo.com.uy/bases/leyes/18331-2008/23`) **[V]**. Hosting en el exterior y proveedores de IA externos pueden ser transferencias internacionales: **no es una conclusión jurídica; requiere revisión legal** (ver preguntas).
- **Propuesta técnica de partida (valores a validar con PM/legal):** payload crudo de webhook: 30 días; audios: hasta N días tras finalizar el pedido (OPEN); **puntos de ubicación crudos: 72 h** y posición final del pedido solo como dato agregado si hace falta; mensajes y pedidos: según política del comercio; borrado/anonimización a pedido. Jobs programados de retención en BullMQ (job schedulers **[V]**), idempotentes y auditados.
- **Minimización:** el seguimiento no muestra teléfonos ni dirección completa; el repartidor ve solo lo necesario de su entrega activa (la exposición del teléfono del cliente al repartidor es una pregunta para PM/UX).

### ARQ-18 — Mapas · OPEN (D-09)

Se aísla tras una interfaz `MapsProvider` (geocodificación, ETA/ruta, mapa en el seguimiento). Proveedor no decidido. Dato verificado como referencia de cómo cobra uno de los candidatos **[V]** (`developers.google.com/maps/billing-and-pricing/pricing`): Google Maps Platform cobra por SKU con un tope gratuito mensual por SKU (p. ej. *Compute Route Matrix Essentials* 10.000 llamadas gratis y luego US$5 por 1.000; *Compute Routes Pro* 5.000 gratis y luego US$10 por 1.000); precios de geocodificación y alternativas (Mapbox, OSM/Nominatim/OSRM): **no evaluados**. En el MVP se puede arrancar con ETA aproximada sin proveedor de rutas.

### ARQ-19 — Convención de claves de Supabase en el proyecto · PROPOSED

Usar nombres `SUPABASE_PUBLISHABLE_KEY` y `SUPABASE_SECRET_KEY` (formatos `sb_publishable_…` / `sb_secret_…`, enviadas en el encabezado `apikey`, no como JWT) **[V]**. El `.env.example` actual usa `SUPABASE_ANON_KEY` / `SUPABASE_SERVICE_ROLE_KEY` (nombres legados): se actualizará cuando se apruebe G-1 (este documento no puede modificarlo).

## 4. Estrategia multi-tenant (resumen operativo)

### 4.1 Reglas

1. Toda tabla operativa tiene `merchant_id uuid not null` con FK, o una **relación de acceso explícita** documentada (p. ej. `delivery_locations → delivery → merchant`).
2. RLS **habilitada y forzada** en todas las tablas con datos de comercios; sin políticas de escritura para `authenticated` en tablas de estado.
3. Las funciones `SECURITY DEFINER` fijan `search_path = ''`, validan `merchant_id` y no devuelven datos de otros comercios.
4. Índices con `merchant_id` como primer componente en consultas calientes.
5. Storage y Realtime usan **el mismo criterio** de pertenencia (prefijo de ruta y tópico con `merchant_id`).
6. El cliente de pruebas “comercio B” existe desde la primera migración.

### 4.2 Qué tablas llevan qué (referencia para `docs/04`)

| Grupo | Ejemplos | Clave de aislamiento |
| --- | --- | --- |
| Identidad/organización | `merchants`, `merchant_members`, `drivers`, `merchant_drivers` | `merchant_id` / membresía |
| Mensajería | `whatsapp_channels`, `inbound_events`, `contacts`, `conversations`, `messages`, `message_media` | `merchant_id` (los eventos vía `channel_id`) |
| Pedidos | `orders`, `order_items`, `order_status_events`, `message_batches` | `merchant_id` |
| Entregas | `deliveries`, `delivery_status_events`, `delivery_live_positions`, `delivery_location_points` | `merchant_id` |
| Seguimiento | `tracking_links` | `merchant_id` + hash del token |
| Sistema | `idempotency_keys`, `processing_errors` | `merchant_id` (o ámbito `system`) |

### 4.3 Qué NO es multi-tenant por diseño

Lista de comercios para el equipo de Llevi (rol de soporte/administración de plataforma): no está en el alcance del MVP; si se necesita, se implementa como herramienta interna con acceso auditado y **no** como bypass de RLS en la web del comercio.

### 4.4 Pruebas de aislamiento (obligatorias)

- Suite SQL/integración con dos comercios, un `owner`, un `staff` y un `driver` por comercio: cada consulta cruzada debe devolver 0 filas o fallar.
- Verificación automatizada de que toda tabla de `public` tiene `relrowsecurity` y `relforcerowsecurity` (consulta sobre `pg_class`).
- Pruebas de Storage (objeto del comercio A no accesible con el JWT de B) y de Realtime (suscripción de B al tópico de A rechazada).
- Estas pruebas se pueden ejecutar **localmente con PostgreSQL 16 + un shim** de roles/funciones de Auth (ver doc 13 §3 y §9); Storage/Realtime/Auth reales requieren el stack de Supabase.

## 5. Eventos y procesos asíncronos

### 5.1 Pipeline de entrada (de WhatsApp a borrador revisable)

```mermaid
sequenceDiagram
  autonumber
  participant C as Cliente (WhatsApp)
  participant P as Proveedor
  participant H as API http (webhook)
  participant PG as PostgreSQL
  participant R as Redis / BullMQ
  participant W as Worker
  participant S as Storage
  participant AI as Proveedor IA
  participant RT as Realtime
  participant UI as Panel del comercio

  C->>P: mensaje (texto / audio / ubicacion)
  P->>H: POST webhook
  H->>H: leer cuerpo crudo, verificar autenticidad
  H->>PG: INSERT inbound_events ON CONFLICT DO NOTHING
  alt evento nuevo
    H->>R: encolar message.inbound.process (jobId = event id)
  end
  H-->>P: 200 (rapido)
  R->>W: message.inbound.process
  W->>PG: normalizar, upsert contacto y conversacion, INSERT messages (unico por canal + id externo)
  PG-->>RT: trigger: conversation.message_received
  RT-->>UI: aviso (ids)
  opt es audio o imagen
    W->>P: obtener medio
    W->>S: guardar en bucket privado
    W->>AI: transcribir
    W->>PG: guardar transcripcion
  end
  W->>R: conversation.batch.close (debounce: dedup por conversacion, solo conversation_id)
  Note over R,W: ventana de espera con tope maximo, cada mensaje nuevo reprograma
  R->>W: conversation.batch.close
  W->>PG: leer todos los mensajes pendientes, crear message_batch (idempotente)
  W->>AI: extraer borrador estructurado
  W->>PG: crear orden en awaiting_review (source_batch_id unico) + campos faltantes
  PG-->>RT: trigger: order.created
  RT-->>UI: borrador listo para revision humana
  Note over UI: un humano revisa y confirma. La IA no confirma nunca
```

### 5.2 Colas y trabajos (propuesta)

| Cola / job | Productor | Reintentos (propuesta) | Notas |
| --- | --- | --- | --- |
| `inbound` · `message.inbound.process` | webhook, reconciliador | 5, backoff exponencial | `jobId = inbound_event.id` |
| `media` · `message.media.fetch` | worker | 5 | descarga del proveedor → Storage |
| `ai` · `message.audio.transcribe` | worker | 3 | timeout propio; falla ⇒ “audio sin transcribir” |
| `batch` · `conversation.batch.close` | worker | 3 | debounce; solo `conversation_id` |
| `ai` · `order.draft.extract` | worker | 3 | salida validada con esquema |
| `outbound` · `message.outbound.send` | API/worker | 5 | solo si Q-06 lo incluye; límite de ritmo por canal |
| `system` · `reconcile.inbox` | scheduler (cada 1 min) | — | reencola `inbound_events` en `received` con antigüedad > 30 s |
| `system` · `channel.health.check` | scheduler | — | consulta estado de conexión del proveedor |
| `system` · `retention.sweep` | scheduler (diario) | — | borrado por política de retención |
| `system` · `tracking.link.expire` | scheduler | — | expiración de enlaces |

Todos los jobs son **idempotentes** (se pueden ejecutar dos veces sin duplicar efectos) y llevan solo **ids** en su payload (sin PII ni contenido de mensajes).

### 5.3 Eventos hacia los clientes

Se definen en doc 12 §9 (Realtime) y §10 (eventos internos). Regla: **evento = aviso + ids**; el cliente consulta el detalle autorizado.

## 6. Manejo de errores y resiliencia

| Falla | Qué pasa | Mitigación |
| --- | --- | --- |
| Redis caído | El webhook igual persiste en PostgreSQL y responde 200; no se encola | Reconciliador reencola al volver Redis; alerta por `outbox_unprocessed_count` |
| Redis reinicia sin AOF | Se pierden jobs pendientes | AOF activado (requisito de BullMQ **[V]**); reconciliador cubre `received`/`processing` vencidos |
| PostgreSQL/Supabase no disponible | Webhook devuelve 5xx; panel degradado | Reintento del proveedor (Meta) **[S]**; alerta inmediata; riesgo aceptado para Evolution **[S]** |
| Mensaje duplicado | Choca con la clave única | `ON CONFLICT DO NOTHING`; respuesta 200 `duplicate` |
| Mensajes desordenados | Se ordena por `sent_at` del proveedor, con `received_at` de respaldo | El lote lee todo lo pendiente de la conversación |
| Falla de transcripción/IA | El lote continúa o el pedido queda para carga manual | `needs_manual` visible en la bandeja; reintentos limitados; el comercio nunca queda bloqueado |
| Respuesta inválida de la IA | Se descarta el borrador | Validación de esquema; se registra en `processing_errors` |
| WhatsApp se desconecta | `channels.status = disconnected` | Evento `channel.status_changed` + banner en el panel (principio de `docs/02`) |
| Worker se cae a mitad de un job | El job queda *stalled* y se reprocesa (~30 s por defecto **[V]**) | Jobs idempotentes; cierre ordenado en despliegues |
| Mensaje “veneno” (siempre falla) | Agota reintentos | Pasa a `failed`; visible en el panel como “no se pudo procesar”; el texto original sigue legible |
| GPS sin señal/permiso revocado | Sin puntos nuevos | El seguimiento muestra “sin ubicación reciente”; alerta al comercio |
| Doble toque / reintento del cliente HTTP | Podría duplicar una mutación | `Idempotency-Key` + `version` (doc 12) |
| Conflicto de edición entre dos operadores | Gana el primero | `409 version_conflict`; la UI refresca |

**Clasificación de errores** (se mapea a los códigos de doc 12 §3): `validation` (no se reintenta) · `authz` (no se reintenta) · `conflict` (se resuelve con recarga) · `transient` (se reintenta con *backoff*) · `provider` (se reintenta y se reporta estado del canal) · `internal` (se alerta).

## 7. Seguridad (consolidado)

| Requisito | Cómo se cubre | Dónde |
| --- | --- | --- |
| Aislamiento entre comercios | RLS forzada + `merchant_id` derivado del principal + pruebas de dos comercios | ARQ-04, §4 |
| Validación de entradas | Esquemas Zod compartidos en toda frontera (HTTP, webhook, jobs) | doc 12 |
| Webhooks auténticos | Verificación por proveedor antes de procesar | ARQ-09 |
| Idempotencia | Claves únicas de entrada + `Idempotency-Key` + lote único | ARQ-07/09, doc 12 §3 |
| Secretos | Solo variables de entorno/almacén de la plataforma; clave secreta de Supabase solo en servicios; credenciales de proveedor cifradas a nivel aplicación | doc 13 §4–5 |
| Enlaces de seguimiento difíciles de adivinar y revocables | 256 bits, hash en base, rotación/revocación, expiración | ARQ-05b |
| Audios/adjuntos privados | Bucket privado + URLs firmadas cortas + políticas por comercio | ARQ-10 |
| Ubicación no expuesta fuera de la entrega activa | Servidor rechaza puntos y oculta posición fuera de estados activos; retención corta | ARQ-12 |
| Retención limitada | Jobs de retención y parámetros por tipo de dato | ARQ-17 |
| Límite de abuso | *Rate limit* por IP/token/usuario en tracking, webhook y API | doc 12 §3 |
| Datos sensibles en colas | Los jobs llevan ids, no contenido | §5.2 |
| Registro de auditoría | Eventos de estado y de acciones sensibles con actor | ARQ-14 |

Pendiente para `docs/09`/`14` (QA/Seguridad, Fase 2): modelo de amenazas formal, pruebas de penetración básicas del enlace de seguimiento, política de contraseñas/MFA.

## 8. Abstracción de proveedores de mensajería (interfaz propuesta)

```ts
// packages/messaging/src/provider.ts — proposal, not implemented

export type ProviderId = 'evolution' | 'meta_cloud' | 'fake';

export interface ProviderCapabilities {
  inboundAudio: boolean;
  inboundLocation: boolean;
  inboundMedia: ('image' | 'document' | 'video' | 'sticker')[];
  outboundText: boolean;
  outboundTemplates: boolean;          // Meta Cloud API requires templates outside the service window
  serviceWindowHours: number | null;   // e.g. 24 for Meta; null = no window concept
  deliveryReceipts: boolean;
  webhookSignature: 'hmac-sha256' | 'shared-secret' | 'network-only';
  qrPairing: boolean;                  // Evolution API style session pairing
}

export interface RawWebhookRequest {
  headers: Record<string, string | undefined>;
  rawBody: Buffer;                     // exact bytes, needed for HMAC
  path: { provider: string; channelRef?: string };
  receivedAt: Date;
}

export type VerifyResult =
  | { ok: true; channelId: string; externalEventId: string }
  | { ok: false; reason: 'bad_signature' | 'unknown_channel' | 'malformed' };

export interface MessagingProvider {
  readonly id: ProviderId;
  readonly capabilities: ProviderCapabilities;

  // webhook handler path: cheap, synchronous-ish, no network calls to third parties
  verifyWebhook(req: RawWebhookRequest, resolve: ChannelResolver): Promise<VerifyResult>;

  // worker path
  normalizeInbound(rawEvent: unknown, channel: ChannelConfig): (InboundMessageEvent | ChannelEvent)[];
  fetchMedia(ref: MediaRef, channel: ChannelConfig): Promise<{ bytes: Uint8Array; mimeType: string }>;
  sendMessage(channel: ChannelConfig, cmd: OutboundMessageCommand): Promise<SendResult>;

  // channel lifecycle
  getConnectionState(channel: ChannelConfig): Promise<ConnectionState>; // connected | connecting | disconnected | banned | unknown
  startPairing?(channel: ChannelConfig): Promise<{ qr?: string; code?: string }>;
  disconnect?(channel: ChannelConfig): Promise<void>;
}
```

- El **evento normalizado** (`InboundMessageEvent`, `ChannelEvent`) está especificado en doc 12 §10.
- Las credenciales por canal (`ChannelConfig.credentials`) se guardan cifradas (AES-256-GCM con clave de entorno) y se descifran solo en el worker/API.
- La implementación `fake` expone un endpoint de **simulación** (solo en entornos no productivos) que genera mensajes de texto, audio de ejemplo y ubicaciones con el mismo camino de verificación y encolado que el resto.
- **Saliente**: `sendMessage` solo se habilita si PM confirma Q-06 (¿el MVP responde desde la bandeja?). Aun así queda diseñado: cola `outbound` con límite de ritmo por canal para no parecer *spam* y reducir riesgo de bloqueo de cuenta **[S]**.

## 9. Observabilidad y logs

Ver ARQ-14. Resumen de implementación mínima del piloto: logs JSON a stdout (los recoge la plataforma), un destino externo de errores/logs (OPEN-ARQ-B), endpoints `/healthz` (proceso vivo) y `/readyz` (Postgres y Redis accesibles), un panel mínimo con profundidad de colas y estado de canales, y alertas a un canal de chat/correo del equipo.

## 10. Costes y riesgos operativos (resumen; detalle y fuentes en doc 13)

### 10.1 Orden de magnitud para un piloto chico (US$/mes, sin IA ni WhatsApp)

| Concepto | Opción de partida | US$/mes | Fuente |
| --- | --- | --- | --- |
| Supabase Pro (incluye US$10 de crédito de cómputo = instancia Micro) | Producción | 25 | [V] supabase.com/pricing |
| Web Next.js | Vercel Pro, 1 asiento de desarrollador | 20 | [V] vercel.com/pricing |
| `api` + `worker` + Redis | p. ej. Render: 2 servicios de 512 MB (US$7 c/u) + Key Value 256 MB (US$10) | 24 | [V] render.com/pricing |
| Servidor de Evolution API (si se autoaloja) | VPS/contenedor chico | ~5–10 | [S] a definir con `docs/05` |
| App móvil | EAS Free (15 builds Android + 15 iOS por mes; 1.000 MAU de updates) | 0 | [V] expo.dev/pricing |
| **Total orientativo** | | **~US$75–80** | derivado |

Supuestos: piloto de 3–5 comercios y ~5 repartidores. Alternativas más baratas o más caras en doc 13. **Costes no incluidos**: IA (transcripción + extracción, depende de Q-03), mensajería (Evolution: solo el servidor; Meta Cloud API: tarifas por conversación/mensaje no evaluadas), mapas, cuentas de tiendas de apps (Apple/Google), dominio, impuestos.

### 10.2 Dimensionamiento supuesto (para validar con Q-02)

300 pedidos/día en total, ~12 mensajes por pedido ⇒ ~3.600 mensajes/día (pico del orden de 1 msg/s); 5 repartidores con 1 punto cada 10 s durante ~4 h/día ⇒ ~7.000 puntos/día; Realtime: decenas de conexiones y < 1 M mensajes/mes. Está muy por debajo de los límites Free/Pro de Supabase (200/500 conexiones; 2 M/5 M mensajes) **[V]**. **[S]** — son supuestos de arquitectura, no datos del piloto.

### 10.3 Riesgos operativos principales

| # | Riesgo | Prob. | Impacto | Mitigación |
| --- | --- | --- | --- | --- |
| R-1 | Evolution API: bloqueo de la cuenta de WhatsApp del comercio, desconexiones, cambios de versión sin aviso (se observan *issues* públicos de webhooks que no entregan algunos mensajes o fallan en versiones publicadas **[S]**) | Alta | Alto | Interfaz de proveedor; número de prueba; monitoreo de conexión; plan B Meta Cloud API; no prometer a clientes (CLAUDE.md) |
| R-2 | Pérdida de un mensaje si el proveedor no reintenta y PostgreSQL falla en ese instante | Baja | Medio | Alertas, `readyz`, receptor de respaldo a futuro |
| R-3 | GPS en segundo plano poco fiable en ciertos Android | Media | Medio | Prueba en dispositivos reales, servicio en primer plano, degradación elegante |
| R-4 | Revisión de Google Play/Apple para permisos de ubicación en segundo plano | Media | Medio (calendario) | Iniciar temprano; distribución interna para el piloto |
| R-5 | RLS mal configurada filtra datos entre comercios | Baja | Muy alto | Pruebas de dos comercios en CI; revisión obligatoria |
| R-6 | Datos personales fuera del país / proveedor de IA | Media | Alto | Revisión legal (ARQ-17); minimizar lo enviado a la IA |
| R-7 | Costes de IA o de Redis gestionado por comando fuera de presupuesto | Media | Medio | Topes de gasto (Supabase Pro trae *spend cap* activo por defecto **[V]**), métricas de coste, plan de precio fijo para Redis |
| R-8 | Persona única operando todo (bus factor) | Alta | Medio | Runbooks, alertas, simplicidad (sin microservicios) |
| R-9 | BullMQ/Supabase cambian versión mayor/precios | Baja | Bajo | Fijar versiones; revisión trimestral de límites |

## 11. Qué se simula y qué es real, por entorno

| Capa | Local (dev) | CI / test | Staging | Producción |
| --- | --- | --- | --- | --- |
| PostgreSQL | **Real** (local). Con Supabase CLI + Docker: stack completo; sin ellos: Postgres 16 + shim | **Real** (servicio efímero) | **Real** (proyecto Supabase) | **Real** (Supabase Pro) |
| RLS | Real (verificable en Postgres local) | Real (suite de aislamiento) | Real | Real |
| Auth / Storage / Realtime | Reales solo con el stack de Supabase local; si no, **simulados/omitidos** | Omitidos o stack local | **Reales** | **Reales** |
| Redis/BullMQ | **Real** (`redis-server` local) | **Real** (servicio efímero) | **Real** | **Real** (AOF, `noeviction`) |
| WhatsApp | **Simulado** (`fake` provider, rotulado) | **Simulado** | **Real con un número de prueba** y Evolution API (requiere G-2) | **Real** (comercios del piloto, tras validar D-02/D-03) |
| IA (transcripción/extracción) | **Simulada** con respuestas grabadas (fixtures), o real si hay clave | **Simulada** (determinista) | **Real** (requiere clave: G-2/Q-03) | **Real** |
| Mapas | **Stub** (distancia lineal) | **Stub** | Real si se decide proveedor | Real |
| GPS del repartidor | **Simulado** (reproductor de rutas) | **Simulado** | **Dispositivo real** (para validar D-08) | Dispositivo real |
| Notificaciones push al repartidor | Stub | Stub | Real | Real |
| Datos | Sintéticos | Sintéticos | Sintéticos + piloto interno | Reales (con consentimiento y retención) |

**Qué se puede declarar verificado hoy en este contenedor** (ya comprobado **[L]**: patrón RLS de dos comercios en PostgreSQL 16 con shim, debounce de BullMQ y persistencia AOF; ver doc 13 §9) (Node 22, pnpm 10, PostgreSQL 16 con binarios de servidor, `redis-server` 7.0.15, Docker CLI con el *daemon* apagado; sin Supabase CLI ni credenciales externas): migraciones SQL y pruebas de aislamiento RLS en Postgres 16 con shim; lógica de estados; BullMQ contra `redis-server` (incluido el comportamiento de debounce/reintentos); el camino completo de mensajes con el proveedor `fake`. **No verificable aquí**: Auth, Storage y Realtime reales de Supabase, WhatsApp real, IA real, GPS en dispositivo, tiendas de apps.

## 12. Estructura de monorepo recomendada (solo propuesta; **no crear** hasta G-1)

```text
llevi/
├─ apps/
│  ├─ web/                 # Next.js: (panel) y (seguimiento) como route groups; hostnames app.* y t.*
│  ├─ mobile-driver/       # Expo / React Native (development build)
│  └─ api/                 # Node: src/http (API + webhooks) y src/worker (BullMQ); mismo paquete
├─ packages/
│  ├─ contracts/           # esquemas Zod → tipos + OpenAPI; eventos y payloads (doc 12)
│  ├─ domain/              # máquinas de estado, reglas, errores de dominio (puro, sin I/O)
│  ├─ db/                  # tipos generados, helpers de acceso con merchant_id obligatorio
│  ├─ messaging/           # MessagingProvider + adaptadores (evolution, meta_cloud, fake)
│  ├─ ai/                  # AiProvider + adaptadores + esquemas de extracción
│  ├─ maps/                # MapsProvider (stub al inicio)
│  └─ config/              # tsconfig, eslint, validación de variables de entorno
├─ supabase/
│  ├─ migrations/          # SQL puro (formato compatible con Supabase CLI y con psql)
│  ├─ seed/                # datos sintéticos de dos comercios
│  └─ tests/               # pruebas de aislamiento RLS
├─ infra/                  # compose local, plantillas de despliegue (docs/13)
└─ docs/ design/ prototype/   # ya existen
```

Regla de dependencias: `apps/*` → `packages/*`; `domain` no importa nada de infraestructura; `contracts` es la única fuente de los tipos de frontera.

## 13. Estado de las pruebas previas (de v0.1) y qué se agrega

Se conserva la lista y se completa con criterios medibles:

- **Evolution API en entorno comercial** (D-02) — VALIDATION_PENDING. Prueba: instancia con número de prueba, 72 h de operación continua, medir desconexiones, mensajes perdidos/duplicados y entrega de audio/ubicación. Responsable del detalle: `docs/05`.
- **Redis/BullMQ con mensajes reales** (D-06) — VALIDATION_PENDING. Prueba: ráfagas de 2–10 mensajes con audios; medir lotes correctos, ningún mensaje perdido tras matar Redis y el worker, y latencia ventana→borrador. **Ya verificado en parte [L]** (2026-11-27, BullMQ 6.7.10 contra Redis 7.0.15): el debounce con `replace` colapsa 10 mensajes en un único job con los datos del último, y con AOF un job demorado sobrevive a un `kill -9` de Redis mientras que sin persistencia se pierde. Falta probar con proveedor `fake` y audios. *Spike* comparativo opcional con el backend PostgreSQL de BullMQ (OPEN-ARQ-A).
- **GPS en segundo plano en dispositivos reales** (D-08) — VALIDATION_PENDING. Prueba: 3 modelos de Android + 1 iPhone, pantalla bloqueada, 30 min de recorrido, medir huecos y batería; requiere dispositivos y *development build*.
- **RLS y aislamiento** — **verificado [L]** el patrón base en Postgres 16 local con shim (owner A ve 1 fila, owner B 2, repartidor y usuario desconocido 0, escritura sin política rechazada; ver doc 13 §9). Falta la suite completa sobre el esquema real (`docs/04`).

## 14. Preguntas abiertas y qué se necesita de otros agentes

| ID | Pregunta | Para quién | Efecto |
| --- | --- | --- | --- |
| OPEN-ARQ-A | ¿BullMQ sobre Redis o sobre PostgreSQL en el piloto? (spike) | Arquitecto + Backend | Infra, coste, simplicidad |
| OPEN-ARQ-B | Herramienta de logs/errores y presupuesto | PM + Arquitecto | Observabilidad |
| OPEN-ARQ-C | ¿Un pedido “abierto” de una conversación se amplía con mensajes nuevos o cada lote crea un pedido nuevo? | PM/UX + IA (`docs/05`) | Modelo de lote/borrador |
| OPEN-ARQ-D | Ventana de debounce y tope máximo | PM/UX | Experiencia (latencia vs. agrupación) |
| OPEN-ARQ-E | ¿El repartidor ve el teléfono del cliente? ¿qué muestra el seguimiento (nombre del repartidor, destino)? | PM/UX | Privacidad y DTOs |
| OPEN-ARQ-F | Expiración del enlace de seguimiento y retención de audios/ubicaciones | PM + legal | ARQ-17 |
| OPEN-ARQ-G | ¿Dónde pueden alojarse los datos personales y qué proveedores de IA son aceptables? | PM + asesoría legal | ARQ-16/17 |
| OPEN-ARQ-H | ¿El token del enlace de seguimiento se guarda solo como hash (se muestra una vez; copiar de nuevo = rotar) o también cifrado para poder volver a mostrarlo? | Seguridad + PM | ARQ-05b, doc 12 §6.5 |
| Q-01 | ¿Repartidores del comercio o de Llevi (oferta/aceptación)? | PM | Estados de entrega, `merchant_drivers` |
| Q-06 | ¿El MVP responde por WhatsApp desde la bandeja? | PM | Cola `outbound`, riesgo de cuenta |
| Q-07 | Moneda, forma de pago informativa, zona horaria | PM / Backend | `docs/04`, contratos (se asume `UYU` y `America/Montevideo` solo como propuesta) |
| Integraciones | Firma/autenticidad de webhooks de Evolution, formato real de eventos, entrega de medios, límites de envío | `docs/05` | ARQ-09, normalización |
| Backend (Fase 2) | Esquema definitivo, mecanismo de “consulta como usuario”, RLS por tabla | `docs/04` | ARQ-03/04, doc 12 |

## 15. Fuentes consultadas (2026-11-27)

Las páginas se leyeron el 2026-11-27 (algunas con copia en caché del mismo día o del día anterior según el servicio de extracción). Marca **[V]** = verificado en la fuente primaria.

- Supabase — Precios: <https://supabase.com/pricing> (planes, cuotas, cómputo, backups, PITR, Realtime, Storage, logs) **[V]**.
- Supabase — Límites de Realtime (actualizado 2026-10-29): <https://supabase.com/docs/guides/realtime/limits> **[V]**.
- Supabase — Autorización de Realtime y Broadcast: <https://supabase.com/docs/guides/realtime/authorization>, <https://supabase.com/docs/guides/realtime/broadcast> **[V]**.
- Supabase — Límites de Edge Functions (actualizado 2026-11-20): <https://supabase.com/docs/guides/functions/limits> **[V]**.
- Supabase — Buckets y control de acceso de Storage: <https://supabase.com/docs/guides/storage/buckets/fundamentals>, <https://supabase.com/docs/guides/storage/security/access-control> **[V]**.
- Supabase — Claves de API (publicable/secreta; deprecación de `anon`/`service_role` a principios de 2027): <https://supabase.com/docs/guides/getting-started/api-keys> **[V]**. JWT y *Custom Access Token Hook*: <https://supabase.com/docs/guides/auth/jwts> **[V]**.
- Supabase — Desarrollo local (CLI requiere un runtime de contenedores) y autoalojamiento: <https://supabase.com/docs/guides/local-development/cli/getting-started>, <https://supabase.com/docs/guides/self-hosting> **[V]**.
- BullMQ — *Going to production*: <https://docs.bullmq.io/guide/going-to-production>; deduplicación y modo debounce: <https://docs.bullmq.io/guide/jobs/deduplication>; backend PostgreSQL: <https://docs.bullmq.io/guide/postgresql>; *changelog* v5: <https://docs.bullmq.io/changelogs/changelog-v5> **[V]**.
- Redis — Licencias: <https://redis.io/legal/licenses/> **[V]**.
- Expo — `expo-location` (SDK 58, segundo plano, permisos, Expo Go): <https://docs.expo.dev/versions/latest/sdk/location/> **[V]**. Precios de EAS: <https://expo.dev/pricing> **[V]**.
- Next.js — Route Handlers: <https://nextjs.org/docs/app/getting-started/route-handlers> (la versión exacta de Next.js se fija al crear el proyecto).
- Vercel — Precios: <https://vercel.com/pricing> **[V]**; uso de Hobby limitado a uso personal no comercial según su documentación de *fair use* y términos (<https://vercel.com/docs/limits/fair-use-guidelines>, <https://vercel.com/terms>), confirmado en el resultado de búsqueda del 2026-11-27 **[V]**.
- Meta — Webhooks de WhatsApp (firma `X-Hub-Signature-256`): <https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint> **[V]**.
- Evolution API — **no se pudo leer su documentación oficial** (la página consultada devolvió 404 y el repositorio no estaba habilitado para el cliente de GitHub de la sesión). Solo se vieron *issues* públicos (p. ej. <https://github.com/evolution-foundation/evolution-api/issues/2573>) como señal cualitativa **[S]**. Lo completa `docs/05`.
- Uruguay — Ley 18.331, art. 23: <https://www.impo.com.uy/bases/leyes/18331-2008/23> **[V]** (texto legal; no es asesoramiento jurídico).
- Render, Railway, Fly.io, Upstash, Hetzner, Google Maps Platform, GitHub Actions: ver doc 13 §6 y §8.

**No verificado (hay que comprobar antes de depender de ello):** firma/reintentos de Evolution API; reintentos de Meta ante fallas; regiones de hosting cercanas a Uruguay; si los backups de Supabase incluyen objetos de Storage; precios de Sentry/otras herramientas de logs; precio de la suscripción de Railway Hobby; tarifas de mensajería de Meta Cloud API; comportamiento de Metro/Expo en monorepo pnpm; rendimiento de RLS con subconsultas; alternativas pg-boss/Graphile Worker; costes y calidad de proveedores de IA.
