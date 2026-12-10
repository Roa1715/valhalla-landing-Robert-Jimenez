# Valhalla — Auditoría de Calidad y Seguridad de Software

Landing page en desarrollo para **Valhalla**, enfocada en servicios de auditoría de calidad y seguridad de software.

---

## Avance realizado

Hasta el momento se ha construido la estructura HTML semántica completa de la landing page junto con su hoja de estilos responsive *mobile-first* en CSS puro (sin JavaScript):

- **Estructura del repositorio y flujo de ramas**:
  - Inicialización del proyecto con ramas `main`, `develop` y la rama de trabajo actual `feature/semantic-html`.
  - Organización de carpetas para estilos (`css/`), recursos gráficos (`assets/icons/`, `assets/img/`) y documentación (`README.md`, `PROMPTS.md`).
- **Estructura HTML semántica (`index.html`)**:
  - Configuración base de HTML5 (UTF-8, viewport responsive y título del sitio).
  - Carga de la tipografía **Inter** desde Google Fonts (pesos `400`, `500`, `600` y `700`) y enlace a `css/style.css`.
  - Encabezado (`<header id="home" class="site-header">`) con:
    - Enlace de marca (`Valhalla`).
    - Control de menú móvil sin JavaScript mediante `<input type="checkbox" id="nav-toggle">` y `<label>` con icono hamburguesa de tres líneas (`<span>`).
    - Barra de navegación (`<nav>`) con enlaces planificados hacia las secciones: **Inicio** (`#home`), **Nosotros** (`#about`), **Servicios** (`#services`), **Preguntas** (`#faq`), **Testimonios** (`#testimonials`) y **Precios** (`#pricing`).
  - Contenedor `<main id="main-content">` con las secciones:
    - **Sección Hero** (`<section class="hero" aria-labelledby="hero-heading">`):
      - Contenedor decorativo `.hero-glow` oculto para lectores de pantalla (`aria-hidden="true"`).
      - Título principal `<h1>` con texto destacado (`.hero-title-accent`) y descripción de la propuesta de valor (`.hero-description`).
      - Formulario de suscripción estilo píldora (`.pill-form`) con etiqueta accesible (`.sr-only`), campo de correo electrónico (`type="email"`, `autocomplete="email"`, `required`) y botón de envío (`.btn-accent`).
    - **Sección Nosotros** (`<section id="about" class="section" aria-labelledby="about-heading">`):
      - Contenedor `.container.about-grid` con etiqueta `.section-badge`, título `<h2>` (`#about-heading`), descripción de la metodología de auditoría y botón de llamado a la acción (`.btn-accent`) hacia `#services`.
      - Bloque multimedia `.about-media` con la imagen local `assets/img/progamador_persona.jpeg` y texto alternativo descriptivo.
    - **Sección Servicios / Cómo funciona** (`<section id="services" class="section services">`):
      - Contenedor `.container.services-grid` dividido en introducción (`.services-intro`, con badge `.section-badge`, título `#services-heading` y descripción) y lista de servicios (`.services-list`).
      - Tres ítems (`.service-item`) con íconos SVG inline y bloque `.service-content`: **Publicación**, **Analítica** y **Acompañamiento**.
    - **Sección Preguntas frecuentes y boletín** (`<section id="faq" class="section-faq" aria-labelledby="faq-heading">`):
      - Contenedor `.container.faq-grid` con acordeón nativo sin JavaScript (`.faq-list`) compuesto por tres elementos `<details class="faq-item">` y `<summary>` (el primero desplegado por defecto con `open`).
      - Bloque de boletín (`.newsletter-box`) con título `#faq-heading`, descripción y formulario de suscripción estilo píldora (`.pill-form`) accesible con etiqueta `.sr-only`, campo `email` obligatorio y botón `.btn-accent`.
    - **Sección Testimonios** (`<section id="testimonials" class="section-testimonials" aria-labelledby="testimonials-heading">`):
      - Encabezado `.testimonials-header` con badge `.section-badge`, título `#testimonials-heading` e indicadores de carrusel `<nav class="carousel-dots">`.
      - Contenedor `.testimonials-track` con tres tarjetas `<article>` (una destacada `.testimonials-card--featured` y dos `.testimonials-card`) para **Amelia Ortiz**, **Jacobo Restrepo** y **Mariana Quintero**, cada una con retrato local en `<header class="testimonials-author">` y cita en `<blockquote>`.
  - **Pie de página** (`<footer class="site-footer">`):
    - Contenedor `.container.footer-inner` con aviso de copyright (`© 2026 Valhalla`) y navegación secundaria (`.footer-links`) hacia Nosotros (`#about`), Servicios (`#services`), Testimonios (`#testimonials`) y volver arriba (`#home`).
