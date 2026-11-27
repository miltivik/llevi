# Tokens visuales

> Versión 0.2. Fuente de la paleta: `design/references/mascot/branding-sheet-v1.webp`. Los hex de marca se volvieron a muestrear de la hoja (diferencias de 1 unidad por compresión) y **no cambian**. Todo lo que no sea de marca está etiquetado `PROPOSED` y es derivado, no viene de una referencia visual aprobada.
>
> Equivalente utilizable: [`tokens.css`](tokens.css) (variables CSS; es referencia para el futuro frontend, no código de aplicación).

Etiquetas: `CONFIRMED` (lo confirmó el usuario) · `PROPOSED` (propuesta del equipo) · `VALIDATION_PENDING` · `OPEN`.

## 1. Marca (provisional: D-11b)

| Token | Valor | Uso | Estado |
| --- | --- | --- | --- |
| `color.green` | `#133326` | Verde profundo: marca, barras, texto principal, texto sobre lima | provisional (paleta de la hoja de branding) |
| `color.lime` | `#AAD422` | Lima: acción principal, acentos, progreso | provisional |
| `color.cream` | `#FEE8CB` | Crema: superficies cálidas, fondos de ilustración | provisional |
| `color.sage` | `#5A8763` | Salvia: secundario, íconos, decoración | provisional |
| `font.primary` | Plus Jakarta Sans | Tipografía de interfaz (alternativa: Inter) | provisional (propuesta; el wordmark es una redondeada pesada) |

Reemplaza a la paleta inicial (`#153C38`, `#C6F36B`, `#F5F3EC`, `#F28B72`), que ya no se usa.

### Reglas de uso de la marca por accesibilidad (medidas, ver §8)

- **Lima** (`#AAD422`) **nunca** como color de texto ni de ícono sobre fondo claro (1,73:1 sobre blanco). Solo como relleno con texto verde profundo encima (7,95:1).
- **Salvia** (`#5A8763`) no alcanza 4,5:1 sobre blanco (4,13:1): usar para íconos grandes, ilustración y bordes decorativos; **no** para texto chico. No poner texto blanco chico sobre salvia.
- Verde profundo sobre crema: 11,52:1 (cumple AAA).

## 2. Neutros de interfaz (PROPOSED, derivados del prototipo y ajustados por contraste)

| Token | Valor | Uso | Contraste |
| --- | --- | --- | --- |
| `color.bg` | `#F7F4EC` | Fondo de la app (crema muy suave) | — |
| `color.surface` | `#FFFFFF` | Tarjetas, paneles, campos | — |
| `color.surface-sunken` | `#EEE9DB` | Columnas del tablero, zonas hundidas | — |
| `color.border-subtle` | `#E7E1D2` | Separadores decorativos | decorativo (1,19:1) |
| `color.border-control` | `#76857A` | Borde de campos y controles | 3,53:1 sobre `bg` (≥3:1, WCAG 1.4.11) |
| `color.text` | `#133326` | Texto principal | 12,49:1 sobre `bg` |
| `color.text-muted` | `#4F5D54` | Texto secundario | 6,31:1 sobre `bg`; 5,72:1 sobre `surface-sunken` |
| `color.on-green` | `#FFFFFF` / `#FEE8CB` | Texto sobre verde profundo | 13,73:1 / 11,52:1 |

Corrección respecto del prototipo: el gris de texto secundario del prototipo (`#6A746D`) da 4,41:1 sobre el fondo y no cumple AA; se reemplaza por `#4F5D54`.

## 3. Estados semánticos (PROPOSED)

Cada estado tiene tres piezas: fondo suave (`bg`), texto/ícono (`fg`) y borde o relleno fuerte (`solid`). Un estado **nunca se comunica solo con color**: siempre lleva ícono o texto (ver `docs/11-ux-specification.md` §11).

