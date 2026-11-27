# 13 — Despliegue e infraestructura

> **Versión 0.1 · 2026-11-27 · Autor: Arquitecto / Tech Lead.** Estado: **PROPOSED**. Es documentación de diseño: **no hay** `infra/`, `docker-compose.yml`, workflows de CI ni scripts en el repositorio (bloqueado hasta aprobar G-1). Los fragmentos de este documento son **ejemplos ilustrativos**.
> Arquitectura y decisiones: [`03-architecture.md`](03-architecture.md). Contratos: [`12-api-contracts.md`](12-api-contracts.md).
> Marcadores: **[V]** = verificado el 2026-11-27 en fuente primaria (§14); **[S]** = supuesto / no verificado; **[L]** = verificado **en este contenedor** ejecutando el comando (§9).

## 1. Resumen y recomendación de partida

| Tema | Recomendación (PROPOSED) |
| --- | --- |
| Entornos | `local` → `ci` (efímero) → `staging` → `production` |
| Base de datos / Auth / Storage / Realtime | **Supabase**: un proyecto por entorno. **Producción en plan Pro** (en Free no hay backups automáticos y el proyecto se pausa tras 1 semana de inactividad **[V]**) |
| Servicio `api` + `worker` + Redis | Plataforma de contenedores de precio predecible (candidatas: Render, Railway, Fly.io o un VPS); **Redis con AOF y `noeviction`** |
| Web (Next.js) | Hosting Node/serverless **comercial** (Vercel **Hobby no es para uso comercial** **[V]**) |
| App del repartidor | Expo + EAS Build/Update; distribución interna para el piloto |
| CI/CD | GitHub Actions; despliegue automático a staging y manual aprobado a producción |
| Piloto | Un comercio, repartidores propios, modo observado, *kill switch* por comercio (§11) |
| Presupuesto de infraestructura del piloto | **≈ US$42–80/mes** según opción (§7), sin IA ni tarifas de mensajería |

Q-04 (¿dónde se aloja el worker?) sigue **abierta**: el desglose de §6–§7 permite decidirla con números.

## 2. Entornos

| Entorno | Para qué | Infraestructura | Datos | Reales vs. simulados |
| --- | --- | --- | --- | --- |
| **local** | Desarrollo diario | Opción A (completa): Supabase CLI (requiere Docker) + Redis por compose. Opción B (liviana): PostgreSQL 16 + Redis + *shim* de Auth (§3, §9) | Sintéticos (`seed`) | WhatsApp, IA, mapas, GPS: **simulados**. Postgres, Redis y RLS: reales |
| **ci** | Pruebas automáticas por PR | Servicios efímeros del runner (Postgres 16, Redis) | Sintéticos | Todo lo externo simulado; suite de aislamiento RLS y de contratos |
| **staging** | Integración real y ensayo de despliegues | Proyecto Supabase propio (puede ser Free, aceptando pausa y falta de backups), `api`/`worker`/Redis desplegados, número de WhatsApp **de prueba** | Sintéticos + pruebas internas | WhatsApp real con número de prueba y Evolution API (**requiere G-2**), IA real (**requiere clave**), GPS en dispositivos reales |
| **production** | Piloto y operación | Supabase **Pro**, servicios con alertas y backups verificados | **Reales** (consentimiento, retención) | Todo real |

Reglas: staging y producción **nunca comparten** proyecto Supabase, Redis, claves ni números de WhatsApp. Datos de producción no se copian a staging (si hace falta, se anonimizan). Cada entorno muestra un **banner de entorno** y los proveedores simulados se identifican en logs (`provider=fake`).

Supabase Branching (ramas de base por PR) existe desde Pro a US$0,01344 por rama y hora **[V]**; no es necesario para el piloto.

## 3. Qué se puede levantar localmente

### 3.1 Estado de este contenedor

| Herramienta | Estado **[L]** |
| --- | --- |
| Node | v22.23.5 |
| pnpm | 10.28.0 |
| PostgreSQL | cliente `psql` 16.15 **y binarios de servidor** (`initdb`, `pg_ctl`, `postgres`) |
| Redis | `redis-server` 7.0.15 (línea BSD-3, ver §6.9) |
| Docker | CLI 29.9.3 + plugin Compose 5.7.1; **el *daemon* no está en ejecución** (sin `/var/run/docker.sock`) |
| Supabase CLI | **No instalado** (se instala con `pnpm add -D supabase`) y requiere un runtime de contenedores **[V]**, es decir, el daemon de Docker |

Consecuencia: aquí se puede ejecutar **Postgres 16 y Redis directamente** (sin Docker) y verificar RLS y colas (§9). Supabase completo (Auth, Storage, Realtime) y `docker compose` quedan para una máquina con Docker funcionando.

### 3.2 Opción A — Stack completo con Supabase CLI (máquina de desarrollo con Docker)

`supabase init` + `supabase start` levanta Postgres, Auth, Storage, Realtime, Studio y Mailpit en contenedores; muestra URL local (`http://127.0.0.1:54321`), conexión a base (`postgresql://postgres:postgres@127.0.0.1:54322/postgres`) y las claves **publicable y secreta** locales **[V]**. Con los puertos por defecto se ejecuta **un** proyecto local por máquina **[V]**. El stack local **no** es un despliegue autoalojado y no debe exponerse a Internet **[V]**.

