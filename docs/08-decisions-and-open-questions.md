# 08 — Decisiones y preguntas abiertas

Estados: **Confirmada** (elegida por nosotros) · **Propuesta** (recomendación sin aprobar) · **Pendiente de validación** (requiere prueba o investigación) · **Descartada**.

Solo lo *Confirmada* es requisito. Una *Propuesta* no se convierte en requisito por estar escrita.

| ID | Decisión | Estado | Notas |
| --- | --- | --- | --- |
| D-01 | Llevi es gestión de pedidos y entregas, no un marketplace | Confirmada | |
| D-02 | Evolution API con WhatsApp normal | Pendiente de validación — **candidata prioritaria para el prototipo** | Ya se usó con WhatsApp normal y funcionó (experiencia del fundador, fuera de Llevi). Falta validar estabilidad, riesgos para la cuenta del comercio y viabilidad comercial antes de prometerla a clientes |
| D-03 | Meta Cloud API / Coexistence | Pendiente de validación | Verificar elegibilidad y alta |
| D-04 | Borradores de IA con revisión humana; sin confirmación automática | Confirmada | Ver alcance MVP |
| D-05 | Stack: Next.js, Expo, Supabase (Postgres/Auth/RLS/Realtime) | Propuesta | Ver `03-architecture.md` |
| D-06 | Mensajes originales guardados en PostgreSQL; Redis (+ BullMQ) agrupa mensajes entrantes antes de procesarlos | Propuesta — decisión técnica provisional | Enfoque acordado en conversación, sujeto a prueba con mensajes reales |
| D-07 | Estados separados para pedido y para entrega | Confirmada (separación) | La separación está acordada |
| D-07b | Listas concretas de estados de pedido y entrega | Propuesta inicial, validación pendiente | Borrador en `02-user-flows.md` |
| D-08 | GPS en segundo plano del repartidor | Pendiente de validación | Prototipo en dispositivo real |
| D-09 | Proveedor de mapas/rutas/geocodificación | Pendiente de validación | Por evaluar |
| D-10 | Modelo de negocio: suscripción y/o costo por pedido | Hipótesis agregada por Claude, **no decidida** | Validar con comercios |
| D-11a | Mascota: nutria; personalidad equilibrada; concepto 3D con hoodie; se prefirió el primer concepto visual | Confirmada | Referencia guardada en `design/references/mascot/branding-sheet-v1.webp` |
| D-11b | Nombre "Llevi", paleta y tipografía | Provisional | Paleta tomada de la hoja de branding; ver `06-visual-identity.md` |
| D-12 | Tacuarembó como mercado inicial / lugar del piloto | Propuesta | No confirmado como decisión de hacer el piloto allí |

## Preguntas abiertas

1. ¿Cuántos comercios y repartidores tendrá el piloto?
2. ¿Los repartidores son del comercio o de Llevi?
3. ¿Qué proveedor de IA para transcripción e interpretación?
4. ¿Dónde se aloja el worker (Redis/BullMQ)?
5. ¿Idiomas y variantes de dirección/ubicación a soportar (calles de Tacuarembó, referencias informales)?
