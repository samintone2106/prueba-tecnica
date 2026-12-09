# Bitácora del proyecto: Landing Valhalla

## Registro 1: Preparación del entorno

- se vio la ectuctura del entregable 

**Actividad:** Preparación del entorno de desarrollo.

- Definimos la estructura de carpetas (index.html, css/styles.css, assets/images/, assets/icons/)

# Organizar el root: 
```se deja listo el root:  
 Fondo general: #0D121C (`--color-bg`)
 Tarjetas de testimonios: #1C2333 (`--color-surface`)
 Pie de página: #1E293B (`--color-footer`)
 Acento (botones, íconos, etiquetas, título destacado): #D6F98A (`--color-accent`)
 Texto principal: #FFFFFF (`--color-text`)
 Texto secundario: #8A93A6 (`--color-muted`)
 Texto sobre acento: #0D121C (`--color-on-accent`)
 Error de correo: #FF6B6B (`--color-error`)
 Radio píldora (botones, inputs, etiquetas): 999px
 Radio tarjeta (tarjetas e imagen de "Nosotros"): 24px
```
## Registro 2: Maquetado HTML inicial 

**Actividad:** Estructura HTML completa de la página, sin estilos.

- Construí el <body> con header, hero, Nosotros, tenia errores ya que lo copie en ingles  como en la img de referencia 

## Registro 3: Reemplazo de textos por el contenido oficial

- Actividad: Actualización del HTML con los textos definitivos en español. 
- Actualicé el logo ("Valhalla"), el menú (Inicio, Nosotros, Servicios, Preguntas, Testimonios), el hero con el título bicolor, Nosotros,

## Registro 4: Header fijo y logo

**Actividad:** Estilos del header.

- cree `.site-header` con `position: fixed` y fondo `--color-bg`. Degradado de texto en `.logo` con `background-clip: text`. Enlaces del menú en forma píldora, con hover y foco en `--color-accent`. Se añadió `padding-top` al `body` y `scroll-margin-top` a las secciones con `id`.

## Registro 6: Responsive de header y hero

**Actividad:** Adaptación del header y el hero a móvil, tablet y escritorio.

- Se creó la variable `--header-h`, usada por el `padding-top` del `body` y el `scroll-margin-top`. En móvil el header pasa a columna y el menú se desplaza horizontalmente con la barra oculta. El botón de correo ocupa todo el ancho en móvil.

## Registro 7: Sección Nosotros

**Actividad:** Estilos de About.


- en la seccion nosotros se estilo `.eyebrow` como píldora con fondo `--color-surface` y texto en acento. `h2` y `p` alineados a la izquierda. `.btn` con fondo de acento y hover en opacidad. La imagen tiene `aspect-ratio: 4 / 3` y `object-fit: cover`. Desde 768px, texto e imagen van en dos columnas.

## Registro 8: Tamaño de la imagen de About

**Actividad:** Limitar el tamaño de la imagen.

- aqui solo se adapto el `max-width` de 480px en móvil y escritorio, y 440px en tablet. Alineación a la derecha desde tablet.


## Registro 9: seccion (#services)

**Actividad:** Estilos de la sección.

- se estilo asi `.services-intro` y `.features` comparten una fila flex desde 768px, con `flex: 1` en ambos. En móvil la sección va en columna. Cada `.feature` tiene icono de 56px circular con fondo `--color-accent`, y los `h4` y `p` alineados a la izquierda.


## Registro 10: Preguntas frecuentes y newsletter

**Actividad:** Estilos de la sección #faq (preguntas desplegables y newsletter).

- Se estilizaron `details` y `summary` con separadores y un `+` / `−` en acento, ocultando la flecha nativa. La tarjeta `.newsletter` usa radio `--radius-card`. Se creó la clase compartida `.signup-form` para el hero y el newsletter, en vez de duplicar estilos. El layout de `.faq-newsletter` pasó a grid, con `1fr` en móvil y `1fr 1fr` desde 768px.

## Registro 11: Reorganización completa de styles.css

**Actividad:** Limpieza y reordenamiento del archivo de estilos.

- aqui decidi organizar el css ya que estaba en un chorrero de cosas y me tome el timpo de organizar todo para que sea mas entendible y mas facil de leer.


## Registro 12: Footer básico

**Actividad:** Estilos del footer (`.site-footer`).


- simplemente se le añadio un estilo basico al footer.

## Registro 13: Luces de fondo

**Actividad:** Luces verdes lima en el fondo de hero, Cómo funciona y Testimonios.

- Cada sección tiene un `::before` con un degradado radial de `--color-accent` al 18%, mediante `color-mix`. Hero: izquierda. Cómo funciona: derecha. Testimonios: izquierda. En móvil el tamaño baja de 560px a 320px.

**Observaciones:** las luces me costaron un poco ya que lo intente cuando inicie y no me querian dar pero a lo ultimo se logro 

## Registro 14: Carrusel de testimonios

**Actividad:** Carrusel de testimonios solo con HTML y CSS.

- Se descartaron los enlaces a `#id` (movían la página) y los indicadores con números (se veían en azul). El carrusel usa tres `input type="radio"` ocultos. Cada flecha es un `label for` que marca otro radio. La fila de tarjetas se mueve con `transform: translateX` según el radio marcado. Los grupos de flechas (`.ctrl-1`, `.ctrl-2`, `.ctrl-3`) se muestran con `#t-X:checked ~ .testimonial-controls`. Los puntos se eliminaron por pedido del usuario. Las flechas quedaron en una columna a la derecha de la ventana. En escritorio (1024px o más) las tres tarjetas se ven en fila y los controles se ocultan.