Redis (y el simulador de WhatsApp si se hace como servicio) se levantan con un compose propio; las apps (`web`, `api`, `worker`, `mobile-driver`) corren en el host con `pnpm dev`.

### 3.3 Opción B — Liviana, sin Supabase CLI (`docker compose`; ilustrativo)

```yaml
# infra/local/docker-compose.yml  — ILLUSTRATIVE, not created (blocked until G-1)
name: llevi-local
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${LOCAL_PG_PASSWORD}      # value comes from local .env, never committed
    ports: ["54322:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data", "./shim:/docker-entrypoint-initdb.d:ro"]
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U postgres"], interval: 5s, retries: 10 }

  redis:
    image: redis:7.2-alpine          # BSD-3 line; or valkey/valkey (BSD-3). See §6.9 for the licence timeline
    command: ["redis-server", "--appendonly", "yes", "--appendfsync", "everysec", "--maxmemory-policy", "noeviction"]
    ports: ["56379:6379"]
    volumes: ["redisdata:/data"]

  mailpit:                           # catches Auth emails when using Supabase CLI instead; optional here
    image: axllent/mailpit
    ports: ["8025:8025", "1025:1025"]
    profiles: ["mail"]

  # evolution-api:                   # real WhatsApp prototype; image/config to be defined in docs/05 and only with a TEST number
  #   profiles: ["whatsapp-real"]

volumes: { pgdata: {}, redisdata: {} }
```

Contenido del *shim* de la Opción B (`infra/local/shim/*.sql`, ilustrativo): roles `anon`, `authenticated`, `service_role`; esquemas `auth` y `app`; función `auth.uid()` que lee `request.jwt.claim.sub`; las migraciones reales (`supabase/migrations/*.sql`, SQL puro) se aplican encima. **No** reemplaza a Auth/Storage/Realtime: sirve para RLS, migraciones, estados y colas.

### 3.4 Qué queda cubierto en cada opción

| Capacidad | A (Supabase CLI) | B (compose/shim) | Sin Docker (§9) |
| --- | :-: | :-: | :-: |
| Migraciones SQL y RLS | ✔ | ✔ | ✔ |
| Aislamiento entre comercios (suite de dos comercios) | ✔ | ✔ | ✔ |
| Auth real, Storage, políticas de Storage | ✔ | ✘ | ✘ |
| Realtime y políticas de `realtime.messages` | ✔ | ✘ | ✘ |
| BullMQ, *debounce*, reintentos, AOF | ✔ (Redis por compose) | ✔ | ✔ |
| Flujo mensaje → borrador con proveedores simulados | ✔ | ✔ | ✔ |
| WhatsApp / IA / GPS reales | ✘ (requieren cuentas y dispositivos) | ✘ | ✘ |

## 4. Variables de entorno (solo nombres; **sin valores**)

Convenciones: `NEXT_PUBLIC_*` y `EXPO_PUBLIC_*` se incluyen en el *bundle* del cliente: **nunca** secretos. Las columnas de entorno indican dónde se define. Todas se validan al arrancar (esquema Zod en `packages/config`); si falta una requerida, el proceso **no inicia**.

> **Aviso sobre `.env.example`:** el archivo actual usa nombres legados de Supabase (`SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`). Supabase anuncia la deprecación de `anon` y `service_role` para principios de 2027 y recomienda publicable/secreta **[V]**. Este documento propone los nombres nuevos; la actualización de `.env.example` se hará al aprobar G-1 (no se modificó aquí).

