# 00 — Product brief

> Versión 0.2. Lectura de 5-10 minutos. Lo no validado está marcado como tal.
>
> **Etiquetas de estado:** `CONFIRMED` (lo confirmó el fundador) · `PROPOSED` (recomendación del equipo, no aprobada) · `VALIDATION_PENDING` (requiere prueba o investigación) · `OPEN` (pregunta sin responder). Equivalen a Confirmada / Propuesta / Pendiente de validación de `08-decisions-and-open-questions.md`. Toda hipótesis nuestra dice "suposición del equipo": **no hay datos de mercado propios ni de terceros en este documento**.

## Qué es Llevi

Llevi es una plataforma SaaS de **gestión y coordinación de pedidos y entregas** para restaurantes, rotiserías y comercios gastronómicos con delivery, en Uruguay. `CONFIRMED` (D-01): **no es un marketplace**.

Los comercios siguen recibiendo pedidos por los canales que ya usan (WhatsApp y llamadas). Llevi los **centraliza y ordena**: bandeja de conversaciones, borradores de pedido generados por IA que una persona **siempre** revisa, panel operativo, asignación de repartidores, app móvil del repartidor y seguimiento web para el cliente con enlace privado, sin instalar nada.

> Propuesta de valor (texto provisto por el fundador en el encargo; copy final de marca sigue provisional, D-11b):
> **«Menos complicaciones. Más control. Mejores entregas.»**

## Problema

> Todo este apartado es **suposición del equipo** (punto de partida, `VALIDATION_PENDING`) hasta tener entrevistas con comercios (ver `07-go-to-market.md`).

Muchos comercios gastronómicos reciben pedidos por WhatsApp (y llamadas) de forma manual:

1. **Pedidos dispersos:** mensajes sueltos, audios, ubicaciones, fotos, correcciones ("sacale la cebolla", "mejor dos") repartidas en una conversación larga.
2. **Errores y pérdidas:** un ítem que se pasa por alto, una dirección mal copiada, un mensaje que quedó sin responder en hora pico.
3. **Coordinación de entrega a mano:** avisar al repartidor por mensaje o llamada, sin saber con claridad quién lleva qué ni en qué estado está.
4. **El cliente pregunta "¿ya salió?":** no tiene seguimiento; el comercio gasta tiempo respondiendo lo mismo.
5. **Sin registro:** si hay un reclamo, no hay historial confiable de qué se pidió, quién lo confirmó, quién lo llevó y cuándo.

Lo que **no sabemos**: con qué frecuencia pasa cada uno, cuánto le cuesta al comercio, cuál es el que más le duele y cuánto estaría dispuesto a pagar por resolverlo. Eso es lo primero a validar.

## Personas y necesidades

Las personas son **hipótesis de trabajo** (suposición del equipo), no perfiles investigados. Se ajustan después de las entrevistas.

| Persona | Quién es (hipótesis) | Qué necesita | Qué no tolera |
| --- | --- | --- | --- |
| **Dueño/a o encargado/a del comercio** | Quien decide qué herramienta se usa y paga por ella. Puede ser también quien atiende el WhatsApp | Que no se le pierdan pedidos; ver de un vistazo qué está pendiente, en preparación o en la calle; no cambiar cómo lo contactan sus clientes; confiar en que nada se confirma solo | Una herramienta lenta o compleja ("no es un ERP"); depender de capacitación larga; riesgos para su número de WhatsApp |
| **Operador/a (quien atiende y carga pedidos)** | Persona del local que lee mensajes, confirma y coordina en hora pico | Revisar un borrador en pocos segundos, corregirlo y confirmar; saber qué mensaje llegó y cuál quedó sin atender | Perder tiempo corrigiendo borradores mal armados; tener que alternar entre muchas pantallas |
| **Repartidor/a** | Puede ser empleado del comercio o independiente (`OPEN`, Q-01) | Ver qué entregas tiene, dónde retirar y dónde entregar, y marcar estados con pocos toques | Que la app gaste la batería o requiera datos de más; que lo obliguen a compartir ubicación fuera de una entrega |
| **Cliente final** | Persona que pide por WhatsApp, sin cuenta ni app | Saber en qué estado está su pedido sin escribirle al comercio | Instalar una app o registrarse; que se expongan sus datos |

