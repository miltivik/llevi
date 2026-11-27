# 15 — Auditoría del repositorio y plan de trabajo

> Fase 0 · Product & Engineering Lead · estado del repo: rama `ccr-e6581b6c-dj0vwn` en `d3a9ccf`, árbol limpio. Este documento es del líder; los demás agentes no lo editan.

## 1. Inventario

| Qué | Dónde | Estado real |
| --- | --- | --- |
| Guía para Claude Code | `CLAUDE.md` | Vigente. Hay que ajustarlo al nuevo flujo (ver §3) |
| Docs de producto | `docs/00`, `01`, `02`, `06`, `08` | v0.1. `02` es un esqueleto: flujos sin detallar |
| Arquitectura | `docs/03` | v0.1, todo **propuesta**. Sin contratos ni infra |
| Docs inexistentes | `04`, `05`, `07`, `09`, `10`–`14` | No creados (el README ya marca 04, 05, 07, 09 como pendientes; 10–14 no figuran en el índice) |
| Diseño | `design/` | Hoja de branding v1 en `references/mascot/`; `logo/` y `ui/` vacías; tokens de color/tipografía provisionales |
| Prototipo | `prototype/index.html` + `assets/` | Maqueta HTML de una sola página, **100 % mocks**, sin backend. No es código de producto |
| Código de aplicación | — | **No existe.** Sin `package.json`, monorepo, migraciones, CI ni tests |
| `.env.example` | raíz | Plantilla con nombres provisionales, sin valores |
| Ramas | `main` (solo commit inicial), `ccr-e6581b6c-dj0vwn` | Todo el trabajo está en la segunda; no hay PR |

**Entorno de desarrollo disponible en este contenedor:** Node 22, pnpm 10, PostgreSQL 16 (cliente `psql`), `redis-server` 7, Docker CLI (daemon sin verificar), 4 CPU / 15 GB. **No** hay Supabase CLI instalado. Una prueba "con servicios reales" de WhatsApp o IA **no es posible aquí sin credenciales y un número de prueba** (ver §5).

## 2. Contradicciones y desfases detectados

| # | Hallazgo | Resolución provisional |
| --- | --- | --- |
| C-1 | **Estados de pedido/entrega.** `02-user-flows.md` tiene un borrador mío en español (9 estados) escrito sin acceso a las notas originales. El megaprompt trae otra lista en inglés (`draft … rejected`; `unassigned … returned`) con `offered`/`accepted` y `rejected`/`returned`, que mi borrador no tenía | Tomar la **lista del megaprompt como base** (viene de ustedes y está en inglés, como exige el código). Mi borrador queda **reemplazado**. Sigue siendo propuesta (D-07b) hasta validar con flujos reales |
| C-2 | **Canal de trabajo.** El megaprompt dice que el comercio debe poder trabajar **desde WhatsApp y desde la bandeja de Llevi**. No estaba en ningún doc. Implica **mensajes salientes** (responder desde Llevi por WhatsApp) | Se registra como decisión confirmada por el usuario (D-13). Falta definir si el MVP incluye responder desde la bandeja: pregunta abierta Q-06 |
| C-3 | **Regla de CLAUDE.md "plan y OK antes de tocar código" / "no crear `apps/` sin alcance aprobado"** vs. megaprompt "no te detengas" | El megaprompt autoriza trabajar por fases, pero **crear estructura de código (Fase 3) queda bloqueado hasta que apruebes `docs/01-scope-mvp.md`**. Es el primer checkpoint |
| C-4 | **Git.** El megaprompt (regla 16) prohíbe commits/push/PR sin autorización explícita; en las fases anteriores de esta sesión sí hice commit y push | Desde ahora **no hay commits ni push sin que lo pidas**. Todo lo nuevo queda sin commitear en la rama. Los commits previos no se revierten |
| C-5 | **Piloto en Tacuarembó.** El megaprompt habla de "comercios gastronómicos de Uruguay", sin ciudad | D-12 sigue como propuesta |
| C-6 | `design/README.md` dice que las carpetas de referencias están vacías; ya no es cierto para `mascot/`. `06-visual-identity.md` dice "pendiente incorporar imágenes de la nutria" | Desfase menor; lo corrige el agente de UX |
| C-7 | El prototipo usa estados en español y un flujo simplificado | Se mantiene como maqueta visual; no se actualiza. Se marcará como "no es el producto" en su README (ya lo dice) |
| C-8 | `docs/03` no menciona **Supabase Storage** (audios/adjuntos), que sí figura en el megaprompt | Lo incorpora el agente de arquitectura |
| C-9 | Palettes: coincide `06` con `visual-tokens.md` | Sin contradicción |

