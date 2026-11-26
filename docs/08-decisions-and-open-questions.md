# 08 — Decisiones y preguntas abiertas

Estados: **Confirmada** (elegida por nosotros) · **Propuesta** (recomendación sin aprobar) · **Pendiente de validación** (requiere prueba o investigación) · **Descartada**.

Solo lo *Confirmada* es requisito. Una *Propuesta* no se convierte en requisito por estar escrita.

| ID | Decisión | Estado | Notas |
| --- | --- | --- | --- |
| D-01 | Llevi es gestión de pedidos y entregas, no un marketplace | Confirmada | |
| D-02 | WhatsApp normal vía Evolution API | Pendiente de validación | Ya usada antes; falta probar en el flujo de Llevi y en entorno comercial |
| D-03 | Meta Cloud API / Coexistence | Pendiente de validación | Verificar elegibilidad y alta |
| D-04 | Borradores de IA con revisión humana; sin confirmación automática | Confirmada | Ver alcance MVP |
| D-05 | Stack: Next.js, Expo, Supabase (Postgres/Auth/RLS/Realtime) | Propuesta | Ver `03-architecture.md` |
| D-06 | Redis + BullMQ para acumulación y jobs | Propuesta | Probar con mensajes reales |
| D-07 | Estados de pedido y de entrega (listas concretas) | Pendiente de validación | Definir en `02-user-flows.md`; separados entre sí |
| D-08 | GPS en segundo plano del repartidor | Pendiente de validación | Prototipo en dispositivo real |
| D-09 | Proveedor de mapas/rutas/geocodificación | Pendiente de validación | Por evaluar |
| D-10 | Modelo de negocio y precios | Pendiente de validación | Ver brief |
| D-11 | Nombre "Llevi", mascota nutria, paleta y tipografía | Propuesta | Provisionales hasta ver referencias |
| D-12 | Mercado piloto: Tacuarembó | Confirmada | |

## Preguntas abiertas

1. ¿Cuántos comercios y repartidores tendrá el piloto?
2. ¿Los repartidores son del comercio o de Llevi?
3. ¿Qué proveedor de IA para transcripción e interpretación?
4. ¿Dónde se aloja el worker (Redis/BullMQ)?
5. ¿Idiomas y variantes de dirección/ubicación a soportar (calles de Tacuarembó, referencias informales)?
