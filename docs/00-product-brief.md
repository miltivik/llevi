# 00 — Product brief

> Versión 0.1. Lectura de 5 minutos. Lo no validado está marcado como tal.

## Problema

Muchos restaurantes y comercios de comida reciben pedidos por WhatsApp de forma manual: mensajes sueltos, audios, ubicaciones, correcciones. Después coordinan a mano la entrega. Se pierden pedidos, se cometen errores y no hay seguimiento para el cliente.

## Público inicial

Restaurantes y comercios de comida, empezando por **Tacuarembó, Uruguay**.

## Propuesta de valor

Ordenar el flujo completo **mensaje → pedido → entrega → seguimiento** sin que el comercio cambie cómo lo contactan sus clientes. La IA arma borradores de pedido; una persona los revisa y confirma.

## Roles

| Rol | Qué hace | Herramienta |
| --- | --- | --- |
| Comercio | Recibe, revisa y confirma pedidos; asigna repartidores | Panel web |
| Repartidor | Retira y entrega pedidos | App móvil |
| Cliente | Hace el pedido por WhatsApp y lo sigue | WhatsApp + web de seguimiento (sin instalar app) |

## Diferenciación frente a marketplaces

- No es un marketplace: el cliente sigue siendo del comercio.
- No hay catálogo público ni competencia entre locales.
- Se integra al canal que el comercio ya usa (WhatsApp).

## Modelo de negocio (en exploración)

No definido. Hipótesis a evaluar: suscripción mensual por comercio y/o costo por pedido. Ver `docs/08-decisions-and-open-questions.md`.

## Qué sabemos y qué falta validar

| Sabemos | Falta validar |
| --- | --- |
| El problema existe en el segmento objetivo (hipótesis de partida) | Disposición a pagar y precio |
| Hay experiencia previa con Evolution API | Evolution API con WhatsApp normal dentro del flujo de Llevi, a escala comercial |
| | Meta Coexistence: elegibilidad y alta |
| | Recepción integrada de audio y ubicación |
| | GPS en segundo plano en dispositivos reales |
