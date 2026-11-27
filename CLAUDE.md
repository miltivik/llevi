# CLAUDE.md — Llevi

Guía de trabajo para Claude Code. Es breve a propósito: el detalle vive en `docs/`. Si algo no está documentado, **no lo inventes: preguntá**.

## Qué es Llevi

Plataforma de gestión de pedidos y entregas para comercios (restaurantes y comercios de comida; mercado inicial propuesto: Tacuarembó, Uruguay). **No es un marketplace.**

- WhatsApp es un **canal de entrada** de pedidos.
- El **panel web del comercio** es el centro operativo.
- El **repartidor** usa una app móvil.
- El **cliente** sigue su pedido desde una web (enlace con token), sin instalar nada.

## Dónde mirar

| Necesito saber… | Documento |
| --- | --- |
| Qué es el producto | `docs/00-product-brief.md` |
| Qué entra y qué no en el MVP | `docs/01-scope-mvp.md` |
| Flujos de usuario | `docs/02-user-flows.md` |
| Arquitectura y stack | `docs/03-architecture.md` |
| Modelo de datos | `docs/04-data-model.md` (pendiente) |
| Integraciones y riesgos (WhatsApp, audio, IA) | `docs/05-integrations.md` |
| Especificación UX y wireframes | `docs/11-ux-specification.md`, `design/wireframes/` |
| Contratos de API / despliegue | `docs/12-api-contracts.md`, `docs/13-deployment-and-infrastructure.md` |
| Auditoría y plan de trabajo | `docs/15-repository-audit.md` |
| Identidad visual | `docs/06-visual-identity.md` y `design/` |
| Decisiones y pendientes | `docs/08-decisions-and-open-questions.md` |

Antes de tocar código, leé los documentos relevantes a la tarea.

## Estado de las decisiones

Cada decisión está **Confirmada**, **Propuesta**, **Pendiente de validación** o **Descartada** en `docs/08-decisions-and-open-questions.md`. Solo lo *Confirmado* es requisito. Una *Propuesta* no es un requisito: si tu tarea depende de ella, avisá y pedí confirmación.

## Reglas de desarrollo

- Trabajá en **tareas pequeñas**. Antes de modificar código, proponé un plan breve y esperá OK.
- No inventes estados de pedido, estados de entrega ni flujos: usá los de `docs/02-user-flows.md` (propuesta vigente, aún no aprobada: D-07b en `docs/08`); si faltan o cambian, proponelos y preguntá.
- Pedido y entrega tienen **estados separados**.
- Cada registro operativo pertenece a un comercio (`merchant_id`) o tiene una relación de acceso explícita. Nunca mezclar datos entre comercios.
- Los borradores de pedido generados por IA **requieren revisión humana**; nunca confirmar automáticamente.
- Mensajes entrantes idempotentes: un mensaje duplicado no puede crear dos pedidos.

## Reglas de seguridad

- Nunca commitear secretos. Usá `.env` local y mantené `.env.example` sin valores reales.
- Validá la autenticidad de los webhooks antes de procesarlos.
- El enlace de seguimiento del cliente usa un token no adivinable y no expone datos privados (teléfono, dirección de otros pedidos, ubicación fuera de la entrega activa).
- La captura de ubicación del repartidor se detiene al terminar la entrega.
- RLS de Supabase activa en toda tabla con datos de comercios.

## Qué NO hacer

- No procesar mensajes de WhatsApp dentro del handler del webhook: el webhook solo valida, encola y responde rápido.
- No usar Redis como almacenamiento permanente (es cache/cola; la fuente de verdad es PostgreSQL).
- **Evolution API** es la candidata prioritaria para el prototipo (ya funcionó con WhatsApp normal), pero no la prometas a clientes hasta validar estabilidad, riesgos de cuenta y viabilidad comercial. **Meta Coexistence**: elegibilidad sin verificar.
- No prometer en copy, README ni UI compatibilidad con "cualquier WhatsApp".
- No agregar funcionalidades fuera de `docs/01-scope-mvp.md`.
- No crear carpetas de código (`apps/`, `packages/`, `infra/`) sin que el alcance esté aprobado.

## Idioma

Documentación y copy de producto en español rioplatense. Código, nombres de variables y commits en inglés.
