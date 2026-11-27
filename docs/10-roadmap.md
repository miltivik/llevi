# 10 — Roadmap

> Versión 0.1 · todo **PROPOSED**. **Sin fechas**: dependen de decisiones abiertas (tamaño del piloto, cuentas y credenciales de prueba, proveedor de IA y de WhatsApp) y de cuántas personas trabajan. Las fases se ordenan por **aprendizaje y riesgo**, no por calendario. El roadmap no cambia el alcance: ver `01-scope-mvp.md`.
>
> **Etiquetas:** `CONFIRMED` · `PROPOSED` · `VALIDATION_PENDING` · `OPEN`.

## 1. Principios

1. **Primero lo que más riesgo tiene.** Lo que podría invalidar el producto (WhatsApp, calidad de IA, GPS, disposición a pagar) se prueba antes de construir lo que depende de ello.
2. **Verticales delgadas.** Cada paso entrega un tramo completo y verificable del flujo, no capas sueltas.
3. **Nada se declara funcionando sin prueba** con servicios reales o con simulación **identificada como tal**.
4. **Pasar de fase es una decisión del fundador**, con criterios verificables (sección 4). Un criterio sin cumplir se registra, no se ignora.
5. El MVP se mantiene chico: lo que no resuelve el problema principal espera.

## 2. Fases

### Fase 0 — Fundamentos (en curso)

**Objetivo:** tener claro qué se construye y qué se sabe.

- Documentación base: brief, alcance, flujos, arquitectura, integraciones, go-to-market, roadmap.
- Aprobación del alcance por el fundador (gate **G-1**).
- Relevamiento local y entrevistas de descubrimiento (`07-go-to-market.md`), en paralelo.
- Decisión sobre cuentas y credenciales de prueba (gate **G-2**) y proveedor de WhatsApp para el prototipo (gate **G-3**).

**No incluye:** código de aplicación ni carpetas de código.

### Fase 1 — Pruebas de riesgo y base técnica

**Objetivo:** responder con evidencia las preguntas que pueden cambiar el producto, y dejar el proyecto corriendo en local.

| Tema | Qué se prueba | Decisión que cierra |
| --- | --- | --- |
| WhatsApp | Recepción real de mensajes (texto, y luego audio y ubicación) con el proveedor candidato; estabilidad, desconexión, riesgo de cuenta | D-02, D-03 |
| IA | Calidad de borradores con mensajes en español rioplatense (casos de prueba definidos); costo por pedido | Q-03, AC-08.4, RNF-23 |
| GPS | Ubicación en segundo plano en dispositivos Android/iOS reales | D-08 |
| Mapas | Evaluación mínima si el GPS se valida | D-09 |
| Base técnica | Estructura del repositorio, migraciones, aislamiento por comercio verificado, integración continua | D-05 |

**Entregable:** informe corto por prueba (qué se hizo, con qué, qué resultó, qué no se pudo verificar) y las decisiones correspondientes propuestas al fundador.

### Fase 2 — MVP funcional en entorno de pruebas

**Objetivo:** el escenario end-to-end de 12 pasos (`01-scope-mvp.md`, 6.2) funcionando con servicios reales en un entorno de pruebas y datos de prueba.

Construcción por verticales (el desglose exacto lo define el líder de ingeniería; esta es una guía `PROPOSED`):

1. **Comercio y acceso:** alta, usuarios, roles, aislamiento (RF-01 a RF-03).
2. **Mensajes:** recepción idempotente, guardado y bandeja (RF-04 a RF-07, RF-24).
3. **Borrador y revisión:** IA, respaldo manual, confirmación humana, historial (RF-08 a RF-11, RF-22).
4. **Pedidos y estados:** panel en tiempo real, transiciones (RF-12 a RF-14).
5. **Entrega:** repartidores, asignación, app móvil, estados (RF-15 a RF-18).
6. **Seguimiento:** enlace privado, página del cliente y, si D-08 se validó, ubicación (RF-19 a RF-21).

