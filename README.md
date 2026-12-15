# Vanta Creative Studio

Maqueta web de un estudio de dirección creativa e identidad visual para artistas musicales. Está construida con HTML y CSS, sin frameworks ni JavaScript.

## Páginas maquetadas

| Página | Archivo | Contenido |
| --- | --- | --- |
| Inicio | `index.html` | Presentación del estudio, servicios, dos proyectos destacados, proceso, testimonio, equipo y acceso al contacto. |
| Trabajo | `trabajo/index.html` | Portafolio de proyectos de giras, identidad visual, dirección de arte y merchandising. Incluye filtros hechos con CSS. |
| Servicios | `servicios/index.html` | Detalle de identidad de álbumes, escenografía y visuales, dirección de arte y merch; incluye el modo de colaboración. |
| Procesos | `procesos/index.html` | Explicación de las cuatro etapas: escuchar, investigar, crear y entregar. |
| Testimonios | `testimonios/index.html` | Métricas y opiniones de artistas y equipos, con filtros por disciplina hechos con CSS. |
| Sobre nosotros | `sobre-nosotros/index.html` | Historia, pilares creativos, equipo y cultura del estudio. |
| Contacto | `contacto/index.html` | Formulario de proyecto, datos de contacto y preguntas frecuentes. El envío prepara un correo mediante `mailto:`. |

## Componentes reutilizables

El CSS compartido está en `css/general.css`. Cada página carga además su hoja `index.css` local.

| Componente | Clases principales | Uso |
| --- | --- | --- |
| Header, marca y navegación | `.header`, `.header__brand`, `.header__logo`, `.header__nav`, `.header__menu`, `.menu__link`, `.header__status`, `.header__cta` | Las siete páginas. El enlace actual se indica con `aria-current="page"`. |
| Botones | `.btn`, `.btn-green`, `.btn-purple`, `.btn-blackest__green`, `.btn-second-purple`, `.btn--lg`, `.btn--xl` | Llamadas a la acción en Inicio y páginas interiores; botones del formulario y del boletín. |
| Contenedor centrado | `.block` | Secciones y contenido principal de todas las páginas. |
| Pie de página | `.footer`, `.footer__columns`, `.footer__logo`, `.footer__services`, `.footer__dispatch`, `.footer__bottom` | Las siete páginas; reúne enlaces, correo y formulario de boletín. |
| Etiquetas y llamadas de sección | `.kicker`, `.accent`, `.accent-purple`, `.section`, `.section--alt`, `.page-intro`, `.page-cta` | Encabezados y separadores visuales en Inicio y páginas interiores. |
| Tarjetas de servicios y proyectos | `.service`, `.service__text`, `.featured`, `.featured__text`, `.cover`, `.card__link` | Inicio y Servicios usan tarjetas de servicios; Inicio y Trabajo presentan proyectos. En Servicios, `.service__image` y `.service__content` forman los bloques de detalle. |
| Etapas del proceso | `.steps`, `.step`, `.steps__link`, `.phase`, `.phase__result` | Resumen en Inicio y explicación completa en Procesos. |
| Opiniones | `.review__card`, `.review__top`, `.metrics`, `.quotes`, `.quote`, `.quote__rating` | Inicio muestra un testimonio destacado; Testimonios presenta las opiniones y métricas. |
| Estudio y equipo | `.studio`, `.studio__image`, `.studio__stats`, `.studio__pillar`, `.team__card`, `.culture__grid` | Inicio muestra un resumen del estudio; Sobre nosotros desarrolla sus secciones. |
| Formulario y contacto | `.contact__form`, `.contact__field`, `.contact__options`, `.contact__budget`, `.contact__info` | Página Contacto. |
| Filtros CSS | `.filters`, `.work__projects`, `.project`, `.quotes` | Trabajo y Testimonios. Usan controles de radio y selectores CSS, sin JavaScript. |

## Comparación con Figma

