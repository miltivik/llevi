# 07 — Go-to-market

> Versión 0.1 · todo lo de este documento es **PROPOSED** salvo que diga otra cosa. **No hay datos de mercado, precios, cantidades de comercios ni competidores investigados**: donde falta, dice `OPEN` o "suposición del equipo". Este documento se escribe para ser refutado por las entrevistas.
>
> **Etiquetas:** `CONFIRMED` (confirmado por el fundador) · `PROPOSED` (recomendación del equipo) · `VALIDATION_PENDING` · `OPEN`.

## 1. Qué estamos tratando de aprender

Antes de vender, hay que responder cuatro preguntas, en este orden:

1. ¿El problema (pedidos que se pierden o se arman mal, entrega coordinada a mano, cliente sin información) es real y frecuente en el segmento? (H-01 a H-04 de `00-product-brief.md`)
2. ¿La solución (borrador por IA con revisión humana + panel + repartidor + seguimiento) mejora el día a día del comercio? (H-05 a H-07, H-09, H-10)
3. ¿Aceptan conectar su canal de mensajes en las condiciones reales que podemos ofrecer, incluidos los riesgos? (H-06; depende de D-02/D-03)
4. ¿Pagarían, cuánto y de qué forma, y cierra con nuestro costo? (H-08; D-10)

## 2. Segmento inicial

### 2.1 Definición (PROPOSED)

Restaurantes, rotiserías, pizzerías y comercios gastronómicos **con delivery**, que **ya reciben pedidos por WhatsApp** (o llamada) de forma manual. Mercado inicial: **Tacuarembó, Uruguay** (`PROPOSED`, D-12; **no está confirmado** como lugar del piloto).

Por qué empezar acotado (suposición del equipo): un solo mercado permite visitar a los comercios en persona, ver la operación en hora pico y acompañar el piloto de cerca; y una ciudad chica facilita el boca a boca. No sabemos cuántos comercios del segmento hay en Tacuarembó ni qué proporción reparte: **`OPEN`, se averigua con un relevamiento propio** (ver 4.1), no con una cifra supuesta.

### 2.2 Perfil del comercio piloto ideal (suposición del equipo)

| Criterio | Por qué |
| --- | --- |
| Recibe pedidos por WhatsApp a diario | Sin volumen de mensajes no hay nada que medir |
| Tiene delivery con repartidor(es) identificables | Permite probar asignación, app y seguimiento; depende de Q-01 |
| Quien decide está presente en el local | Decide rápido y puede dar feedback directo |
| Dispuesto a usar Llevi **junto** con su forma actual al principio | Reduce el riesgo: puede volver a lo de siempre si algo falla |
| Acepta un número de WhatsApp conectado con los riesgos explicados (ver 6) | Requisito ético y de viabilidad (D-02) |
| Volumen **moderado** | Un comercio muy grande agrega riesgo operativo para un primer piloto. `OPEN`: qué es "moderado" |

### 2.3 Quiénes no son el segmento inicial

Comercios sin delivery, solo presenciales, cadenas con varias sucursales (lógica avanzada es futuro), y quienes ya usan un sistema integral de pedidos que están conformes con mantener. Marketplaces y plataformas de reparto no son clientes: son alternativas.

## 3. Hipótesis de go-to-market

Todas son suposiciones del equipo.

| ID | Hipótesis | Señal que la confirma | Señal que la refuta |
| --- | --- | --- | --- |
| G-H1 | El comercio de este segmento se identifica con el dolor "pedidos por WhatsApp desordenados" | Lo cuentan sin que se los sugiera; dan ejemplos recientes | Hablan de otro problema (por ejemplo, conseguir clientes) |
| G-H2 | El dueño o encargado es quien decide y paga | Decide en la misma reunión o semana | Depende de un tercero (socio, contador) |
| G-H3 | Prefieren **no cambiar** cómo los contactan los clientes | Rechazan un canal nuevo para el cliente | Están abiertos a otro canal o a un menú online propio |
| G-H4 | La propuesta de "control + seguimiento" pesa más que "ahorrar tiempo" (o al revés) | Lo que mencionan primero y lo que mejor reaccionan al mostrar el prototipo | A definir en entrevistas |
| G-H5 | El boca a boca entre comercios de una ciudad chica sirve como canal de adquisición | Piden referencias a otros comercios; nos presentan a colegas | Se muestran reservados o competitivos entre sí |
| G-H6 | Un piloto gratuito y acotado es suficiente incentivo para entrar | Aceptan sin condiciones extra | Piden garantías o compensaciones que no podemos dar |

## 4. Entrevistas y validación

### 4.1 Antes de construir más

