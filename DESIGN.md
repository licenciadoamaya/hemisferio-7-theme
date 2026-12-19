---
name: Hemisferio 7 — Monocromo editorial
reference: Estructura y ritmo inspirados en tiendas de moda europeas de corte editorial (rejilla a sangre, mayúsculas, cero adornos). La identidad (logo, oro de marca, textos) es siempre Hemisferio 7.
colors:
  primary: '#7d6234'        # COLOR PRINCIPAL DE MARCA: botón primario, enlaces, estados activos, barra promocional
  primary-hover: '#634d27'  # Hover del primario
  ink: '#121212'            # Texto, iconos, bordes de selección
  ink-soft: '#5b5b5b'       # Texto secundario, enlaces de navegación inactivos
  ink-muted: '#737373'      # Precio tachado intermedio, metadatos, placeholders
  line: '#c7c7c7'           # Bordes de tallas, inputs, divisores
  line-soft: '#e5e5e5'      # Divisores muy suaves, separadores de lista
  surface: '#f4f4f4'        # Fondo de imagen de producto, bloques alternos
  canvas: '#ffffff'         # Fondo de página, header, drawers
  sale: '#a70000'           # Precio rebajado e insignia de descuento (solo eso)
  accent: '#ab803d'         # Oro del logo: insignias y detalles puntuales
  on-ink: '#ffffff'
typography:
  # Titulares y UI: grotesca ancha y muy negra, SIEMPRE en mayúsculas.
  # Fuente: Archivo (Google Fonts, variable wdth 62–125, wght 100–900), usada con wdth 115–125.
  heading-xl:   { fontFamily: Archivo, width: 125, fontSize: 32px, fontWeight: 800, lineHeight: 36px, textTransform: uppercase }
  heading-lg:   { fontFamily: Archivo, width: 125, fontSize: 20px, fontWeight: 800, lineHeight: 24px, textTransform: uppercase }
  heading-md:   { fontFamily: Archivo, width: 125, fontSize: 16px, fontWeight: 800, lineHeight: 24px, textTransform: uppercase }
  label:        { fontFamily: Archivo, width: 125, fontSize: 12px, fontWeight: 800, lineHeight: 16px, textTransform: uppercase }
  label-sm:     { fontFamily: Archivo, width: 125, fontSize: 10px, fontWeight: 800, lineHeight: 12px, textTransform: uppercase }
  promo:        { fontFamily: Archivo, width: 125, fontSize: 13px, fontWeight: 900, lineHeight: 20px, textTransform: uppercase }
  # Texto corrido: misma familia, ancho normal, peso regular, sentence case.
  body:         { fontFamily: Archivo, width: 100, fontSize: 13px, fontWeight: 400, lineHeight: 20px }
  body-strong:  { fontFamily: Archivo, width: 100, fontSize: 13px, fontWeight: 600, lineHeight: 20px }
  body-sm:      { fontFamily: Archivo, width: 100, fontSize: 11px, fontWeight: 400, lineHeight: 16px }
rounded:
  none: 0
  full: 9999px   # Solo swatches de color y contador de la bolsa
spacing:
  page-x: 40px        # Margen lateral de header y títulos (desktop)
  page-x-mobile: 16px
  header-h: 56px
  header-h-mobile: 48px
  grid-col-gap: 1px   # Las fotos de producto casi se tocan
  grid-row-gap: 24px
  section-y: 48px
  section-y-mobile: 32px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
  stack-xl: 40px
---

# Sistema de diseño — Hemisferio 7

## Principios

1. **La foto manda.** Imágenes grandes, a sangre, sin bordes, sin sombras y sin esquinas redondeadas. La interfaz es una capa fina de texto negro sobre blanco.
2. **Monocromo + oro de marca.** El texto es `ink` sobre `canvas`. El oro `primary` (`#7d6234`) es el color principal de Hemisferio 7 y marca todo lo accionable: botones, enlaces activos y la barra promocional. El rojo `sale` solo aparece en rebajas.
3. **Mayúsculas negras para orientar, minúsculas regulares para leer.** Toda la navegación, los títulos y los botones van en grotesca ancha 800 y en mayúsculas. Las descripciones, los nombres de producto y los precios van en regular 13px.
4. **Cero decoración.** Sin sombras, sin degradados, sin iconos ilustrativos y sin cajas "card". La jerarquía sale del tamaño, el peso y el espacio en blanco.
5. **Densidad de catálogo.** Tipografía pequeña (12–13px) y rejilla de cuatro columnas en desktop para que se vea mucho producto por pantalla.

## Color

