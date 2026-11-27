# design/

Referencias visuales, tokens y wireframes de Llevi.

> Estado: v0.2. Lo confirmado (nutria, personalidad equilibrada, concepto 3D con hoodie) está en `docs/06-visual-identity.md`. Nombre, paleta y tipografía son **provisionales**. Todo lo de interfaz es **propuesta**.

## Contenido

| Ruta | Qué hay | Estado |
| --- | --- | --- |
| `references/mascot/branding-sheet-v1.webp` | Hoja de branding v1: nutria con gorra y hoodie verdes con "L", wordmark "Llevi", valores, paleta, lema, tarjeta de seguimiento de ejemplo | **Es la única referencia visual que existe** |
| `references/logo/` | Vacía (solo `.gitkeep`) | Falta: logo/wordmark en vector o PNG transparente |
| `references/ui/` | Vacía (solo `.gitkeep`) | Falta: cualquier pantalla de interfaz aprobada |
| `tokens/visual-tokens.md` | Colores, neutros, estados semánticos, espaciado, radios, tipografía, tamaños táctiles, movimiento y contrastes medidos | v0.2 |
| `tokens/tokens.css` | Los mismos tokens como variables CSS (referencia, no código de aplicación) | v0.2 |
| `wireframes/` | Wireframes de baja fidelidad (SVG autocontenidos, sin dependencias externas) y `index.html` para verlos todos | v0.1, propuesta |

Los textos de especificación viven en `docs/11-ux-specification.md` (pantallas, flujos, componentes, accesibilidad) y en `docs/02-user-flows.md` (flujos F1–F9 y estados).

## Índice de wireframes

Abrir `wireframes/index.html` en el navegador para verlos juntos, o cada SVG por separado. Los marcadores `[nutria]` y los mapas son placeholders.

| # | Archivo | Pantallas | Qué muestra |
| --- | --- | --- | --- |
| 01 | `wireframes/01-panel-bandeja-revision.svg` | P-03, P-04 | Bandeja en 3 columnas; borrador de IA con campo dudoso y faltante; Confirmar bloqueado con motivo |
| 02 | `wireframes/02-panel-pedidos-tablero.svg` | P-05 | Tablero por estado de pedido; dos chips (pedido y entrega) por tarjeta |
| 03 | `wireframes/03-panel-entregas-detalle-asignacion.svg` | P-07, P-06 | Entregas por excepción; detalle con línea de tiempo, selector de repartidor y ubicación |
| 04 | `wireframes/04-panel-whatsapp-conexion.svg` | P-09b | Vinculación, conectado y desconectado (banner global) |
| 05 | `wireframes/05-repartidor-flujo.svg` | D-03 a D-07 | App del repartidor: inicio, oferta, retiro, entrega, falla y cierre |
| 06 | `wireframes/06-cliente-seguimiento.svg` | C-01, C-02 | Seguimiento del cliente por estado; información pública mínima |
| 07 | `wireframes/07-estados-pedido-entrega.svg` | — | Diagrama de estados de pedido y de entrega con el rol que ejecuta cada transición |
| 08 | `wireframes/08-panel-responsive.svg` | P-03, P-04 | Bandeja en tablet y en celular |

## Prototipo

`prototype/` es una maqueta clicable con datos ficticios; no es especificación. Qué se reutiliza y qué no como referencia visual: `docs/11-ux-specification.md` §12.

## Qué falta (no se inventa)

Logo/wordmark vectorial, poses de la nutria exportadas en alta resolución y con fondo transparente, ícono de la app del repartidor, set de íconos de interfaz, referencias de UI aprobadas, estilo de mapa, modo oscuro y confirmación formal de paleta y tipografía. Detalle en `docs/11-ux-specification.md` §13.