| Variable | Qué es | Secreto | Dónde se usa | Local | Staging | Prod |
| --- | --- | :-: | --- | :-: | :-: | :-: |
| `NODE_ENV` | Modo | — | web, api, worker | ✔ | ✔ | ✔ |
| `APP_ENV` | `local` \| `ci` \| `staging` \| `production` (banner, simulaciones) | — | todos | ✔ | ✔ | ✔ |
| `LOG_LEVEL` | Nivel de logs | — | api, worker | ✔ | ✔ | ✔ |
| `PUBLIC_APP_URL` | URL del panel | — | api, web | ✔ | ✔ | ✔ |
| `PUBLIC_TRACKING_URL` | URL base del seguimiento (`t.*`) | — | api, web | ✔ | ✔ | ✔ |
| `PUBLIC_API_URL` | URL pública del API (webhooks, CORS) | — | web, mobile, api | ✔ | ✔ | ✔ |
| `CORS_ALLOWED_ORIGINS` | Lista de orígenes permitidos | — | api | ✔ | ✔ | ✔ |
| `SUPABASE_URL` | URL del proyecto | — | web, api, worker, mobile | ✔ | ✔ | ✔ |
| `SUPABASE_PUBLISHABLE_KEY` | Clave publicable (`sb_publishable_…`) | — (pública) | web, mobile, api | ✔ | ✔ | ✔ |
| `SUPABASE_SECRET_KEY` | Clave secreta (`sb_secret_…`), omite RLS | **Sí** | **solo** api y worker | ✔ | ✔ | ✔ |
| `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Réplica pública para el navegador | — | web | ✔ | ✔ | ✔ |
| `EXPO_PUBLIC_SUPABASE_URL` / `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Idem para la app | — | mobile | ✔ | ✔ | ✔ |
| `EXPO_PUBLIC_API_URL` | URL del API para la app | — | mobile | ✔ | ✔ | ✔ |
| `DATABASE_URL` | Conexión Postgres (pooler) para api/worker | **Sí** | api, worker | ✔ | ✔ | ✔ |
| `DATABASE_DIRECT_URL` | Conexión directa (migraciones) | **Sí** | CI/CD, migraciones | — | ✔ | ✔ |
| `REDIS_URL` | Conexión Redis (BullMQ) | **Sí** | api, worker | ✔ | ✔ | ✔ |
| `QUEUE_BACKEND` | `redis` \| `postgres` (spike OPEN-ARQ-A) | — | api, worker | ✔ | ✔ | ✔ |
| `APP_ENCRYPTION_KEY` | Clave AES-256-GCM para credenciales de canal en base | **Sí** | api, worker | ✔ | ✔ | ✔ |
| `TRACKING_TOKEN_BYTES` | Longitud del token (por defecto 32) | — | api | ✔ | ✔ | ✔ |
| `TRACKING_LINK_TTL_HOURS` | Expiración tras finalizar el pedido (valor OPEN) | — | api, worker | ✔ | ✔ | ✔ |
| `MESSAGING_PROVIDER_DEFAULT` | `fake` \| `evolution` \| `meta_cloud` | — | api, worker | ✔ | ✔ | ✔ |
| `WEBHOOK_PUBLIC_BASE_URL` | Base pública para registrar webhooks en el proveedor | — | api | — | ✔ | ✔ |
| `EVOLUTION_API_URL` | URL del servidor Evolution API | — | worker | opc. | ✔ | ✔ |
| `EVOLUTION_API_KEY` | Clave global de Evolution API | **Sí** | worker | opc. | ✔ | ✔ |
| `WHATSAPP_WEBHOOK_SECRET` | Secreto de webhook (si el proveedor lo permite; por canal se guarda cifrado en base) | **Sí** | api | ✔ (fake) | ✔ | ✔ |
| `META_APP_SECRET` · `META_VERIFY_TOKEN` · `META_GRAPH_API_VERSION` | Meta Cloud API (futuro, D-03) | **Sí** (los dos primeros) | api, worker | — | opc. | opc. |
| `AI_PROVIDER` | `fake` \| `<proveedor por definir>` | — | worker | ✔ | ✔ | ✔ |
| `AI_API_KEY` | Clave del proveedor de IA | **Sí** | worker | opc. | ✔ | ✔ |
| `AI_TRANSCRIPTION_MODEL` · `AI_EXTRACTION_MODEL` | Modelos | — | worker | opc. | ✔ | ✔ |
| `AI_MAX_DAILY_SPEND_USD` | Tope de gasto de seguridad (a implementar en la app) | — | worker | — | ✔ | ✔ |
| `MAPS_PROVIDER` · `MAPS_API_KEY` | Mapas (D-09 por decidir) | **Sí** (clave) | api (y web si hay mapa) | stub | opc. | opc. |
| `DEBOUNCE_WINDOW_MS` · `DEBOUNCE_MAX_WAIT_MS` | Ventana y tope de agrupación (OPEN-ARQ-D) | — | api, worker | ✔ | ✔ | ✔ |
| `RETENTION_RAW_WEBHOOK_DAYS` · `RETENTION_LOCATION_HOURS` · `RETENTION_MEDIA_DAYS` | Retención (OPEN-ARQ-F/G) | — | worker | ✔ | ✔ | ✔ |
| `SENTRY_DSN` (o equivalente; herramienta OPEN-ARQ-B) | Errores/logs externos | **Sí** | todos | — | opc. | ✔ |
| `EAS_PROJECT_ID` · `EXPO_TOKEN` | Builds de la app (el token es de CI) | **Sí** (token) | CI móvil | — | ✔ | ✔ |
| `LOCAL_PG_PASSWORD` | Contraseña de Postgres del compose local | — (solo dev) | compose local | ✔ | — | — |

## 5. Secretos