Después: pruebas de fallos (IA caída, WhatsApp desconectado, GPS sin señal, mensaje duplicado, usuario de otro comercio, token inválido), seguridad y privacidad (`09`, `14`), y guía de operación para el piloto.

### Fase 3 — Piloto cerrado

**Objetivo:** probar con 1 a pocos comercios reales (tamaño: `OPEN`, Q-02) si Llevi aporta valor medible y a qué costo.

- Configuración con el equipo presente; consentimiento informado de riesgos (RNF-17).
- Línea de base previa y medición semanal (`07-go-to-market.md`, sección 9).
- Plan de vuelta a lo manual si algo falla.
- Corrección de fallas, **no** funcionalidades nuevas, durante el piloto (salvo bloqueantes).

**Resultado:** informe de piloto y recomendación (seguir, ajustar, ampliar o frenar).

### Fase 4 — Post-piloto (condicional)

Se decide con los resultados. Es una **lista de candidatos, no un compromiso**:

| Candidato | Se considera si el piloto muestra… |
| --- | --- |
| Responder desde la bandeja de Llevi (RF-25), enviar el enlace desde Llevi (RF-30) | Que alternar entre apps es una fricción importante y el canal es estable |
| Audio (RF-26) y ubicación del cliente (RF-27) | Que una parte significativa de los pedidos llega así |
| Menú simple (RF-28) | Que el borrador mejora de forma clara con menú |
| Reasignación y carga por repartidor (RF-29), push (RF-31), ETA (RF-32) | Dolor operativo concreto y las pruebas previas lo permiten |
| Más comercios y ciudades | Valor demostrado, costo por pedido claro y un canal de WhatsApp validado para cuentas ajenas |
| Modelo de cobro (suscripción y/o por pedido, D-10) | Disposición a pagar medida y costo conocido |
| Proveedor oficial de WhatsApp (por ejemplo, Meta Cloud API/Coexistence) si el prototipo usó otra vía | Riesgo de cuenta inaceptable o elegibilidad confirmada |
| Sucursales múltiples, pagos, reportes simples | Pedido repetido de los comercios con justificación ligada al problema principal |

### Más adelante (sin compromiso)

Todo lo listado como **futuro** en `01-scope-mvp.md` (2.3): marketplace, pagos complejos, facturación, fidelización, promociones, optimización de rutas, IA autónoma, predicción de demanda, analítica compleja, app nativa para clientes, red abierta de repartidores. Solo se reabren con una justificación y una decisión registrada en `08`.

## 3. Qué puede esperar

Explícitamente **no bloquea** el piloto (`PROPOSED`):

- Todo lo marcado como **secundario (S)** en `01-scope-mvp.md`.
- Notificaciones push, ETA, reasignación avanzada.
- Panel de métricas o reportes: en el piloto las métricas se obtienen del historial y de consultas manuales.
- Ajustes avanzados de comercio (horarios, zonas de reparto, tarifas).
- Pulido visual más allá de la legibilidad y los tokens de `design/` (la identidad es provisional, D-11b).
- Facturación y cobro a comercios.

Lo que **no puede** esperar: aislamiento entre comercios, validación de webhooks, revisión humana obligatoria, idempotencia, detención del GPS al terminar y datos mínimos en el seguimiento.

## 4. Criterios para pasar de una fase a otra

Cada criterio es verificable. Los marcados `OPEN` necesitan un umbral del fundador.

### Fase 0 → Fase 1

- [ ] Fundador aprueba `01-scope-mvp.md` y el catálogo de estados (gate G-1) y registra la decisión en `08`.
- [ ] Respuesta a las preguntas que condicionan las pruebas: cuenta/credenciales de prueba (G-2), proveedor de IA candidato (Q-03) y número de prueba de WhatsApp.
- [ ] Proveedor de WhatsApp para el prototipo elegido (G-3), con riesgos documentados en `05`.
- [ ] Entrevistas de descubrimiento iniciadas (no necesitan estar terminadas).