Orden `PROPOSED`:

1. **Relevamiento local:** listar comercios gastronómicos con delivery de Tacuarembó (observación, redes, conocidos) para saber de qué universo hablamos. Sin cifras previas.
2. **Entrevistas de descubrimiento** con dueños o encargados. Suposición del equipo: entre 8 y 10 comercios es un punto de partida razonable; se ajusta si las respuestas dejan de aportar información nueva o si el universo es más chico.
3. **Observación en hora pico** de al menos algunos comercios, con permiso: cómo toman el pedido, cuánto tardan, qué se les pierde.
4. **Prueba con el prototipo visual** (`prototype/`, 100 % mock): sirve para conversar, **no** para afirmar que el producto existe. Decirlo explícitamente en cada demo.
5. **Entrevistas con repartidores** y, si es posible, con algunos clientes finales, para H-04, H-10 y Q-01.

### 4.2 Guía de entrevista (preguntas abiertas, sin sugerir la respuesta)

**Operación actual**
- Contame cómo se toma un pedido hoy, desde que llega el mensaje hasta que sale.
- ¿Por qué canales te llegan los pedidos? ¿Más o menos qué parte por cada uno? (estimación del propio comercio)
- ¿Quién atiende los mensajes? ¿Y en hora pico?
- ¿Cómo coordinás con el repartidor? ¿Son tuyos o externos? ¿Cuántos?
- ¿Qué herramientas usás hoy (libreta, planilla, WhatsApp Business, sistema)?

**Dolor**
- Contame del último pedido que salió mal. ¿Qué pasó? ¿Qué costó?
- ¿Con qué frecuencia te pasa algo parecido? (sin ofrecer rangos)
- ¿Qué hacés cuando un cliente pregunta dónde está su pedido?
- ¿Qué es lo más molesto de tu día de pedidos?

**Reacción a la solución (con prototipo, sin vender)**
- ¿Qué cambiaría en tu día? ¿Qué te preocupa?
- Si un asistente armara el pedido a partir del mensaje y vos lo revisaras, ¿en qué casos no lo usarías?
- ¿Qué pasa con audios, fotos, ubicaciones? ¿Cuánto de tu volumen llega así?
- ¿Cómo te sentirías conectando tu WhatsApp actual a una herramienta externa? (escuchar y registrar; no tranquilizar con promesas que no podemos cumplir)

**Dinero (sin anclar con precios nuestros)**
- ¿Hoy pagás por alguna herramienta o comisión? ¿Cuánto y cómo?
- ¿Cómo preferirías pagar algo así: fijo por mes, por pedido, otra forma?
- ¿A partir de qué valor dirías "no, es caro"? ¿Y "tan barato que dudo"?

### 4.3 Reglas de las entrevistas

- Escuchar más de lo que se habla; no vender durante el descubrimiento.
- No prometer funcionalidades ni fechas.
- No prometer compatibilidad con ningún tipo de cuenta de WhatsApp.
- Pedir permiso antes de grabar, anotar o fotografiar. No guardar datos personales de clientes finales del comercio.
- Registrar cada entrevista con la misma plantilla (quién, rol, volumen aproximado dicho por ellos, dolor principal, citas textuales, objeciones, interés en piloto sí/no/condicionado). Los resultados se resumen en un documento aparte, sin inventar estadísticas con muestras chicas.

### 4.4 Cuándo la validación es suficiente para pasar al piloto

Ver criterios en `10-roadmap.md` (puerta de entrada al piloto). Ejemplo de condiciones `PROPOSED`: al menos 2 o 3 comercios con dolor confirmado y dispuestos a probar; el proveedor de WhatsApp validado para el flujo; el consentimiento informado de los riesgos; y el piloto autorizado por el fundador.

## 5. Oferta para el piloto

Todo `PROPOSED` y `OPEN` hasta que el fundador decida (D-10, Q-02).

| Elemento | Propuesta |
| --- | --- |
| Tamaño | Suposición del equipo: arrancar con **1 comercio de confianza** y sumar 1 o 2 más si el primero sale bien. `OPEN`: Q-02 |
| Alcance | El MVP de `01-scope-mvp.md`; nada más. Se dice claramente qué **no** hace |
| Costo para el comercio | `OPEN`. Propuesta: sin costo durante el piloto acotado y sin permanencia, **sin comprometer precios futuros** hasta conocer el costo real por pedido (RNF-23) |
| Qué pedimos a cambio | Usarlo en pedidos reales, sesiones breves de feedback, permiso para medir (ver 7) y aviso honesto cuando algo falla |
| Acompañamiento | Configuración inicial con el equipo presente, canal directo para incidencias, y plan de vuelta a la operación manual |
| Garantías | **Ninguna de disponibilidad.** Se explica que es una prueba: si Llevi falla, el comercio sigue trabajando como siempre |
| Riesgo del comercio | Explicado por escrito antes de conectar (ver sección 6) |
| Datos | Qué se guarda, quién lo ve y qué hace la IA con los mensajes (RNF-15, RNF-16). Plazo de retención: `OPEN` |
| Cierre del piloto | Fecha o criterio de revisión acordado de antemano; se decide con el comercio si sigue, se pausa o se corta |

