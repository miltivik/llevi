# 02 — Flujos de usuario

> Versión 0.1 — **esqueleto**. Cada flujo se completa con: quién actúa, qué ve, qué cambia en el sistema y qué pasa si falla. Los estados de abajo son una **propuesta inicial, no definitiva** (validación pendiente, D-07b).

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

## Estados — propuesta inicial (validación pendiente)

> Borrador redactado sin acceso a las notas originales de la conversación: contrastar con lo delineado antes y corregir. Pedido y entrega tienen **máquinas de estado separadas**.

**Pedido:** `borrador` → `pendiente_de_revision` → `confirmado` → `en_preparacion` → `listo` → `completado`; también `cancelado`.

**Entrega:** `sin_asignar` → `asignada` → `retirada` → `en_camino` → `entregada`; también `fallida` / `cancelada`.

Reglas: un pedido no pasa a `confirmado` con datos esenciales faltantes; la entrega se crea solo para pedidos confirmados que requieren envío.
