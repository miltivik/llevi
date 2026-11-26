# 02 — Flujos de usuario

> Versión 0.1 — **esqueleto**. Cada flujo se completa con: quién actúa, qué ve, qué cambia en el sistema y qué pasa si falla. Los estados de pedido y entrega **no están definidos todavía**: ver `08-decisions-and-open-questions.md` (D-07). No inventarlos en código.

## Plantilla por flujo

- **Actor:**
- **Disparador:**
- **Qué ve el actor:**
- **Qué cambia en el sistema:**
- **Si falla:**

## Flujos a documentar

| # | Flujo | Estado |
| --- | --- | --- |
| F1 | Alta y configuración de un comercio | por detallar |
| F2 | Conexión de WhatsApp | por detallar (depende de D-02, D-03) |
| F3 | Recepción de texto, audio y ubicación | por detallar |
| F4 | Acumulación de mensajes y creación del borrador | por detallar |
| F5 | Revisión y confirmación del pedido | por detallar |
| F6 | Preparación y asignación de repartidor | por detallar |
| F7 | Retiro y entrega | por detallar |
| F8 | Seguimiento web del cliente | por detallar |
| F9 | Cancelaciones, errores y desconexiones | por detallar |

## Principios ya acordados

- La IA produce **borradores**; el comercio revisa y confirma.
- Un pedido no se confirma con datos esenciales faltantes.
- El audio puede fallar sin bloquear el trabajo manual.
- El sistema informa cuando WhatsApp o el GPS se desconectan.
- Pedido y entrega tienen estados independientes.
