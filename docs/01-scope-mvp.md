# 01 — Alcance del MVP

> Versión 0.1. Evita que el MVP crezca sin control. Cambios de alcance se registran en `08-decisions-and-open-questions.md`.

| Entra en el MVP | Fuera del MVP inicial |
| --- | --- |
| Panel web del comercio | Marketplace público |
| Bandeja de conversaciones | App obligatoria para clientes |
| Borradores de pedidos con IA | Confirmación automática sin revisión |
| Pedidos y estados básicos | Optimización avanzada de rutas |
| Asignación de repartidores | Red abierta de repartidores |
| App de repartidor | Funciones sociales |
| Seguimiento web con token | Historial público de ubicaciones |
| WhatsApp mediante un proveedor probado | Promesa de compatibilidad con cualquier número |

## Aclaraciones

- **Evolution API** con WhatsApp normal es la candidata prioritaria del prototipo, pero sigue siendo un **objetivo a validar** (estabilidad, riesgos de cuenta, viabilidad comercial), no una capacidad garantizada ni prometible a clientes.
- "Proveedor probado" significa que el flujo de Llevi se verificó con ese proveedor antes de ofrecerlo a un comercio.
- Todo trabajo fuera de esta tabla requiere decisión explícita.

## Flujo vertical objetivo (primer hito)

mensaje → borrador → confirmación → entrega → seguimiento.

Audios, acumulación con Redis, GPS y escenarios de error se agregan después.