## Casos de uso principales

Detalle y criterios de aceptación en `01-scope-mvp.md`; flujos en `02-user-flows.md`.

1. **Recibir un pedido por mensaje** y verlo ordenado en una bandeja, sin perderlo. El comercio puede trabajar desde su WhatsApp habitual y desde la bandeja de Llevi (`CONFIRMED`; si el MVP permite *responder* desde la bandeja es `OPEN`, Q-06).
2. **Revisar y confirmar un borrador de pedido** armado por IA, con el mensaje original a la vista. La IA nunca confirma (`CONFIRMED`, D-04).
3. **Operar el pedido** en el panel: preparación, listo, completado o cancelado.
4. **Asignar un repartidor** manualmente y seguir la entrega.
5. **Entregar desde el móvil:** el repartidor actualiza estados y, durante la entrega activa, comparte ubicación (si la integración se valida, D-08).
6. **Seguimiento del cliente:** enlace privado con el estado del pedido; ubicación solo durante la entrega activa.
7. **Consultar el historial** de lo que pasó con un pedido.

Flujo mínimo del MVP: Recepción → Interpretación → Revisión → Confirmación → Preparación → Asignación → Entrega → Seguimiento → Finalización.

## Propuesta de valor

Ordenar el flujo completo **mensaje → pedido → entrega → seguimiento** sin que el comercio cambie cómo lo contactan sus clientes.

| Promesa | Cómo se traduce | Cómo se verifica (piloto) |
| --- | --- | --- |
| **Menos complicaciones** | Un borrador armado reemplaza el copiado manual; menos mensajes sueltos | Tiempo de "mensaje recibido → pedido confirmado"; % de pedidos sin retipeo |
| **Más control** | Panel con todos los pedidos y estados; historial; nada se confirma sin revisión | Pedidos perdidos o duplicados; el comercio sabe el estado de cada pedido sin preguntar |
| **Mejores entregas** | Asignación clara, estados del repartidor, seguimiento para el cliente | Consultas "¿dónde está mi pedido?" al comercio; entregas fallidas |

Principios de producto:

- **Velocidad operativa antes que completitud.** El panel no es un ERP ni un sistema contable.
- **Humano en el circuito.** La IA propone; una persona decide.
- **Degradación elegante.** Si falla la IA, el audio, WhatsApp o el GPS, el comercio sigue trabajando a mano.
- **Información pública mínima** en el seguimiento del cliente.

## Tres experiencias

| Experiencia | Prioridad de diseño |
| --- | --- |
| Panel web del comercio | Velocidad operativa: pocos clics para revisar, confirmar y asignar |
| App móvil del repartidor | Pocos toques por estado; consumo contenido; ubicación solo en entrega activa |
| Seguimiento web del cliente | Enlace con token no adivinable; datos estrictamente mínimos; sin app ni registro |

## Diferenciación frente a marketplaces

- No es un marketplace: el cliente sigue siendo del comercio (`CONFIRMED`, D-01).
- No hay catálogo público ni competencia entre locales ni comisión por venta intermediada.
- Se integra al canal que el comercio ya usa, sin pedirle al cliente final que cambie de hábito.

Alternativas reales que habrá que mirar (no investigadas todavía): WhatsApp Business con catálogo y respuestas rápidas, libreta o planilla, sistemas de punto de venta con módulo de delivery y marketplaces de reparto. `OPEN`: mapear qué usan hoy los comercios del segmento antes de afirmar diferencias.

## Modelo de negocio (en exploración)

`OPEN` (D-10). Hipótesis agregada por Claude, **no es una decisión del fundador**: suscripción mensual por comercio y/o costo por pedido. No hay precios, ni rangos, ni datos de disposición a pagar. Se explora en las entrevistas y el piloto (`07-go-to-market.md`).

## Hipótesis a validar con comercios

Cada hipótesis es una **suposición del equipo**. Cómo se validan, en detalle: `07-go-to-market.md`.