- **Estilos completos y diseño responsive (`css/style.css`)**:
  - **Base y accesibilidad**: variables CSS en `:root`, reset global, tipografía `Inter`, tema oscuro, normalización de elementos (`img`, `svg`, `a`, `ul`, `button`, `input`), foco visible (`:focus-visible`), `.sr-only` y `.skip-link` (con estado `:focus`).
  - **Componentes reutilizables**: `.container` (`max-width: 1140px`), `.section`, `.section-badge`, `.section-title` con tipografía fluida (`clamp()`), `.section-description` y botón `.btn-accent` con transición `:hover`.
  - **Header sticky y menú móvil sin JS**: `.site-header` con `backdrop-filter: blur(10px)`, `.header-inner`, `.brand-logo` y control responsive con `.nav-toggle:checked ~ .site-nav`.
  - **Sección Hero y formularios**: resplandor radial (`.hero-glow`), título fluido (`.hero-title`) y formulario tipo píldora (`.pill-form`) con validación visual nativa (`:not(:placeholder-shown):invalid`).
  - **Secciones de contenido y footer**: grillas para **Nosotros** (`.about-grid`), **Servicios** (`.services-grid` e íconos circulares `.service-icon`), **Preguntas frecuentes** (`.faq-grid`, `.faq-item` y estado `[open]`), carrusel horizontal con `scroll-snap-type: x mandatory` y resaltado `:target` para **Testimonios** (`.testimonials-track`, `.testimonial-card`, `.testimonial-card--featured`, `.carousel-dots`) y pie de página (`.site-footer`, `.footer-inner`, `.footer-links`).
  - **Media queries *mobile-first***:
    - `min-width: 640px`: formulario `.pill-form` en fila integrada y tarjetas de testimonios al `50%`.
    - `min-width: 768px`: navegación horizontal en escritorio, grillas de 2 columnas en `.about-grid`, `.services-grid` y `.faq-grid`, y footer en línea.
    - `min-width: 1024px`: mayor espaciado vertical en `.section` (`5.5rem`) y tarjetas de testimonios al `42%`.

---

## Estructura del proyecto

```text
valhalla-landing-Robert-Jimenez/
├── assets/
│   ├── icons/                       # Directorio reservado para íconos
│   └── img/
│       ├── amelia.jpeg              # Retrato de testimonio (Amelia Ortiz)
│       ├── jacobo.jpeg              # Retrato de testimonio (Jacobo Restrepo)
│       ├── mariana.jpeg             # Retrato de testimonio (Mariana Quintero)
│       └── progamador_persona.jpeg  # Imagen de la sección Nosotros
├── css/
│   └── style.css                    # Variables, componentes, estilos por sección y media queries
├── index.html                       # Estructura HTML semántica completa de la landing
├── PROMPTS.md                       # Registro de prompts utilizados
└── README.md                        # Documentación del proyecto
```

---

## Sistema de diseño base (`css/style.css`)

| Variable | Valor | Uso |
| :--- | :--- | :--- |
| `--color-bg` | `#0D121C` | Fondo principal |
| `--color-surface` | `#1C2333` | Superficies / tarjetas |
| `--color-footer` | `#1E293B` | Fondo del pie de página |
| `--color-accent` | `#D6F98A` | Color de acento principal |
| `--color-text` | `#FFFFFF` | Texto principal |
| `--color-muted` | `#8A93A6` | Texto secundario |
| `--color-on-accent` | `#0D121C` | Texto sobre color de acento |
| `--color-error` | `#FF6B6B` | Estados de error |
| `--font-main` | `'Inter', sans-serif` | Tipografía principal |
| `--radius-pill` | `999px` | Bordes tipo píldora (botones/etiquetas) |
| `--radius-card` | `24px` | Bordes de tarjetas |
| `--border-subtle` | `rgba(255, 255, 255, 0.1)` | Bordes sutiles |

---

## Tecnologías utilizadas

- **HTML5** (estructura semántica y elementos interactivos nativos como `<details>`/`<summary>`)
- **CSS3** (Custom Properties, Flexbox, CSS Grid, Scroll Snap y diseño responsive *mobile-first*)
- **Google Fonts** (`Inter`)
- **Git & GitHub** (control de versiones por ramas)

---

## Flujo de trabajo en Git

Ramas configuradas en el repositorio:

- `main`: rama principal.
- `develop`: rama de integración.
- `feature/semantic-html`: rama activa donde se desarrolla la estructura HTML semántica y la base CSS.

Historial de commits recientes:

1. `chore: initialize repository structure`
2. `feat(html): add semantic landing structure and local svg assets`
3. `feat:nav terminado, sin css`
4. `feat: añadi la primera section de main`
5. `feat: setion de nosotros hecha`
6. `feat: section de servicios hecha`
7. `feat:section faq(preguntas) hecha`
8. `feat:pagina sin css terminada`
9. `feat:añadiendo estilos en css`

---

## Cómo visualizarlo localmente

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Roa1715/valhalla-landing-Robert-Jimenez.git
   cd valhalla-landing-Robert-Jimenez
   ```
2. Cambia a la rama de desarrollo actual si deseas ver los últimos avances:
   ```bash
   git checkout feature/semantic-html
   ```
3. Abre `index.html` directamente en tu navegador o mediante una extensión como **Live Server**.

---

## Próximos pasos

- Verificar consistencia entre clases de `index.html` y `css/style.css`, y realizar pruebas responsive en distintos tamaños de pantalla.
- Maquetar la sección de Precios (`#pricing`, enlazada desde la navegación principal) si forma parte del alcance final.
- Integrar la rama `feature/semantic-html` hacia `develop` y `main` una vez finalizadas las pruebas.

---

## Autor

- **Robert Jiménez** (`Roa1715`)
