# 08 — Decisiones y preguntas abiertas

> Versión 0.2 · consolidado por el líder tras la Fase 1. Registro único de decisiones. El detalle (contexto, alternativas, motivo, impacto, riesgos) vive en el documento fuente de cada fila; acá solo se registra el estado.

**Estados** (equivalencias entre documentos): `CONFIRMED` = Confirmada (la tomó el usuario) · `PROPOSED` = Propuesta (recomendación del equipo, sin aprobar) · `VALIDATION_PENDING` = Pendiente de validación (requiere prueba técnica o comercial) · `OPEN` = falta información o decisión · `REJECTED` = descartada.

**Solo lo `CONFIRMED` es requisito.** Ninguna propuesta de los agentes es una decisión tuya hasta que la apruebes. Los agentes de la Fase 1 no confirmaron nada.

## 1. Confirmadas

| ID | Decisión | Fuente |
| --- | --- | --- |
| D-01 | Llevi es gestión de pedidos y entregas, no un marketplace | usuario |
| D-04 | La IA propone; **una persona revisa y confirma**. Nunca confirma pedidos en el MVP | usuario |
| D-07 | Pedido y entrega tienen ciclos de vida **separados** (la lista concreta de estados sigue propuesta: D-07b) | usuario |
| D-11a | Mascota nutria, personalidad equilibrada, concepto 3D con hoodie; se prefirió el primer concepto visual | usuario |
| D-13 | El comercio puede trabajar **desde WhatsApp y desde la bandeja de Llevi**. *No implica* que el MVP permita responder desde la bandeja (ver Q-06) | usuario (megaprompt) |
| D-14 | El cliente sigue su pedido por un **enlace web privado**, sin instalar app | usuario (megaprompt) |

## 2. Heredadas de v0.1 (siguen abiertas)

| ID | Decisión | Estado | Notas |
| --- | --- | --- | --- |
| D-02 | Evolution API con WhatsApp normal | `VALIDATION_PENDING` — candidata prioritaria del prototipo | Funcionó en uso previo del fundador. La Fase 1 sumó riesgos documentados: no es canal soportado por WhatsApp, riesgo de bloqueo de la cuenta **del comercio**, webhooks sin firma HMAC, reintentos solo en memoria. Ver `05` §4.1 |
| D-03 | Meta Cloud API / Coexistence | `VALIDATION_PENDING` | Única vía con soporte contractual. Para operar muchos comercios hay que ser Tech Provider. Elegibilidad de Coexistence en Uruguay y tarifa **no verificadas**. Ver `05` §4.2 |
| D-05 | Stack: Next.js, Expo, Supabase | `PROPOSED` | El arquitecto no encontró motivo técnico para cambiarlo. Ver `03` |
| D-06 | Mensajes originales en PostgreSQL; Redis/BullMQ agrupa y programa | `PROPOSED` (provisional) | Refinado en ARQ-07 e INT-05…09. Verificado localmente con proveedores simulados |
| D-07b | Listas concretas de estados y transiciones | `PROPOSED` | Base común: lista del megaprompt. Transiciones por rol en `02` (TO-xx, TD-xx). Ver L-01 |
| D-08 | GPS en segundo plano del repartidor | `VALIDATION_PENDING` | Solo verificable en dispositivo real. En Expo requiere development build y revisión de Google Play |
| D-09 | Proveedor de mapas | `VALIDATION_PENDING` | Detrás de una interfaz `MapsProvider` (ARQ-18) |
| D-10 | Modelo de negocio | `OPEN` — hipótesis de Claude, **no decidida** | Suscripción y/o costo por pedido. Sin precios ni datos |
| D-11b | Nombre "Llevi", paleta y tipografía | provisional | Paleta de la hoja de branding. UX midió contrastes: ver UX-13 |
| D-12 | Tacuarembó como mercado inicial/piloto | `PROPOSED` | No confirmado |

## 3. Propuestas de la Fase 1 (todas `PROPOSED` salvo que se indique)

### Producto (PM) — `docs/01`, `00`, `07`, `10`
| ID | Propuesta |
| --- | --- |
| P-01 | Estados: `rejected` = descartar **antes** de confirmar; `cancelled` = anular **después** (ver L-01) |
| P-02 | Repartidores propios: la asignación equivale a `accepted`; `offered` queda fuera hasta que haya repartidores de Llevi (Q-01) |
| P-03 | Datos esenciales para confirmar: ver UX-04 (versión de UX, más completa) |
| P-04 | El enlace de seguimiento se comparte por `wa.me` precargado, sin API saliente |
| P-05 | Si Q-06 no se resuelve, el MVP **solo recibe**; el comercio responde desde su WhatsApp |
| P-06 | Un comercio = un local; retiro sin entrega asociada |
| P-07 | Roles: administrador/a, operador/a, repartidor/a |
| P-08 | GPS (RF-21) condicionado a D-08: si no se valida, el MVP sale con seguimiento por estados |
| P-09 | Piloto: 1 comercio de confianza, luego 1–2 más; gratuito y sin permanencia; sin comprometer precios |
| P-10 | Consentimiento informado de riesgos de WhatsApp antes de conectar; preferir número prescindible mientras la vía no esté validada |
| P-11 | Zona horaria `America/Montevideo`, pesos uruguayos, pago solo informativo (Q-07) |