1. **Nunca en el repo.** `.env` y `.env.*` ya están en `.gitignore` (solo `.env.example`, sin valores). Añadir escaneo de secretos en CI (p. ej. `gitleaks` o el escaneo de secretos de GitHub) y un *pre-commit* opcional.
2. **Dónde viven:** local → `.env` del desarrollador; CI → *secrets* del repositorio/entorno de GitHub; staging/prod → almacén de secretos de la plataforma de hosting (variables cifradas) y de Supabase para Edge Functions (no se usan en el MVP). La plataforma de hosting no debe imprimir variables en los logs de build.
3. **Separación por entorno y por proceso:** la **clave secreta de Supabase** solo existe en `api` y `worker`; la web y la app reciben solo la publicable. Los límites de la plataforma (p. ej. Edge Functions: máx. 100 secretos, 48 KiB c/u, nombres sin prefijo `SUPABASE_` **[V]**) no aplican al MVP pero se tienen presentes.
4. **Credenciales por canal** (token/URL de Evolution del comercio) se guardan **cifradas** en `whatsapp_channels` con `APP_ENCRYPTION_KEY` (AES-256-GCM); no se loguean; rotación por canal.
5. **Rotación y respuesta a filtraciones:** calendario (p. ej. cada 6 meses y ante salida de una persona); runbook “secreto expuesto”: revocar → rotar → redeploy → revisar logs. Las claves de Supabase permiten crear varias claves secretas y revocar una sin afectar a las demás en la plataforma **[V]** (en autoalojado solo hay una por rol).
6. **BullMQ no debe contener datos sensibles en jobs** **[V]**; Redis se protege con contraseña/TLS y red privada.
7. **Webhooks:** secretos por canal; comparación en tiempo constante; nunca en logs.
8. **Móvil:** nada secreto en el *bundle* de Expo; los tokens de sesión van al almacenamiento seguro del sistema (`expo-secure-store`) **[S]**.

## 6. Hosting candidato y costes

> Precios de lista **verificados el 2026-11-27** en páginas oficiales **[V]**; sujetos a cambio; en USD salvo Hetzner (EUR) y sin impuestos. Son **órdenes de magnitud**, no cotizaciones. No se evaluaron regiones disponibles ni latencia desde Uruguay **[S]**.

### 6.1 Supabase (PostgreSQL, Auth, Storage, Realtime) — fuente: supabase.com/pricing

| Plan | Precio | Cuotas relevantes | Observaciones |
| --- | --- | --- | --- |
| Free | US$0 | 500 MB de base, 1 GB de archivos, 5 GB de egreso, 50.000 MAU, Realtime: 200 conexiones concurrentes y 2 M mensajes/mes, 500.000 invocaciones de Edge Functions; **2 proyectos activos** | **Se pausa tras 1 semana de inactividad**; **sin backups automáticos**; logs de 1 día; no apto para producción |
| **Pro** | **US$25/mes** (incluye US$10 de crédito de cómputo = una instancia Micro) | 8 GB de disco, 250 GB de egreso, **100 GB de archivos** (luego US$0,0213/GB), 100.000 MAU, Realtime: 500 conexiones y 5 M mensajes/mes, 2 M invocaciones de Edge Functions; **backups diarios por 7 días**; logs de 7 días; **sin pausa**; *spend cap* activo por defecto | PITR: desde **US$100/mes** por 7 días de retención. Instancias: Micro (1 GB, 60 conexiones directas/200 pooler) incluida; Small US$15 (2 GB); Medium US$60 (4 GB); Large US$110 (2 vCPU dedicadas, 8 GB) |
| Team | US$599/mes | + SOC 2, backups de 14 días | No necesario en el piloto |

Notas: el crédito de US$10 cubre el Micro; un Small suma US$5 netos **[V]**. Log Drain cuesta US$60/mes por drenaje **[V]** ⇒ no se usa en el piloto (ver `03` ARQ-14).

### 6.2 Web Next.js — fuente: vercel.com/pricing y términos

| Plan | Precio | Notas |
| --- | --- | --- |
| Hobby | US$0 | **Limitado a uso personal no comercial** según su documentación/términos **[V]** ⇒ válido solo para prototipos y para desarrollo, **no** para el piloto comercial |
| **Pro** | **US$20/mes** por asiento de desarrollador + US$20 de crédito de uso; asientos de solo lectura gratis | Uso medido por recurso (CDN, funciones, etc.) sobre el crédito; *spend management* con presupuesto por defecto de US$200 para equipos nuevos (configurable, con opción de pausa automática) |

Alternativa: ejecutar Next.js como contenedor Node en la misma plataforma que el API (Render/Railway/Fly), eliminando este ítem (con el coste de operar el SSR uno mismo).

### 6.3 Contenedores para `api` + `worker` (+ Redis)