| Aspecto | Diseño de Figma | Web maquetada | Motivo / observación |
| --- | --- | --- | --- |
| Estructura | Portada con servicios, proyectos y accesos a otras áreas del estudio. | La portada presenta servicios, dos proyectos, proceso, testimonio, estudio y contacto. | Las secciones siguen el contenido del proyecto y las páginas desarrolladas. |
| Navegación | El diseño muestra accesos de navegación y un botón para reservar. | El menú incluye Trabajo, Servicios, Procesos, Testimonios y Sobre nosotros. Contacto se abre desde el botón «Book a tour». | Se decidió reservar el menú para esas cinco páginas; Contacto conserva acceso directo mediante el botón. |
| Botón secundario del hero | «Ver showreel de tours». | «Explorar proyectos», que lleva a la sección de proyectos de la misma página. | El cambio se hizo sin un motivo específico; ambos llevan a esa sección. |
| Proyectos destacados | Dos proyectos. | Dos proyectos: NSQK y Tyler, The Creator. | Coinciden en cantidad. |
| Colores y tipografía | Fondo oscuro, acentos verde y morado, titulares condensados y texto sans serif. | Se usan las variables de color del proyecto y Bebas Neue e Inter. | La web conserva el estilo general del diseño. |
| Tamaños y espaciado | El Figma sirve como referencia visual. | La implementación usa las variables CSS de `css/general.css`, medidas fluidas y breakpoints propios. | El código adapta tamaños y espacios a la maqueta web. |
| Imágenes y textos | Visuales de escenario, portadas y contenido de estudio. | Se reutilizan imágenes de `media/` y se incorporan textos para describir servicios, casos y etapas. | Los nombres y textos visibles son los que aparecen en la implementación. |
| Móvil | No se encontró una vista móvil de Figma en los tableros revisados. | El CSS reorganiza la navegación y las secciones con breakpoints; la navegación se reparte en filas en pantallas pequeñas. | La comparación móvil queda limitada porque no hay una referencia móvil de Figma disponible. |

## Navegación entre páginas

El diagrama refleja los enlaces locales encontrados en el HTML. Además de esta navegación principal, las páginas enlazan a secciones concretas mediante fragmentos como `#albumes`, `#etapa-3` y `#preguntas`.

```mermaid
flowchart TD
    Inicio --> Trabajo
    Inicio --> Servicios
    Inicio --> Procesos
    Inicio --> Testimonios
    Inicio --> SobreNosotros[Sobre nosotros]
    Inicio --> Contacto

    Trabajo --> Inicio
    Trabajo --> Servicios
    Trabajo --> Procesos
    Trabajo --> Testimonios
    Trabajo --> SobreNosotros
    Trabajo --> Contacto

    Servicios --> Inicio
    Servicios --> Trabajo
    Servicios --> Procesos
    Servicios --> Testimonios
    Servicios --> SobreNosotros
    Servicios --> Contacto

    Procesos --> Inicio
    Procesos --> Trabajo
    Procesos --> Servicios
    Procesos --> Testimonios
    Procesos --> SobreNosotros
    Procesos --> Contacto

    Testimonios --> Inicio
    Testimonios --> Trabajo
    Testimonios --> Servicios
    Testimonios --> Procesos
    Testimonios --> SobreNosotros
    Testimonios --> Contacto

    SobreNosotros --> Inicio
    SobreNosotros --> Trabajo
    SobreNosotros --> Servicios
    SobreNosotros --> Procesos
    SobreNosotros --> Testimonios
    SobreNosotros --> Contacto

    Contacto --> Inicio
    Contacto --> Trabajo
    Contacto --> Servicios
    Contacto --> Procesos
    Contacto --> Testimonios
    Contacto --> SobreNosotros
```

**Enlaces revisados:** no encontré rutas locales rotas ni destinos de fragmento inexistentes en los enlaces `href` y las imágenes `src` revisadas. Los enlaces de correo usan `mailto:` y los enlaces sociales apuntan a las páginas generales de Instagram y Behance.

## Recursos

Las imágenes del proyecto están en `media/`. Los iconos se cargan desde Remix Icon por CDN y las tipografías desde Google Fonts.
