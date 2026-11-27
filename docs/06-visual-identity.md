# 06 — Identidad visual

> Versión 0.2. **Confirmado:** mascota nutria, personalidad equilibrada, concepto 3D con hoodie, y preferencia por el primer concepto visual. **Provisional:** nombre Llevi, paleta y tipografía.
>
> Etiquetas: `CONFIRMED` · `PROPOSED` · `VALIDATION_PENDING` · `OPEN`. Lo no marcado como confirmado no es requisito.

- **Nombre:** Llevi (provisional).
- **Referencia (existe en el repo):** `design/references/mascot/branding-sheet-v1.webp`. Muestra una nutria con gorra y hoodie verdes con una "L" lima, mochila, caja y scooter; el wordmark "Llevi" en verde profundo con destellos lima; el lema "Tu pedido, siempre en camino" y "Siempre cerca"; los valores Rápido, Confiable, Cercano y Simple; una tarjeta de seguimiento de ejemplo ("Tu pedido en camino" con una barra de progreso hasta una casa); el ícono de app (nutria sobre verde) y la paleta de cuatro colores.
- **Personalidad:** amigable, equilibrada y profesional (`CONFIRMED`).
- **Mascota (`CONFIRMED`):** nutria. Concepto: estilo 3D, hoodie, rostro expresivo.
- **Dirección de diseño (`PROPOSED`):** moderna, cercana, profesional y simple, con personalidad sin parecer infantil, orientada a velocidad y claridad operativa. En la interfaz de trabajo (panel y app del repartidor) manda la claridad; la nutria acompaña en momentos de baja presión.
- **Principios:** cercano, claro, moderno y no infantil.

## Paleta (provisional, de la hoja de branding)

| Color | Hex | Verificación |
| --- | --- | --- |
| Verde profundo | `#133326` | Se volvió a muestrear de la hoja (`#143628` en el píxel; diferencia por compresión) |
| Lima | `#AAD422` | Muestreado `#ABD422` |
| Crema | `#FEE8CB` | Muestreado `#FEE8CB` |
| Salvia | `#5A8763` | Muestreado `#5A8763` |

Reemplaza la paleta inicial con coral. Detalle, derivados de interfaz (neutros y estados semánticos, `PROPOSED`) y **contrastes medidos** en `design/tokens/visual-tokens.md`; variables en `design/tokens/tokens.css`.

**Restricciones de uso por accesibilidad** (derivadas de las mediciones):

- La lima no se usa como color de texto ni de ícono sobre fondo claro (1,73:1 sobre blanco): solo como relleno con texto verde profundo encima (7,95:1).
- La salvia no alcanza 4,5:1 sobre blanco (4,13:1): para íconos grandes, ilustración y decoración, no para texto chico.
- Los colores de aviso (ámbar) y error (rojo) **no vienen de la hoja de branding**: son derivados de la maqueta y corregidos para contraste. Siguen `PROPOSED`.

## Tipografía propuesta

Plus Jakarta Sans; alternativa: Inter. Provisional. Si se adopta, empaquetarla (autoalojada) en lugar de depender de un servicio externo. Escala y pesos en `design/tokens/visual-tokens.md` §6.

## Uso de la mascota en la interfaz (`PROPOSED`)

| Dónde sí | Dónde no |
| --- | --- |
| Estados vacíos ("Todavía no llegó ningún mensaje") | En medio de una acción operativa (confirmar, asignar, avanzar un pedido) |
| Éxitos de cierre (entrega finalizada, pedido entregado) | En la pantalla de entrega activa del repartidor (distrae en movimiento) |
| Errores leves y enlace inválido (la nutria asomándose) | En errores graves o bloqueantes (WhatsApp desconectado: solo texto y acción) |
| Onboarding y pantalla de ingreso | Como único indicador de un estado (siempre texto + ícono) |

Las ilustraciones deben ser livianas, decorativas (`alt=""`) y no desplazar el contenido. Tono de voz y copy: `docs/11-ux-specification.md` §10. El copy no promete compatibilidad con "cualquier WhatsApp" (CLAUDE.md).

## Referencias

Las imágenes de referencia **deben vivir en el repositorio**, no en conversaciones previas:

- `design/references/mascot/` — nutria: **existe** `branding-sheet-v1.webp`.
- `design/references/logo/` — logo: vacía.
- `design/references/ui/` — pantallas y conceptos: vacía.

**Pendiente** (no se describe de memoria lo que no esté como archivo):

1. Logo/wordmark en vector o PNG con transparencia (hoy solo está dentro de la hoja; el prototipo usa recortes).
2. Poses de la nutria exportadas en alta resolución y con fondo transparente, con variantes para estado vacío, éxito, error leve y espera.
3. Ícono de la app del repartidor y favicon en tamaños de tienda.
4. Set de íconos de interfaz (el prototipo usa emojis).
5. Referencias de UI aprobadas.
6. Estilo de mapa (con el proveedor, D-09) y modo oscuro.
7. Confirmación formal de nombre, paleta y tipografía (D-11b).

Las imágenes de `prototype/assets/` son **recortes** de la hoja: sirven como referencia visual, no como activos definitivos. Wireframes, tokens y especificación de pantallas: `design/README.md` y `docs/11-ux-specification.md`.