| Plataforma | Precio de lista | Qué cubre el piloto | Observaciones |
| --- | --- | --- | --- |
| **Render** | Workspace Hobby US$0 (+ cómputo) / Pro US$25/mes (+ cómputo). Servicio web o *background worker* `0,5 CPU / 512 MB`: **US$7/mes**; `1 CPU / 2 GB`: US$25/mes. **Key Value** (Redis-compatible, persistencia en disco en planes pagos): 256 MB **US$10/mes**; 1 GB US$20/mes | `api` (US$7) + `worker` (US$7) + Key Value (US$10) = **US$24/mes** | Hobby: 5 GB de ancho de banda y retención de logs 7 días; ¿Hobby permite uso comercial? **[S]** no verificado en los términos; Pro suma US$25. Facturación por segundo; WebSockets y dominios personalizados incluidos |
| **Railway** | Hobby: incluye US$5 de uso/mes (si el uso es menor a US$5 no se cobra extra; si lo supera se cobra el total); Pro: incluye US$20. Tarifas por uso: memoria US$0,00000386/GB·s (≈ **US$10 por GB-mes**), CPU US$0,00000772/vCPU·s (≈ **US$20 por vCPU-mes**), salida US$0,05/GB. Redis/Postgres de un clic | Un `api` y un `worker` con ~0,25 vCPU y 512 MB cada uno ≈ US$10 + Redis ≈ US$5–8 ⇒ **~US$15–25/mes** **[S: estimación propia a partir de las tarifas; depende del uso real]** | Precio de la suscripción Hobby no figura en el texto leído **[S]**; cómputo por segundo; plan Free **duerme** sin tráfico saliente (no apto para worker) |
| **Fly.io** | `shared-cpu-1x` 256 MB **US$2,19/mes**; 512 MB **US$3,69/mes**; 1 GB US$6,70/mes (región más barata, Ashburn/Secaucus); volumen US$0,15/GB-mes; salida US$0,02/GB (NA/EU); IPv4 dedicada US$2/mes opcional | `api` 512 MB (3,69) + `worker` 512 MB (3,69) + Redis 512 MB con volumen (3,69 + 0,15) ≈ **US$11/mes** | **[S]** región en Sudamérica (precio US$0,04/GB de salida en Sudamérica/APAC) no evaluada; Redis lo operás vos (AOF en volumen) |
| **VPS** (p. ej. Hetzner Cloud) | Servidor compartido de entrada ≈ **€4,99/mes** sin IVA con **20 TB** de tráfico incluido; sedes listadas: Falkenstein, Núremberg, Helsinki y Singapur (**no hay una sede en Latinoamérica en lo extraído**) | Un solo VPS con `docker compose` (api + worker + Redis + Evolution) | Lo más barato, pero **máxima carga operativa** (parches, backups, monitoreo) y latencia mayor a Uruguay. RAM/disco del tipo mínimo: no capturados **[S]** |

### 6.4 Redis gestionado (alternativa a Redis propio) — fuente: upstash.com/pricing/redis

| Plan | Precio | Límites |
| --- | --- | --- |
| Free | US$0 | 250 MB, 10 GB de ancho de banda, **500.000 comandos/mes**, 1 base |
| Pay as you go | **US$0,20 por 100.000 comandos** + US$0,25/GB de almacenamiento | 100 GB; sin tope de comandos |
| Fixed 250 MB | **US$10/mes** (+ US$5 por región de lectura) | 250 MB, 50 GB de ancho de banda, sin cobro por comando |

BullMQ mantiene tráfico de comandos continuo aun sin trabajo **[S]**, por lo que el **precio por comando** puede crecer sin que haya actividad ⇒ preferir un plan **fijo** (Fixed o Render Key Value) o Redis propio. Todo Redis usado con BullMQ debe garantizar `noeviction` y persistencia **[V]**; verificar que el proveedor lo permita antes de contratarlo **[S]**.

### 6.5 App móvil — fuente: expo.dev/pricing

| Plan | Precio | Cuotas |
| --- | --- | --- |
| Free | US$0 | 15 builds Android + 15 iOS por mes (cola de baja prioridad, 45 min de límite), 60 min de CI/CD, actualizaciones OTA a **1.000 MAU**, envío a las tiendas |
| Starter | US$19/mes + uso | US$45 de crédito de builds, cola prioritaria, OTA a 3.000 MAU |
| Production | US$199/mes + uso | US$225 de crédito, OTA a 50.000 MAU |

Para el piloto alcanza el **Free**. Cuentas de tiendas (Apple Developer / Google Play Console): coste y plazos **no verificados** hoy **[S]**.

### 6.6 Mapas — fuente: Google Maps Platform (referencia, D-09 sin decidir)

Cobro por SKU con tope gratuito mensual por SKU; ejemplos **[V]**: *Compute Route Matrix Essentials* 10.000 llamadas gratis y luego US$5 por 1.000; *Compute Routes Pro* 5.000 gratis y luego US$10 por 1.000. Geocodificación y alternativas (Mapbox, OSM): **no evaluadas**. En el MVP puede arrancarse con ETA aproximada sin rutas.

### 6.7 IA y mensajería

- **IA** (transcripción + extracción): proveedor y precio **sin decidir (Q-03)**; se estima en `docs/05`. Se propone un tope de gasto diario en la propia app (`AI_MAX_DAILY_SPEND_USD`).
- **WhatsApp con Evolution API:** coste = servidor (§6.3) + operación; **no** hay tarifas de Meta por mensaje en esta vía, pero sí **riesgo de cuenta** (D-02, `docs/05`). **Meta Cloud API:** tarifas por conversación/plantilla **no evaluadas**.

### 6.8 GitHub Actions (CI)

La documentación oficial indica que cada plan incluye un monto mensual de cómputo para repositorios privados y que el excedente se factura **[V]**; la cifra exacta no se capturó en el extracto leído **[S]**. El pipeline propuesto (§8) es liviano (minutos de Linux).

### 6.9 Licencia de Redis (relevante para el compose y el hosting propio) **[V]** — redis.io/legal/licenses

Redis ≤ 7.2: BSD-3. Redis 7.4–7.8: RSALv2 o SSPLv1 (no son licencias aprobadas por OSI). Redis 8+: tri-licencia RSALv2/SSPLv1/AGPLv3 a elección. Valkey: BSD-3. El `redis-server` de este contenedor es 7.0.15 (línea BSD). Propuesta: **fijar `redis:7.2` o Valkey** en compose y dejar que el proveedor gestionado resuelva su licencia; consultar a asesoría legal solo si se redistribuye Llevi como producto autoalojado.