## 3. Reglas de operación para esta ejecución

1. **Sin commits, push, PR ni cambio de rama** hasta que lo autorices. Todo el trabajo queda en el árbol de trabajo para tu revisión.
2. **Un solo escritor por archivo** (tabla de propiedad abajo). `docs/08` (decisiones) y `docs/15` (este) son **solo del líder**: los agentes proponen decisiones en su informe y yo las consolido.
3. Fases 1–2 son **solo documentación e investigación**. No se escribe código de aplicación antes del gate de alcance (§4).
4. Lo que el equipo propone se marca `PROPOSED`; nada se presenta como decisión tuya si no la confirmaste.
5. Se reutilizan los documentos existentes; no se duplica contenido.

## 4. Plan de trabajo y tablero

**Gates que requieren tu aprobación** (no los doy por resueltos):

- **G-1 · Alcance del MVP:** aprobar `01-scope-mvp.md` y el catálogo de estados antes de crear `apps/`, `packages/`, `infra/` (Fase 3).
- **G-2 · Cuentas y credenciales de prueba:** proyecto Supabase (o autorización para usar Postgres local), número de WhatsApp de prueba, proveedor de IA y su clave (ver §5).
- **G-3 · Proveedor de WhatsApp para el prototipo**, una vez entregada la investigación de riesgos.

### Tablero

| ID | Tarea | Agente | Estado | Depende de | Archivos que puede modificar |
| --- | --- | --- | --- | --- | --- |
| T-00 | Auditoría del repositorio | Lead | DONE | — | `docs/15` |
| T-01 | Brief, alcance MVP, requisitos F/NF, criterios de aceptación, GTM, roadmap | PM/BA | DONE (verificado) | T-00 | `docs/00`, `01`, `07`, `10` |
| T-02 | Flujos de usuario, especificación UX, wireframes, desfases de `design/` | UX/UI | DONE (verificado) | T-00 (usa estados de C-1) | `docs/02`, `06`, `11`, `design/README.md`, `design/tokens/**`, `design/wireframes/**` |
| T-03 | Arquitectura, multi-tenant, authN/Z, eventos, observabilidad, contratos API preliminares, entornos | Arquitecto | DONE (verificado) | T-00 | `docs/03`, `12`, `13` |
| T-04 | Investigación de integración WhatsApp (Evolution API, alternativas oficiales), agrupación de mensajes, audio, extracción con IA, riesgos | IA & WhatsApp | DONE (verificado) | T-00 | `docs/05` |
| T-05 | Integrar entregas de T-01…T-04, resolver contradicciones, consolidar decisiones | Lead | DONE (consolidación de Fase 1; `08` v0.2) | T-01…T-04 | `docs/08`, `docs/15`, `README.md`, `CLAUDE.md` |
| T-06 | Modelo de datos, máquinas de estados con transiciones y roles, RLS (diseño) | Backend | BACKLOG | T-05, G-1 | `docs/04` |
| T-07 | Seguridad y privacidad (modelo de amenazas, enlaces, ubicación, retención), plan de pruebas | QA/Seguridad | BACKLOG | T-05 | `docs/09`, `docs/14` |
| T-08 | Estructura del repo, tooling, migraciones iniciales, CI, "el proyecto corre en local" | Backend + Front + QA | BACKLOG | G-1, G-2, T-06 | `apps/**`, `packages/**`, `infra/**` (a asignar) |
| T-09…T-14 | Vertical slices 1–6 | según slice | BACKLOG | T-08 | a asignar por slice |
| T-15 | Pruebas integradas y de fallos; preparación del piloto | QA | BACKLOG | slices | `docs/09`, guías operativas |