| Token | Hex | Uso |
|---|---|---|
| `primary` | `#7d6234` | **Color principal de marca.** Botón primario, enlaces y subrayado activos, barra promocional, focus visible |
| `primary-hover` | `#634d27` | Hover del botón primario y enlaces |
| `ink` | `#121212` | Texto principal, iconos, bordes de talla o color seleccionados |
| `ink-soft` | `#5b5b5b` | Subcategorías inactivas, texto auxiliar |
| `ink-muted` | `#737373` | Precio tachado intermedio, notas legales |
| `line` | `#c7c7c7` | Bordes de selector de talla, inputs |
| `line-soft` | `#e5e5e5` | Divisores entre filas de acordeón y del carrito |
| `surface` | `#f4f4f4` | Fondo detrás de la foto de producto mientras carga, bloques alternos |
| `canvas` | `#ffffff` | Fondo general |
| `sale` | `#a70000` | Precio final rebajado e insignia `-31%`. **Nunca** se usa en botones ni en enlaces |
| `accent` | `#ab803d` | Oro del logo: insignias de marca y detalles decorativos puntuales |

**Correspondencia con los tokens actuales** (`tailwind/input.css` → `snippets/css-variables.liquid`):

- `--color-brand-ink` → `#121212`
- `--color-brand-muted` → `#5b5b5b`
- `--color-brand-canvas` → `#ffffff`
- `--color-brand-surface` → `#f4f4f4`
- `--color-brand-cream` → `#ffffff` (el footer deja de ir en crema)
- `--color-brand-line` → `#c7c7c7`
- `--color-brand-primary` → `#7d6234` (color principal de marca)
- `--color-brand-primary-hover` → `#634d27`
- `--color-brand-accent` → `#ab803d` (oro del logo)
- Nuevo: `--color-brand-sale` → `#a70000`
- Nuevo: `--color-brand-promo` → `#7d6234` (fondo de la barra promocional)

## Tipografía

- **Familia única: Archivo** (Google Fonts, variable). Sustituye a Playfair Display y a Work Sans.
  - Titulares y UI: `font-stretch: 125%` (o `font-variation-settings: "wdth" 125`), peso 800, `text-transform: uppercase`, `letter-spacing: 0`.
  - Cuerpo: `font-stretch: 100%`, peso 400/600.
- Carga: `family=Archivo:wdth,wght@100..125,400;100..125,600;100..125,800;100..125,900&display=swap`.
- **Sin cursivas ni serifas** en ningún sitio.
- Escala: casi todo vive entre 10 y 16px. Solo el hero o una campaña usan `heading-xl` (32px; 24px en móvil).
- El precio va siempre en `body` (13px, 400), nunca en negrita.

## Layout y rejilla

- **Header**: 56px de alto (48px en móvil), fondo blanco, sticky, sin borde inferior. Tiene tres zonas:
  - Izquierda: menú principal en `label` (MUJER · HOMBRE · …), con 24px entre ítems.
  - Centro: logo de Hemisferio 7 a unos 24px de alto.
  - Derecha: BUSCAR · INICIAR SESIÓN · BOLSA (0), como texto en `label` y no como iconos. En móvil se cambian por iconos de 20px, con trazo de 1.5px.
  - Ítem activo: subrayado de 1px en `primary`, 4px por debajo del texto.
- **Barra promocional** bajo el header: fondo `primary`, texto blanco centrado. Lleva el mensaje en `promo` y el complemento en `body` 13px. Puede tener una segunda línea de enlaces en `label`. Mide 48px en una línea y 88px en dos.
- **Márgenes laterales**: 40px en desktop y 16px en móvil para el header, los títulos y los filtros. **Las rejillas de producto van a sangre**: sin margen lateral y con 1px entre columnas.
- **Rejilla de colección**:
  - Desktop: 4 columnas, con un conmutador "VER 1 · 2 · 3" para 2, 3 o 4 columnas.
  - Tablet: 3 columnas.
  - Móvil: 2 columnas.
  - Huecos: 1px entre columnas y 24px entre filas.
- **Ritmo vertical**: 48px entre secciones (32px en móvil). Entre el título y el contenido de una sección: 16px.

## Formas y profundidad

- `border-radius: 0` en **todo**: botones, inputs, imágenes, drawers, modales y tallas. Las únicas excepciones con `rounded-full` son los swatches de color y el contador de la bolsa.
- **Sin `box-shadow`.** Los drawers y modales se separan con un overlay `rgba(0,0,0,.4)`.
- Bordes de 1px: `line` en estado de reposo e `ink` en estado activo o seleccionado.

## Componentes

### Botones
- **Primario**: fondo `primary` (`#7d6234`), texto blanco en `label`, alto 48px, ancho completo en la ficha de producto y en el carrito. Hover a `primary-hover`. Sin radio y sin sombra.
- **Secundario**: fondo blanco, borde 1px `ink`, texto `ink` en `label`. Hover con borde y texto `primary`.
- **Botón sobre imagen** (accesos de categoría en el hero): fondo blanco, texto `label`, alto 44px, padding `10px 24px`. Varios en fila, centrados en la parte inferior del hero, con 16px entre ellos.
- **Enlace de texto**: `label` subrayado con 1px, por ejemplo "VER TODO" o "GUÍA DE TALLAS".