## 7. Topologías y presupuesto del piloto

Supuestos **[S]**: 3–5 comercios, ~5 repartidores, ~300 pedidos/día en total (ver `03` §10.2). Costes en US$/mes, **sin IA, sin tarifas de mensajería, sin cuentas de tiendas ni dominio**.

| Opción | Composición | Total aprox. | Pros | Contras |
| --- | --- | --- | --- | --- |
| **A — Recomendada de partida** | Supabase Pro 25 + Vercel Pro 20 + Render `api` 7 + `worker` 7 + Key Value 10 + Evolution en un contenedor chico 5–10 (**[S]**) | **≈ 75–80** | Poca operación, precios predecibles, Redis con persistencia gestionada | Dos proveedores de hosting; revisar si Render Hobby admite uso comercial (si no, +25) |
| **B — Todo en contenedores** | Supabase Pro 25 + Next.js, `api`, `worker`, Redis y Evolution en Fly.io (~3,69 × 4 + volúmenes) | **≈ 42–50** | Barato, un solo proveedor de cómputo | Más operación propia (Redis, SSR); región Sudamérica no evaluada |
| **C — VPS único** | Supabase Pro 25 + VPS ≈ 5–10 con `docker compose` | **≈ 30–40** | El más barato | Parches/backups/monitoreo a cargo del equipo; latencia a Uruguay mayor; punto único de falla |
| **D — Todo gratuito (solo dev/staging)** | Supabase Free + Vercel Hobby + Railway/Render Free | 0 | Para pruebas | Pausa por inactividad, sin backups, uso no comercial, workers que “duermen” |

Recomendación: **A** para el piloto (menos riesgo operativo), con **B** como camino de abaratamiento cuando el uso real esté medido. La decisión final (**ARQ-16/Q-04**) la toma el usuario con Q-02, la residencia de datos (`03` ARQ-17) y la disponibilidad de regiones.

## 8. CI/CD propuesto

**Proveedor:** GitHub Actions. **Flujo de ramas:** *trunk-based* con PRs cortos hacia `main`; un PR no se mezcla sin CI verde.

### 8.1 Pipeline por PR (rápido, sin credenciales externas)

1. Instalación (`pnpm install --frozen-lockfile`, caché de pnpm) y *lint* + *typecheck*.
2. Pruebas unitarias (`domain`, `contracts`, adaptadores con el proveedor `fake`).
3. **Base:** servicio Postgres 16 efímero → aplicar `supabase/migrations/*.sql` (con el *shim*) → **suite de aislamiento RLS** (dos comercios) → verificación de que toda tabla de `public` tiene RLS habilitada y forzada.
4. **Colas:** servicio Redis (`--appendonly yes --maxmemory-policy noeviction`) → pruebas de integración de BullMQ (debounce con *replace*, reintentos, idempotencia, recuperación del reconciliador).
5. **Contratos:** generar OpenAPI desde Zod y comprobar compatibilidad con la versión previa (cambios incompatibles fallan).
6. *Build* de `web`, `api` y *typecheck* de `mobile-driver`.
7. Escaneo de secretos (`gitleaks`) y auditoría de dependencias (`pnpm audit`).

### 8.2 Despliegue

| Disparo | Acción |
| --- | --- |
| Merge a `main` | Migraciones en **staging** → despliegue de `api` y `worker` → despliegue de `web` → pruebas de humo (`/readyz`, flujo `fake` mensaje→borrador) |
| Etiqueta/lanzamiento (`v*`) con **aprobación manual** | Mismo flujo contra **producción**, precedido por un respaldo lógico (`pg_dump`) |
| Móvil | PR/merge → *development build* con EAS; canal de actualizaciones OTA por entorno (`staging`, `production`); builds de tienda manuales |

**Migraciones:** compatibles hacia atrás (*expand → migrate → contract*), nunca destructivas en el mismo despliegue; si fallan, el despliegue se detiene. `api` y `worker` se despliegan **juntos** y con **cierre ordenado** (BullMQ: `SIGTERM`/`SIGINT` cierran el worker para evitar jobs *stalled* **[V]**). Reversión: redeploy de la imagen anterior; las migraciones no se revierten automáticamente (se corrige hacia adelante).

**Fuera de alcance de este documento:** infraestructura como código (Terraform, etc.); se evaluará si el número de entornos lo justifica.

## 9. Verificación local sin Docker ni Supabase CLI (este contenedor)

Verificado **[L]** el 2026-11-27 en este contenedor, con scripts descartables fuera del repositorio. Sirve como evidencia de que el MVP puede correr localmente en su núcleo (datos + colas) sin cuentas externas.