### UX — `docs/02`, `11`, `design/`
| ID | Propuesta |
| --- | --- |
| UX-01 | Catálogo de estados, matrices de transición y rol por transición (`02`) |
| UX-02 | Brecha: falta un estado terminal de entrega cancelada antes del retiro. Opciones: `cancelled` en entrega, o `failed` con `failure_reason=order_cancelled` |
| UX-03 | `assignment_mode` = `direct` \| `offer` por comercio (según Q-01) |
| UX-04 | Esenciales para confirmar: ≥1 ítem, modalidad, dirección o ubicación (si es envío), forma de pago informativa, teléfono del canal |
| UX-05 | Campos dudosos de la IA que sean esenciales exigen "Revisado" explícito; mensajes nuevos proponen cambios y nunca pisan lo editado |
| UX-06 | Enlace de seguimiento por `wa.me` + copiar (= P-04) |
| UX-07 | Ubicación: captura desde `accepted` hasta el fin; el cliente la ve solo en `picked_up`/`in_transit`, con precisión reducida (`VALIDATION_PENDING`, D-08) |
| UX-08 | Seguimiento: información mínima y mensaje único para enlace inválido |
| UX-09 | Navegación del repartidor con la app de mapas del teléfono, sin ruta embebida |
| UX-10 | Cola local offline del repartidor; "Deshacer 5 s"; "mantener presionado" en pasos irreversibles |
| UX-11 | El cliente no ejecuta acciones en el MVP |
| UX-12 | `owner` configura, `staff` opera |
| UX-13 | Objetivo WCAG 2.2 AA. El lima solo como relleno con texto verde (1,73:1 sobre blanco); salvia no sirve para texto chico. Los semánticos (éxito/aviso/peligro) son derivados, no vienen del branding |
| UX-14 | El panel pide `allowed_actions` al servidor en vez de duplicar la matriz de transiciones |

### Arquitectura — `docs/03`, `12`, `13`
| ID | Propuesta |
| --- | --- |
| ARQ-01 | Backend de negocio: servicio Node propio con dos procesos (HTTP + worker BullMQ). Edge Functions no sirven para workers largos |
| ARQ-02 | Monolito modular en monorepo pnpm; una app Next.js con dos hostnames (`app.*`, `t.*`) |
| ARQ-03 | Mutaciones siempre por el API; lecturas y Realtime de owner/staff directo a Supabase bajo RLS; repartidor y cliente solo por API con DTOs reducidos |
| ARQ-04 | Multi-tenant en base compartida con `merchant_id` y RLS forzada; `merchant_id` se deriva del principal; la clave secreta solo en workers; CI con suite de dos comercios |
| ARQ-05 / 05b | Supabase Auth para owner/staff/driver; token de seguimiento de 256 bits, guardado como hash, rotable, revocable, con expiración |
| ARQ-06 | Realtime privado para panel y repartidor; el cliente usa polling de 10–15 s |
| ARQ-07 | Bandeja de entrada transaccional en PostgreSQL; debounce con deduplicación de BullMQ; jobs con solo `conversation_id`; tope de espera y reconciliador |
| ARQ-08 | Interfaz `MessagingProvider` con adaptadores `evolution`, `meta_cloud`, `fake` (= INT-01) |
| ARQ-09 | Webhook: verificar, INSERT idempotente, encolar, responder 200 |
| ARQ-10 | Audios/adjuntos en bucket privado con URLs firmadas cortas |
| ARQ-11 | Máquinas de estados en `packages/domain`, aplicadas en transacción única |
| ARQ-12 | Ubicación solo con entrega activa; el servidor rechaza puntos fuera de ventana |
| ARQ-13 | Interfaz `AiProvider` con salida validada por esquema |
| ARQ-14 | Observabilidad: logs JSON sin datos personales, ids de correlación, alertas |
| ARQ-15 | Entornos; toda simulación rotulada como tal |
| ARQ-19 | Renombrar variables a `SUPABASE_PUBLISHABLE_KEY` / `SUPABASE_SECRET_KEY` (Supabase deprecia `anon`/`service_role` a inicios de 2027). **Pendiente de aplicar a `.env.example` tras G-1** |