### Hero / portada
- Imagen a sangre de unos 80vh, sin texto encima salvo los botones de categoría.
- Debajo, bloques de 3 columnas de imagen 1:1 o 4:5. Cada uno lleva el título en `heading-lg` y un "Desde 199 €" en `body`.
- Carruseles: el título de sección va en `heading-lg` a la izquierda y las flechas `←  →`, finas, a la derecha. Las tarjetas son iguales que las de colección.

### Tarjeta de producto (`grid-productos-tarjeta`)
- Imagen en proporción **5:7** (`aspect-ratio: 5 / 7`) a sangre, sobre `surface`. Al pasar el ratón se muestra la segunda imagen, sin zoom.
- Debajo, con 8px de padding lateral y 8px por arriba, van tres elementos:
  - El nombre en `body` (13px, 400, sentence case), en una línea con elipsis.
  - El precio en `body`. Con rebaja: precio original tachado en `ink`, precio intermedio tachado en `ink-muted` y precio final en `sale`.
  - Los swatches de color: cuadrados de 12px con 8px de separación. El activo va subrayado con 1px.
- Insignias ("TOP VENTAS", "NUEVO") en `label-sm` sobre fondo blanco, en la esquina superior derecha de la imagen, con padding de 4×6px.
- No hay botón de "añadir" visible en la tarjeta. El favorito va como icono de línea de 16px, arriba a la derecha y solo al pasar el ratón.

### Página de colección
- El título en `heading-md` y, debajo, las subcategorías en `label`: la activa en `primary` y subrayada, y las demás en `ink-soft`, con 16px de separación.
- Una fila de herramientas con FILTROS a la izquierda y VER 1 · 2 · 3 a la derecha, ambos en `label`. Esta fila es sticky bajo el header.

### Ficha de producto
- Desktop:
  - Columna izquierda, unos 62%: galería en rejilla de 2 columnas a sangre, con 1px de hueco.
  - Columna derecha, unos 38%: info sticky con 40px de padding.
- Orden de la info:
  1. El título en `heading-md`.
  2. El precio, con insignia de descuento: fondo `sale`, texto blanco, `label-sm`.
  3. "COLOR: ECRU" en `label`, seguido de los swatches.
  4. "TALLA" en `label`, seguido de una rejilla de cajas de 4 columnas, cada una de 60px de alto, con borde `line` y texto `body` alineado arriba a la izquierda. "Últimas unidades" se marca con un punto rojo.
  5. "GUÍA DE TALLAS" como enlace de texto.
  6. Botón primario AÑADIR, a ancho completo.
  7. La descripción en `body`.
  8. Acordeones en `label`, con divisor `line-soft` y un signo `+`/`−` fino.
- Móvil: la galería va en carrusel horizontal a ancho completo con un indicador de líneas finas, y la info va debajo. El botón AÑADIR queda sticky abajo.

### Inputs y formularios
- Alto 48px, borde 1px `line`, fondo blanco, texto `body` y sin radio. Al recibir el foco, el borde pasa a `ink`.
- Las etiquetas van en `label-sm`, encima del campo.

### Carrito / drawer
- Drawer desde la derecha, de 420px de ancho y fondo blanco, sin sombra y con overlay.
- La cabecera dice "BOLSA (2)" en `heading-md` y lleva una ✕ fina para cerrar.
- Cada línea muestra la imagen 5:7 de 96px de ancho, el nombre en `body`, la talla y el color en `body-sm` `ink-soft`, y el precio. Las líneas se separan con un divisor `line-soft`.
- Abajo, fijo: subtotal en `body-strong` y botón primario TRAMITAR PEDIDO a ancho completo.

### Footer
- Fondo blanco con una línea superior `line-soft`.
- Las columnas de enlaces llevan los títulos en `label` y los enlaces en `body` `ink-soft`.
- El newsletter es un input subrayado, con solo el borde inferior en `ink`, más un enlace "SUSCRIBIRME" en `primary`.

### Iconografía
- Iconos de línea con trazo de 1.5px y 20px, en `ink`. Ningún icono va relleno ni a color.

## Movimiento
- Transiciones de 150–200ms `ease-out`, solo en opacidad y color. Sin rebotes, escalados ni parallax.
- Los drawers entran con un `translateX` de 250ms.

## Plan de aplicación global

1. **Tokens**: actualizar `@theme` en `tailwind/input.css`, `snippets/css-variables.liquid` y los valores de "Colores de marca" en `config/settings_data.json`.
2. **Tipografía**: sustituir Playfair y Work Sans por Archivo en `layout/theme.liquid`, y añadir las utilidades `font-heading` (wdth 125, 800, uppercase) y `font-body`.
3. **Reset de formas**: eliminar `rounded-*` (excepto swatches y contador) y `shadow-*` en `sections/`, `snippets/` y `blocks/`.
4. **Componentes, en este orden**:
   1. Header y barra promocional
   2. Tarjeta de producto
   3. Colección
   4. Ficha
   5. Carrito
   6. Footer
   7. Portada
5. Recompilar con `npm run build:css` y revisar en `shopify theme dev` en 375, 768 y 1440px.