| Prueba | Cómo | Resultado |
| --- | --- | --- |
| PostgreSQL 16 local | `initdb` + `pg_ctl` como usuario `postgres`, directorio propio y puerto no estándar | Arranca y acepta conexiones |
| Patrón de RLS multi-tenant (ARQ-04) | *Shim* de roles `anon`/`authenticated`/`service_role` y `auth.uid()` leyendo `request.jwt.claim.sub`; tabla `orders` con RLS **forzada**; función `is_member` `SECURITY DEFINER` con `search_path` vacío; 2 comercios, 1 owner por comercio, 1 repartidor | Owner A ve 1 fila; owner B ve 2; el repartidor de A y un usuario desconocido ven **0**; un `INSERT` sin política falla con *“new row violates row-level security policy”*; `merchants` sin RLS aparece con `relrowsecurity = f`, lo que **detectaría** la verificación de CI |
| Redis 7.0.15 con AOF y `noeviction` | `redis-server --appendonly yes --appendfsync everysec --maxmemory-policy noeviction` | `PONG`; política `noeviction` activa |
| **Debounce de BullMQ (modo `replace`)** | BullMQ **6.7.10**, 10 mensajes de una conversación cada 200 ms con ventana de 1,5 s y otra conversación en paralelo | Se ejecuta **un** job por conversación, con los datos del **último** mensaje, ~1,5 s después del último (confirma que `replace` sobrescribe el payload ⇒ el job debe llevar solo ids, `03` ARQ-07) |
| Persistencia ante caída | Encolar un job demorado, esperar 2 s, `kill -9` a Redis y reiniciarlo | Con **AOF** el job **sobrevive** (`delayed: 1`); **sin persistencia se pierde** (`delayed: 0`) ⇒ AOF obligatorio y reconciliador contra PostgreSQL como red de seguridad |

**No verificable aquí:** Docker Compose (daemon apagado), Supabase CLI y servicios de Supabase (Auth/Storage/Realtime), Evolution API, IA, GPS, builds de Expo, despliegues reales.

## 10. Backups y recuperación

| Dato | Estrategia propuesta | Detalle |
| --- | --- | --- |
| **PostgreSQL (producción)** | Plan **Pro**: backups diarios retenidos 7 días **[V]**; **PITR** opcional desde US$100/mes por 7 días **[V]** — recomendado si el piloto confirma pedidos con valor económico | **Más** un `pg_dump` lógico nocturno a almacenamiento externo (otro proveedor/cuenta) cifrado, con retención 30 días, y antes de cada migración de producción |
| **PostgreSQL (staging)** | Free: **no tiene** backups automáticos **[V]**; se considera descartable (se recrea desde migraciones + seed) | — |
| **Storage (audios/adjuntos)** | Si se pierden, se pierde el audio original pero no el pedido; **verificar** si los backups de Supabase incluyen los objetos **[S]**; propuesta: copia periódica del bucket a almacenamiento externo o retención corta aceptada | Alineado con la retención limitada (`03` ARQ-17): no se guarda más de lo necesario |
| **Redis** | **No es fuente de verdad.** AOF `everysec` para minimizar retrasos; si se pierde, el **reconciliador** reencola desde PostgreSQL. Sin copias | Verificar en el ensayo de recuperación que no se pierda ningún mensaje |
| **Configuración** | Variables y secretos: inventario en el gestor de secretos + procedimiento de recreación documentado | — |
| **Código/infra** | Git | — |

**Objetivos propuestos para el piloto [S]:** RPO ≤ 24 h con backups diarios (≤ minutos con PITR); RTO ≤ 4 h. **Ensayo de restauración obligatorio antes del piloto** (restaurar un backup en un proyecto vacío y correr la suite de humo) y trimestral después.

## 11. Estrategia del piloto

**Principios:** empezar con **un** comercio, repartidores conocidos, soporte cercano, y la posibilidad de volver al método manual en minutos. Nada del piloto es una promesa de compatibilidad con “cualquier WhatsApp” (CLAUDE.md).

| Fase | Contenido | Criterio de salida |
| --- | --- | --- |
| **P0 — Local** | Flujo completo con proveedores simulados; suite de aislamiento RLS; spike de BullMQ (Redis vs PostgreSQL) | CI verde; `fake` mensaje→borrador→confirmación→entrega→seguimiento |
| **P1 — Staging real** | Evolution API con **número de prueba**, IA real, 2–3 dispositivos con GPS en segundo plano (D-08), builds de desarrollo | 72 h estables; métricas de pérdida/duplicado = 0; permisos de ubicación revisados |
| **P2 — Modo observado** | Un comercio piloto: Llevi **recibe e interpreta** pero el comercio sigue operando como siempre en paralelo; sin mensajes salientes | Calidad de borradores medida (% aceptados sin cambios), ningún dato cruzado, sin desconexiones críticas |
| **P3 — Piloto operativo** | El comercio confirma y despacha desde Llevi; repartidores con la app; seguimiento al cliente | Operación continua 2–4 semanas con indicadores acordados |

**Controles obligatorios antes de P2/P3:**