Preguntas de oferta aún sin respuesta: ¿Llevi provee los repartidores o el comercio? (Q-01); ¿quién escanea el QR de WhatsApp? (Q-05); ¿el repartidor necesita teléfono propio con datos? (Q-02/RNF-05).

## 6. Honestidad sobre WhatsApp (regla de posicionamiento)

`CONFIRMED` en `CLAUDE.md`: **no se promete en copy, README ni UI compatibilidad con "cualquier WhatsApp"**. Y **Evolution API** no se promete a clientes hasta validar estabilidad, riesgos de cuenta y viabilidad comercial (D-02); **Meta Coexistence**: elegibilidad sin verificar (D-03).

Consecuencias `PROPOSED` para el piloto:

- Antes de conectar, se explica por escrito qué vía de conexión se usa, qué riesgos tiene (por ejemplo, posible restricción o bloqueo de la cuenta si es una vía no oficial) y cómo se revierte.
- Preferir, mientras la vía no esté validada, un número de WhatsApp que el comercio pueda arriesgar (secundario o dedicado a pedidos), o confirmar con el comercio que acepta el riesgo sobre su número principal. Decisión del fundador: `OPEN`.
- No se afirma "funciona con tu WhatsApp" sin haberlo verificado **con ese comercio**.

## 7. Mensajes de posicionamiento

### 7.1 Qué sí

Mensajes a probar (copy en español rioplatense; `PROPOSED`, provisional como todo el copy de marca, D-11b). Cada uno es una **hipótesis de mensaje**, no un texto aprobado.

| Para | Mensaje | Notas |
| --- | --- | --- |
| Marca (provisto por el fundador) | **Menos complicaciones. Más control. Mejores entregas.** | Copy final provisional |
| Dueño/encargado | "Tus pedidos, ordenados en un solo lugar. Vos revisás, vos confirmás." | Refuerza revisión humana |
| Dueño/encargado | "Dejá de copiar pedidos a mano: Llevi te arma un borrador y vos lo revisás." | No promete exactitud; promete borrador |
| Operación | "Sabé en todo momento qué pedido está pendiente, en preparación o en la calle." | Control |
| Entrega | "Tu cliente sigue su pedido con un enlace, sin instalar nada." | Solo si seguimiento validado |
| Diferenciación | "No somos un marketplace: tus clientes siguen siendo tuyos." | `CONFIRMED` (D-01) |
| Piloto | "Estamos probando Llevi con comercios de Tacuarembó. Lo configuramos con vos y lo usás a la par de como trabajás hoy." | Solo si Tacuarembó se confirma (D-12) |

### 7.2 Qué no (frases a evitar)

| No decir | Por qué |
| --- | --- |
| "Funciona con cualquier WhatsApp" / "con tu WhatsApp de siempre, sin riesgo" | Contradice `CLAUDE.md`; no está validado (D-02/D-03) |
| "Conectá tu número en un minuto" | No sabemos el alta real; incluye riesgos |
| "La IA toma tus pedidos" / "automatizá tu atención" | La IA no confirma ni atiende (D-04); sugiere autonomía que no existe |
| "Pedidos sin errores" | No hay evidencia; hay revisión humana |
| "Seguimiento en tiempo real con mapa" (como promesa general) | Depende del GPS validado (D-08) |
| "Entregas más rápidas" / "ahorrá X %" | Sin datos; solo tras medir en piloto |
| "Reemplaza a [plataforma/POS]" | No investigamos alternativas; no es el alcance |
| Cualquier precio o "gratis para siempre" | Sin decisión de modelo de negocio (D-10) |
| Cualquier cifra de mercado propia sin fuente | No hay datos |

Regla: **todo mensaje de ventas debe poder respaldarse con una prueba funcional ya realizada** o decir "estamos probando".

## 8. Canales de adquisición (PROPOSED, suposición del equipo)

- Contacto directo y en persona con comercios de la zona (la primera etapa; sin costo de publicidad).
- Referencias de los comercios piloto.
- Demo con prototipo visual dejando claro que es una maqueta.