| ID | Hipótesis | Si es falsa… | Cómo se valida |
| --- | --- | --- | --- |
| H-01 | Los comercios del segmento reciben una parte importante de sus pedidos por WhatsApp o llamada | El centro de gravedad del producto cambia (por ejemplo, hacia pedidos presenciales o por otras plataformas) | Entrevistas: canales y proporción aproximada, estimada por el propio comercio |
| H-02 | Perder, confundir o duplicar pedidos es un dolor real y recurrente | La propuesta de "control" pierde fuerza; quedaría la coordinación de entrega | Entrevistas: último pedido mal tomado; frecuencia y costo percibido |
| H-03 | Coordinar la entrega a mano (aviso al repartidor, "¿dónde está?") genera fricción | Asignación y seguimiento pasan a ser secundarios | Entrevistas y observación en hora pico |
| H-04 | El cliente final valoraría un enlace de seguimiento (o el comercio valora ahorrarse las consultas) | El seguimiento se reduce al mínimo | Entrevistas; en piloto, uso del enlace y consultas evitadas |
| H-05 | Un borrador de IA con revisión humana ahorra tiempo frente a cargar el pedido a mano | Si corregir toma tanto como tipear, la IA no justifica su costo | Piloto: tiempo de revisión, % de borradores confirmados sin cambios o con cambios menores |
| H-06 | Los comercios aceptan trabajar con su WhatsApp actual conectado a Llevi, entendiendo los riesgos que impliquen | Habrá que migrar a otro canal, y cambia el onboarding | Entrevistas y piloto; depende de la validación de D-02/D-03 |
| H-07 | Los comercios tienen repartidores propios y los coordinan a mano | Si usan terceros o no reparten, cambian asignación y app (Q-01) | Entrevistas |
| H-08 | Pagarían una suscripción o un costo por pedido, y la IA y la infraestructura pueden costar menos que lo que pagan | El modelo no cierra | Entrevistas de precio; costo real por pedido medido en piloto |
| H-09 | Un/a operador/a sin capacitación larga puede usar el panel en hora pico | La interfaz es demasiado compleja | Piloto: tiempo de aprendizaje y errores |
| H-10 | Los repartidores aceptan compartir ubicación durante la entrega activa | Seguimiento con mapa pasa a futuro; quedan solo estados | Piloto con repartidores reales; prueba de GPS en dispositivos (D-08) |

## Qué sabemos y qué falta validar

| Sabemos | Falta validar |
| --- | --- |
| El problema existe en el segmento objetivo (**hipótesis de partida**, no medida) | Disposición a pagar y precio |
| Evolution API ya funcionó con WhatsApp normal en un uso previo del fundador | Evolution API dentro del flujo de Llevi: estabilidad, riesgos de cuenta y viabilidad comercial (D-02) |
| | Meta Coexistence: elegibilidad y alta (D-03) |
| | Recepción integrada de audio y ubicación |
| | GPS en segundo plano en dispositivos reales (D-08) |
| | Calidad de la IA con español rioplatense, abreviaturas y direcciones informales |
| | Cuántos comercios y repartidores en el piloto; repartidores del comercio o de Llevi |
| | Tacuarembó como lugar del piloto (PROPOSED, D-12) |

## Público inicial

Restaurantes, rotiserías y comercios gastronómicos con delivery. Mercado inicial **propuesto**: Tacuarembó, Uruguay (`PROPOSED`, D-12; no confirmado como lugar del piloto). Segmento detallado en `07-go-to-market.md`.

## Fuera del producto (resumen)

Marketplace, pagos complejos, facturación electrónica, contabilidad, fidelización, promociones, optimización de rutas, IA autónoma, predicción de demanda, analítica compleja, app nativa para clientes y múltiples sucursales con lógica avanzada. Detalle en `01-scope-mvp.md`.

## Preguntas abiertas de producto

Ver `08-decisions-and-open-questions.md`. Las que más condicionan este brief: Q-01 (repartidores), Q-02 (tamaño del piloto), Q-03 (proveedor de IA), Q-06 (responder desde la bandeja) y D-10 (modelo de negocio).