Orden de integración: T-01/T-02/T-03/T-04 en paralelo → T-05 (yo) → **G-1** → T-06/T-07 → T-08 → slices en serie (cada una con prueba de aceptación propia).

## 5. Bloqueos y riesgos para el criterio de éxito

El MVP exige un flujo "con servicios y datos reales en un entorno de pruebas". Hoy eso depende de cosas que **este contenedor no tiene**:

| Necesidad | Estado | Qué hace falta |
| --- | --- | --- |
| WhatsApp real (Evolution API) | Bloqueado | Una instancia de Evolution API alcanzable, un número de WhatsApp de prueba (no uno de un cliente) y quien escanee el QR. Además, `Evolution API` no es un servicio oficial de Meta: riesgo de bloqueo de cuenta y de condiciones de uso (a documentar en `05`) |
| Supabase | Parcial | Sin CLI aquí. Opciones: proyecto Supabase real, o Postgres 16 + Redis locales con scripts SQL equivalentes (RLS verificable en Postgres local; Auth/Realtime/Storage no) |
| IA (transcripción + extracción) | Bloqueado | Proveedor y clave de API. Pregunta abierta |
| GPS en segundo plano | Bloqueado para verificar | Requiere dispositivo real; no se puede probar en este entorno |
| Mapas | Sin decidir | Proveedor y presupuesto |
| Red | Por confirmar | Los agentes de investigación necesitan acceso web a documentación primaria |

Por eso, hasta tener G-2, solo podré declarar verificado lo que corra en Postgres/Redis locales y con proveedores simulados **identificados como tales**.

## 6. Preguntas abiertas que bloquean o condicionan decisiones

| ID | Pregunta | Afecta |
| --- | --- | --- |
| Q-01 | ¿Los repartidores son del comercio (sin aceptar/rechazar) o de Llevi (con oferta)? | Estados `offered/accepted`, app del repartidor |
| Q-02 | ¿Cuántos comercios y repartidores en el primer piloto? | Dimensionamiento, costes |
| Q-03 | ¿Proveedor de IA para transcripción e interpretación? | Costes, privacidad, `05` |
| Q-04 | ¿Dónde se aloja el worker (Redis/BullMQ)? | `13` |
| Q-05 | ¿Quién es "el equipo" en la práctica: vos solo, y quién escanea el QR de WhatsApp del comercio piloto? | Onboarding |
| Q-06 | ¿El MVP incluye **responder por WhatsApp desde la bandeja de Llevi** o solo recibir? | Alcance, riesgos de cuenta |
| Q-07 | ¿Moneda, formas de pago a registrar (solo informativas) y zona horaria? | Modelo de datos |
| Q-08 | ¿Se acepta Postgres/Redis locales como entorno de pruebas hasta tener Supabase? | G-2 |

## 7. Evaluación del MVP hoy

Cobertura de los criterios de éxito del megaprompt (§13): **0 de 12 pasos funcionan con servicios reales**. Existe únicamente una maqueta visual con datos simulados. No se declara ningún porcentaje de avance.

## 8. Resultado de la Fase 1

- T-01…T-04 entregados y verificados; T-05 (consolidación) hecho: `docs/08` v0.2 recoge las decisiones; L-01…L-04 resuelven las divergencias; `README.md` y `CLAUDE.md` actualizados.
- Corrección de esta auditoría: el daemon de Docker está **apagado** en este contenedor (Docker Compose y Supabase CLI no se pueden probar aquí).
- Siguiente: **G-1** (tu aprobación de alcance y estados) → T-06/T-07 (modelo de datos, seguridad y pruebas).