| Semántica | `bg` | `fg` | `solid` / borde | Contraste fg sobre bg | Uso |
| --- | --- | --- | --- | --- | --- |
| `success` | `#E6F3BC` | `#1F5A33` | `#AAD422` (relleno, con texto `#133326`) | 6,97:1 | Entregado, completado, WhatsApp conectado, campo revisado |
| `progress` | `#E4EDE5` | `#3E6B4A` | `#5A8763` | 5,14:1 | En curso: confirmado, preparando, aceptada, en camino |
| `warning` | `#FDF0D6` | `#7A4E08` | `#B8710F` (borde, 3,88:1 sobre blanco) | 6,37:1 | Falta un dato, campo dudoso de la IA, algo que requiere atención |
| `danger` | `#FBE3DD` | `#A63F29` | `#A63F29` (relleno, con texto blanco, 6,24:1) | 5,09:1 | Error, cancelado, no entregada, WhatsApp desconectado |
| `neutral` | `#EEE9DB` | `#4F5D54` | `#76857A` | 5,72:1 | Borrador, sin asignar (sin urgencia), cerrado |

Corrección respecto del prototipo: el ámbar `#D98A1F` da 2,76:1 sobre blanco y el rojo `#C4533B` da 3,69:1 sobre su fondo suave; por eso se usan solo como relleno/borde y el texto usa `#7A4E08` y `#A63F29`.

### Mapa de estados a semántica (PROPOSED; los estados mismos son PROPOSED, ver `docs/02-user-flows.md`)

| Estado | Semántica | Etiqueta en UI |
| --- | --- | --- |
| order `draft` | `neutral` | Borrador |
| order `awaiting_review` | `warning` | Por revisar |
| order `confirmed` | `progress` | Confirmado |
| order `preparing` | `progress` | En preparación |
| order `ready` | `success` (borde lima) | Listo |
| order `completed` | `success` | Completado |
| order `cancelled` | `neutral` (tachado) | Cancelado |
| order `rejected` | `danger` | Rechazado |
| delivery `unassigned` | `neutral`; pasa a `warning` si el pedido ya está `ready` | Sin asignar |
| delivery `offered` | `warning` | Ofrecida |
| delivery `accepted` | `progress` | Aceptada (en modo asignación directa: "Asignada") |
| delivery `at_pickup` | `progress` | En el local |
| delivery `picked_up` | `progress` | Retirada |
| delivery `in_transit` | `progress` (énfasis: verde profundo + lima) | En camino |
| delivery `delivered` | `success` | Entregada |
| delivery `failed` | `danger` | No entregada |
| delivery `returned` | `neutral` | Devuelta |

## 4. Espaciado (PROPOSED)

Base de 4 px. Escala: `space.0`=0 · `1`=4 · `2`=8 · `3`=12 · `4`=16 · `5`=20 · `6`=24 · `8`=32 · `10`=40 · `12`=48 · `16`=64.
Gutters: móvil 16 px; panel 24 px. Separación entre tarjetas del tablero: 12 px.

## 5. Radios, sombras y bordes (PROPOSED; radios y sombra tomados del prototipo)

| Token | Valor | Uso |
| --- | --- | --- |
| `radius.sm` | 8 px | Chips pequeños, campos internos |
| `radius.md` | 12 px | Botones, campos, tarjetas internas |
| `radius.lg` | 16 px | Tarjetas, paneles, hojas |
| `radius.xl` | 24 px | Hojas inferiores (bottom sheet) en móvil |
| `radius.pill` | 999 px | Chips de estado, segmentados |
| `shadow.1` | `0 1px 2px rgba(19,51,38,.06), 0 6px 20px rgba(19,51,38,.06)` | Tarjetas |
| `shadow.2` | `0 8px 28px rgba(19,51,38,.18)` | Drawers, diálogos, toasts |
| `border.width` | 1 px (2 px en foco) | |
| `focus.ring` | 2 px `#133326` + 2 px de separación `#FFFFFF`; sobre verde profundo, anillo lima | Foco visible |