### Fase 1 → Fase 2

- [ ] Prueba de recepción de WhatsApp realizada con el proveedor candidato y resultado registrado (funciona, funciona con limitaciones o no sirve), con servicios reales y no simulados.
- [ ] Calidad de IA medida con un conjunto de casos en español rioplatense; umbral de aceptación acordado y resultado registrado.
- [ ] Prueba de GPS en dispositivo real: decisión explícita de incluir o excluir RF-21 del MVP.
- [ ] Proyecto corre en local con la estructura aprobada; aislamiento por comercio verificado con una prueba que falla si se rompe.
- [ ] Ninguna decisión pendiente impide construir la primera vertical (si Q-01 sigue abierta, se asume el caso más simple y se registra).

### Fase 2 → Fase 3 (puerta de entrada al piloto)

- [ ] Escenario end-to-end de 12 pasos ejecutado con servicios reales y registrado paso a paso (o desvíos aceptados explícitamente por el fundador).
- [ ] Criterios de aceptación esenciales de `01-scope-mvp.md` (sección 6.1) cumplidos; pruebas negativas aprobadas (duplicado, token inválido, otro comercio, confirmación sin acción humana imposible).
- [ ] Pruebas de fallo realizadas (IA, WhatsApp, GPS) y degradación manual verificada.
- [ ] Revisión de seguridad y privacidad hecha (`09`, `14`); retención de datos definida (RNF-15); condiciones del proveedor de IA conocidas (RNF-16).
- [ ] Al menos 1 comercio dispuesto y con consentimiento informado del riesgo de WhatsApp (RNF-17); línea de base tomada.
- [ ] Plan de vuelta a lo manual y canal de incidencias definidos.
- [ ] Fundador autoriza el piloto, el lugar (D-12) y el tamaño (Q-02).

### Fase 3 → Fase 4

- [ ] Piloto corrido durante el período acordado de antemano.
- [ ] Informe con las métricas de `07-go-to-market.md` (sección 9) contra los umbrales acordados, incluidos los incidentes.
- [ ] Cero incidentes graves sin resolver (pedido confirmado sin acción humana, mezcla de datos entre comercios, fuga de datos privados en el seguimiento).
- [ ] Costo variable por pedido medido y comparado con la disposición a pagar relevada.
- [ ] El comercio, entrevistado, dice si seguiría y en qué condiciones.
- [ ] Decisión del fundador: seguir, ajustar, ampliar o frenar, registrada en `08`.

## 5. Riesgos que pueden mover el roadmap

| Riesgo | Efecto | Mitigación |
| --- | --- | --- |
| La vía de WhatsApp no resulta estable o segura para cuentas de comercios | Fase 1 no cierra; hay que cambiar de proveedor o limitar el piloto | Probar temprano; número de prueba; alternativa oficial en evaluación (D-03) |
| La IA no alcanza calidad útil | El borrador no ahorra tiempo | Respaldo manual siempre disponible; medir antes de comprometer |
| GPS en segundo plano inestable | RF-21 queda fuera | Diseño con seguimiento por estados como base |
| Faltan credenciales y servicios de prueba (G-2) | Solo se puede verificar con simulación | Declarar qué se verificó con qué; no afirmar el MVP completo |
| Pocos comercios dispuestos | Piloto retrasado | Entrevistas desde ya; relevamiento local |
| Alcance que crece | Retrasos | Regla de justificación y registro en `08` |

## 6. Preguntas abiertas

1. ¿Cuántas personas y cuántas horas por semana hay para el proyecto? (sin esto no hay forma honesta de estimar tiempos)
2. ¿Hay una fecha o evento externo que condicione el piloto?
3. ¿Qué duración tiene el piloto y qué umbrales de éxito se aceptan? (`07`, sección 9)
4. ¿Se acepta Postgres/Redis locales como entorno de pruebas hasta tener Supabase? (Q-08)