### Integraciones y IA — `docs/05`
| ID | Propuesta |
| --- | --- |
| INT-02 | Prototipo con Evolution, número de prueba **dedicado**, versión fijada y datos sintéticos |
| INT-03 | Camino oficial en paralelo (Cloud API vía Tech Provider o BSP; Coexistence si es elegible en Uruguay) |
| INT-04 | No ofrecer Evolution a comercios reales sin consentimiento informado (= P-10) |
| INT-05/06/09 | Receptor de webhooks que autentica, persiste crudo idempotente y responde 200; PostgreSQL manda también para lotes; Redis con `noeviction` y AOF; Evolution con JWT + token de ruta opaco + reconciliación |
| INT-07 | Agrupación: ventana `W`=10 s, tope `M`=45 s, lease 2 min (a tunear con datos reales) |
| INT-08 | Identidad de contacto con `provider_user_id` y **teléfono opcional** (BSUID/LID) |
| INT-10/11/12 | Puertos de transcripción y extracción intercambiables; esquema `order_extraction.v1` con verificador determinista; la base impone `confirmed_by` humano |
| INT-13 | Retención y privacidad (valores iniciales a validar con asesoría legal) |
| INT-14 | MVP solo recibe, con envío asistido por `wa.me` (= P-05) |
| INT-15 | Imágenes: se guardan y se muestran, no se interpretan |

## 4. Divergencias resueltas por el líder

| ID | Divergencia | Resolución |
| --- | --- | --- |
| L-01 | `03`/`12` permitían `draft`/`awaiting_review → cancelled`; PM y UX usan `rejected` antes de confirmar | Se adopta **P-01/UX-01**. Se corrigieron `03` y `12`. Sigue `PROPOSED` |
| L-02 | Nombre de la interfaz de proveedor (`WhatsAppProvider` en `05`, `MessagingProvider` en `03`) | Lo fija el arquitecto: `MessagingProvider` |
| L-03 | `02` tenía el borrador de estados en español | Reemplazado por la lista base en inglés (C-1 de `15`) |
| L-04 | Reglas de `CLAUDE.md` sobre estados | `CLAUDE.md` apunta a `02` y `08`; la lista sigue siendo propuesta |

## 5. Preguntas abiertas (las que necesitan tu decisión)

| ID | Pregunta | Condiciona |
| --- | --- | --- |
| Q-01 | ¿Los repartidores son del comercio (asignación directa) o de Llevi (con oferta)? | `offered`/`accepted`, app del repartidor |
| Q-02 | ¿Cuántos comercios y repartidores en el primer piloto? ¿Hay un comercio ya comprometido? | Dimensionamiento, costes |
| Q-03 | ¿Proveedor de IA y de transcripción? Debe permitir no entrenar con los datos y ser aceptable para datos personales | `05`, privacidad, costes |
| Q-04 | ¿Dónde se aloja el worker y el hosting? (ARQ-16: opciones de ≈US$0 a ≈US$80/mes) | `13` |
| Q-05 | ¿Quién escanea el QR de WhatsApp del comercio piloto y con qué número (principal, secundario, dedicado)? | Onboarding, riesgo de cuenta |
| Q-06 | ¿El MVP permite **responder por WhatsApp desde la bandeja**? (3 opciones en `05` §12) | Alcance, riesgo de cuenta, entrega del enlace |
| Q-07 | ¿Moneda, formas de pago informativas y zona horaria? | Modelo de datos |
| Q-08 | ¿Se acepta Postgres/Redis locales como entorno de pruebas hasta tener Supabase? | G-2 |
| Q-09 | ¿Hay menú/catálogo de productos en el MVP o la IA trabaja con texto libre? | Alcance, modelo de datos |
| Q-10 | ¿Vencimiento del enlace de seguimiento? ¿Retención de audios y de ubicación? | Privacidad |
| Q-11 | ¿El repartidor ve el teléfono del cliente? ¿Qué parte de la dirección ve el seguimiento público? | Seguridad |
| Q-12 | ¿Se acepta el riesgo de cuenta de Evolution en el prototipo? ¿Se inicia ya el trámite de Tech Provider? | G-3 |
| Q-13 | ¿Android, iOS o ambos para repartidores? ¿Método de acceso (correo/clave o enlace mágico)? | App móvil |
| Q-14 | ¿Se saltea `preparing` (`confirmed → ready`)? ¿Costo de envío y hora pedida entran en el pedido? | Estados, modelo |
| Q-15 | ¿Asesoría legal sobre la Ley 18.331 (datos personales, transferencia internacional)? No es una conclusión jurídica del equipo | ARQ-17, hosting, IA |
| Q-16 | ¿Cuántas personas y horas por semana tiene el proyecto? | Roadmap (sin esto no se estiman tiempos) |

## 6. Gates de aprobación

| Gate | Qué se aprueba | Desbloquea |
| --- | --- | --- |
| **G-1** | Alcance (`01`) y catálogo de estados | Crear `apps/`, `packages/`, `infra/` (Fase 3) |
| **G-2** | Cuentas y credenciales de prueba (Supabase o Postgres local, número de WhatsApp, IA) | Verificar con servicios reales |
| **G-3** | Proveedor de WhatsApp para el prototipo | `05` → implementación |