1. **Interruptores por comercio** (*feature flags*): desactivar la interpretación de IA, el saliente y el seguimiento sin redeploy; modo “solo bandeja”.
2. **Canal de WhatsApp del piloto**: decidir con el usuario (G-3) qué número se usa; **no** usar el número personal ni el de un cliente sin aceptación explícita del riesgo de cuenta (`docs/05`).
3. **Consentimiento y aviso de privacidad** para clientes finales, repartidores y comercio (revisión legal, `03` ARQ-17); definir retención y borrado.
4. **Alertas** activas (`03` ARQ-14) y una persona de guardia durante el horario de servicio del comercio.
5. **Plan de reversa:** el comercio mantiene su WhatsApp normal; si Llevi falla, se opera a mano. Todo mensaje recibido sigue visible en WhatsApp.
6. **Tope de costes:** *spend cap* de Supabase activo por defecto en Pro **[V]**, tope diario de gasto de IA, y revisión semanal de costes.
7. **App del repartidor:** distribución interna (prueba cerrada) para el piloto; iniciar temprano la declaración de permisos de ubicación en segundo plano/servicio en primer plano en Google Play y la justificación del permiso “Always” en iOS **[V]**, porque la revisión puede demorar.
8. **Ensayo de recuperación** (§10) y **prueba de aislamiento** en staging con dos comercios ficticios.

**Indicadores del piloto (propuesta, a acordar con PM):** % de mensajes convertidos en borrador; % de borradores confirmados sin edición / con edición / descartados; tiempo mensaje→borrador visible; pedidos duplicados (meta 0); entregas con seguimiento completo; desconexiones de WhatsApp por semana; costes por pedido (infra + IA).

## 12. Operación (a escribir antes del piloto)

Runbooks mínimos: WhatsApp desconectado; cola con retraso o Redis caído; fallas sostenidas de IA; restauración de backup; rotación de secretos; revocación de enlace de seguimiento por pedido erróneo; baja de un repartidor/miembro; incidente de datos personales. Se redactan en Fase 2 con QA/Seguridad (`docs/09`, `docs/14`).

## 13. Preguntas abiertas

| ID | Pregunta | Quién decide |
| --- | --- | --- |
| Q-04 | ¿Dónde se aloja `api`/`worker`/Redis? (§6–7) | Usuario, con este análisis |
| Q-02 | Tamaño del piloto (comercios y repartidores) | Usuario / PM |
| G-2 | Proyecto Supabase real, número de WhatsApp de prueba, proveedor y clave de IA, dispositivos | Usuario |
| G-3 | Proveedor de WhatsApp del prototipo, tras `docs/05` | Usuario |
| OPEN-ARQ-A/B | Backend de la cola (Redis vs PostgreSQL) y herramienta de logs/errores | Arquitecto + PM |
| OPEN-ARQ-G | Residencia de datos y proveedores de IA aceptables (Ley 18.331, art. 23) | PM + asesoría legal |
| — | ¿Render Hobby (u otra plataforma de nivel gratuito/entrada) admite uso comercial? | Verificar en términos antes de elegir |
| — | Regiones de Supabase y de la plataforma de contenedores más cercanas a Uruguay | Verificar antes de elegir |

## 14. Fuentes consultadas (2026-11-27)

- Supabase: precios <https://supabase.com/pricing> **[V]**; límites de Realtime <https://supabase.com/docs/guides/realtime/limits> **[V]**; límites de Edge Functions <https://supabase.com/docs/guides/functions/limits> **[V]**; claves de API <https://supabase.com/docs/guides/getting-started/api-keys> **[V]**; desarrollo local con CLI <https://supabase.com/docs/guides/local-development/cli/getting-started> y autoalojamiento <https://supabase.com/docs/guides/self-hosting> **[V]**.
- BullMQ: <https://docs.bullmq.io/guide/going-to-production>, <https://docs.bullmq.io/guide/jobs/deduplication>, <https://docs.bullmq.io/guide/postgresql> **[V]**.
- Redis licencias: <https://redis.io/legal/licenses/> **[V]**.
- Vercel: <https://vercel.com/pricing> **[V]**; uso de Hobby: <https://vercel.com/docs/limits/fair-use-guidelines>, <https://vercel.com/terms> (confirmado por resultado de búsqueda; no se transcribió el texto) **[V]**.
- Render: <https://render.com/pricing> **[V]**. Railway: <https://railway.com/pricing> **[V]**. Fly.io: <https://fly.io/docs/about/pricing/> **[V]**. Upstash: <https://upstash.com/pricing/redis> **[V]**. Hetzner Cloud: <https://www.hetzner.com/cloud/> **[V parcial]** (extracto incompleto).
- Expo: precios <https://expo.dev/pricing> **[V]**; ubicación en segundo plano <https://docs.expo.dev/versions/latest/sdk/location/> **[V]**.
- Google Maps Platform (referencia): <https://developers.google.com/maps/billing-and-pricing/pricing> **[V parcial]**.
- GitHub Actions (facturación incluida por plan): <https://docs.github.com/en/actions/concepts/billing-and-usage> **[V parcial]**.
- Verificaciones locales **[L]**: ejecutadas en este contenedor (§9).

**No verificado:** términos comerciales de los planes de entrada de Render/Railway/Fly; regiones y latencia; RAM/disco del tipo mínimo de Hetzner; precio de la suscripción de Railway Hobby; tarifas de Meta Cloud API; costes de Apple/Google; comportamiento de backups de Supabase con Storage; imagen y configuración de Evolution API; límites de GitHub Actions por plan.