Canales pagos, redes sociales y alianzas con cámaras o asociaciones de comercio: `OPEN`, **no se evalúan** hasta tener evidencia del piloto.

## 9. Métricas de validación del piloto

### 9.1 Principio

Se mide **contra una línea de base** tomada antes de empezar (observación o conteo del propio comercio durante unos días). Los **umbrales son suposiciones** `PROPOSED`: hay que acordarlos con el fundador **antes** de empezar para evitar justificar resultados a posteriori. Muestras chicas: mirar casos y citas, no solo promedios.

### 9.2 Métricas

| Dimensión | Métrica | Cómo se obtiene | Umbral |
| --- | --- | --- | --- |
| Adopción | % de pedidos del comercio que se gestionan en Llevi sobre el total (según el propio comercio) | Conteo semanal contra la línea de base | `OPEN` (acordar) |
| Adopción | Días con uso real por semana; el comercio sigue usándolo en las semanas 3 y 4 | Registros de uso | `OPEN` |
| Eficiencia | Tiempo desde mensaje recibido hasta pedido confirmado | Eventos del historial (RF-22) | Comparar contra la línea de base |
| Calidad de IA | % de borradores confirmados sin cambios, con cambios menores y descartados; tipos de error | Historial de edición del borrador | `OPEN` (AC-08.4) |
| Calidad de IA | Casos con datos inventados por la IA | Revisión manual de casos | Meta: 0 sin marcar como faltante |
| Control | Pedidos perdidos o duplicados reportados por el comercio | Reporte del comercio + registros | Meta: ninguno por causa de Llevi |
| Seguridad | Pedidos confirmados sin acción humana | Auditoría del historial | Meta: **0** (D-04) |
| Entrega | % de entregas completadas desde la app sin intervención del equipo | Eventos de entrega | `OPEN` |
| Entrega | % de entregas con ubicación válida (si D-08 se valida) | Registro de ubicación | `OPEN` |
| Cliente | % de pedidos cuyo enlace de seguimiento se abre; consultas "¿dónde está?" al comercio, antes y después | Registro de accesos + relato del comercio | `OPEN` |
| Confiabilidad | Desconexiones del canal; mensajes no recibidos o duplicados; fallas de IA | Registros (RNF-26) | `OPEN` |
| Costo | Costo variable por pedido (IA, mensajería, mapas) | RNF-23 | Debe poder compararse con una disposición a pagar |
| Valor percibido | Respuesta a "¿lo extrañarías si te lo sacamos?" y comentario libre | Entrevista final | Cualitativa |
| Negocio | Disposición a pagar y forma preferida | Entrevista de cierre | Se compara con el costo |

### 9.3 Señales de alerta (detener o replantear)

- El comercio vuelve al método anterior de forma sostenida.
- Cuenta bloqueada o restringida atribuible a la integración (se pausa y se evalúa D-02).
- Un pedido confirmado sin acción humana o un mensaje de un comercio visible para otro (incidente de seguridad: se pausa el piloto).
- El costo por pedido es incompatible con cualquier forma de cobro que el comercio considera razonable.

## 10. Riesgos de go-to-market

| Riesgo | Mitigación `PROPOSED` |
| --- | --- |
| Riesgo de cuenta de WhatsApp (vía no oficial) | Consentimiento informado, número prescindible, plan de retorno (sección 6); documentado en `05` |
| El dolor no es tan fuerte como suponemos | Entrevistas antes de ampliar el producto |
| Un solo comercio piloto no representa al segmento | Sumar 1 o 2 más si el primero funciona; no extrapolar |
| Mercado chico (Tacuarembó) | `OPEN`: dimensionarlo en el relevamiento; definir si el aprendizaje se transfiere a otras ciudades |
| Los repartidores no adoptan la app o el GPS | Probar en dispositivos reales antes del piloto (D-08) |
| Se promete de más | Regla de la sección 7.2 |

## 11. Preguntas abiertas de este documento

1. ¿Tacuarembó queda confirmado como lugar del piloto? (D-12)
2. ¿Cuántos comercios y repartidores? (Q-02) ¿Hay algún comercio ya comprometido?
3. ¿El fundador tiene contactos directos o un comercio de confianza para el primer piloto?
4. ¿Piloto gratuito? ¿Con qué condiciones? (D-10)
5. ¿Qué número de WhatsApp se usa en el piloto (principal, secundario, dedicado)?
6. ¿Quién del equipo hace las entrevistas y el acompañamiento?
7. ¿Qué alternativas usan hoy los comercios (investigar localmente)?
8. ¿Hace falta algún consentimiento o acuerdo escrito con el comercio y los repartidores? (RNF-15; asesoramiento legal `VALIDATION_PENDING`)