## 6. Tipografía (PROPOSED; la fuente es provisional)

Plus Jakarta Sans (Inter como alternativa; fallback del sistema). Si se empaqueta, **autoalojada** (no depender de un CDN en producción).

| Rol | Tamaño / interlineado | Peso | Dónde |
| --- | --- | --- | --- |
| `type.caption` | 12 / 16 | 500–600 | Metadatos, hora de mensaje. **No** usar en la app del repartidor |
| `type.body-sm` | 14 / 20 | 400–500 | Panel web (densidad de escritorio) |
| `type.body` | 16 / 24 | 400–500 | Base en móvil (repartidor y cliente) |
| `type.label` | 12 / 16, mayúsculas, +4 % | 700 | Etiquetas de campo |
| `type.title-sm` | 16 / 22 | 700 | Títulos de tarjeta |
| `type.title` | 20 / 28 | 800 | Títulos de pantalla |
| `type.display` | 28 / 34 | 800 | Estado principal en seguimiento del cliente |
| `type.action` | 18 / 24 | 800 | Botón principal del repartidor |

Cifras tabulares (`font-variant-numeric: tabular-nums`) para importes y números de pedido.

## 7. Tamaños táctiles, movimiento y breakpoints (PROPOSED)

| Token | Valor | Notas |
| --- | --- | --- |
| `target.min` | 44 px | Mínimo en panel (con puntero) y cliente |
| `target.driver` | 48 px (mínimo), 56 px (acción principal) | App del repartidor; separación mínima de 8 px entre objetivos |
| `motion.fast` / `base` / `slow` | 100 / 200 / 300 ms | `ease-out` para entradas, `ease-in` para salidas |
| `motion.reduced` | sin traslaciones; solo cambio de opacidad ≤ 100 ms | Con `prefers-reduced-motion` |
| `bp.sm` / `md` / `lg` / `xl` | 480 / 768 / 1024 / 1280 px | Ver responsive en `docs/11-ux-specification.md` |

## 8. Contrastes medidos (WCAG 2.x, fórmula de luminancia relativa)

| Par (texto sobre fondo) | Ratio | Cumple AA texto normal (4,5) |
| --- | --- | --- |
| `#133326` sobre `#FFFFFF` | 13,73 | sí |
| `#133326` sobre `#F7F4EC` | 12,49 | sí |
| `#133326` sobre `#FEE8CB` | 11,52 | sí |
| `#133326` sobre `#AAD422` | 7,95 | sí |
| `#AAD422` sobre `#133326` | 7,95 | sí (lima sobre verde: sí; lima sobre blanco: no) |
| `#AAD422` sobre `#FFFFFF` | 1,73 | **no** |
| `#5A8763` sobre `#FFFFFF` | 4,13 | **no** (solo texto grande/íconos) |
| `#4F5D54` sobre `#F7F4EC` | 6,31 | sí |
| `#1F5A33` sobre `#E6F3BC` | 6,97 | sí |
| `#3E6B4A` sobre `#E4EDE5` | 5,14 | sí |
| `#7A4E08` sobre `#FDF0D6` | 6,37 | sí |
| `#A63F29` sobre `#FBE3DD` | 5,09 | sí |
| `#FFFFFF` sobre `#A63F29` | 6,24 | sí |
| `#76857A` (borde) sobre `#F7F4EC` | 3,53 | sí para componentes no textuales (3:1) |

## Estado y pendientes

- Los hex de marca siguen **provisionales** (D-11b). Los neutros y semánticos de arriba son **PROPOSED**: no hay ninguna referencia visual aprobada de interfaz (`design/references/ui/` está vacía).
- **OPEN:** modo oscuro (útil para el repartidor de noche; no hay paleta definida, no se inventa acá).
- **OPEN:** set de íconos (el prototipo usa emojis; no se aprobó ninguno). Se sugiere un set lineal de trazo 1,75–2 px, a elegir.
