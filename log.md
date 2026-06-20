# 📝 Log de Cambios de Código
> Retención: 7 días | Actualizado automáticamente por Hyperlog
> Registra ediciones, refactors, bugfixes y cambios de configuración.

---

## [2026-06-20 11:24] — Refactor

**Archivos:** `src/css/base/tokens.css`, `src/css/base/typography.css`, `src/css/layouts/hero.css`, `src/css/layouts/sections.css`, `src/css/components/footer.css`, `src/css/components/cards.css`, `src/css/components/experience.css`
**Tipo:** Refactor (nomenclatura a español más natural)
**Autor:** Claude

**Qué cambió:**
Renombrado de los valores de las variables `--altura-linea-*` para usar descriptores de tamaño más naturales y uniformes con el resto del sistema (mismo patrón que `--tamano-fuente-xs/sm/base/grande/xl`):
- `--altura-linea-cerrada` → `--altura-linea-pequena` (1.2)
- `--altura-linea-normal`  → `--altura-linea-mediana` (1.6)
- `--altura-linea-suelta`  → `--altura-linea-grande`  (1.8)

Renombradas en `tokens.css` (definiciones) y propagadas en 6 archivos consumidores (typography, sections, hero, footer, cards, experience).

**Verificación:**
`grep altura-linea-(cerrada|normal|suelta)` en `src/`: 0 resultados.

---

## [2026-06-20 11:22] — Refactor + Bugfix

**Archivos:** `js/main.js`, `src/css/base/tokens.css`, `src/css/base/typography.css`, `src/css/layouts/sections.css`, `src/css/components/nav.css`, `src/css/components/buttons.css`, `src/css/components/cards.css`, `src/css/components/experience.css`, `src/css/components/footer.css`
**Tipo:** Refactor + Bugfix
**Autor:** Claude

**Qué cambió:**

1. **Refactor de variables de tipografía (peso → grosor):** Se renombraron las 4 variables CSS `--peso-fuente-*` a `--grosor-fuente-*` por preferencia del usuario. La palabra "grosor" describe mejor el ancho visual del trazo que "peso":
   - `--peso-fuente-normal` → `--grosor-fuente-normal` (400)
   - `--peso-fuente-medio` → `--grosor-fuente-medio` (500)
   - `--peso-fuente-seminegrita` → `--grosor-fuente-seminegrita` (600)
   - `--peso-fuente-negrita` → `--grosor-fuente-negrita` (700)
   - Renombradas en `tokens.css` (definiciones) y propagadas en 7 archivos consumidores (typography, sections, nav, buttons, cards, experience, footer).

2. **Bugfix en `js/main.js`:** Se añadió la llave de cierre `}` que faltaba al final de la función `initNav()` (línea 23). El archivo estaba roto sintácticamente y `node --check` ahora pasa correctamente con código de salida 0. También se eliminó la variable huérfana `const toggle = document.querySelector('.nav__toggle')` ya que no se utilizaba en ningún punto del archivo y el selector no existe en el HTML actual.

**Verificación:**
- `grep peso-fuente` en todo el repo: 0 referencias en código (solo en la entrada anterior del log, conservada como histórico).
- `node --check js/main.js`: exit 0 (sintaxis válida).

---

## [2026-06-20 11:19] — Refactor

**Archivos:** `index.html`, `js/main.js`, `src/css/base/tokens.css`, `src/css/base/typography.css`, `src/css/layouts/hero.css`, `src/css/layouts/sections.css`, `src/css/layouts/grid.css`, `src/css/components/nav.css`, `src/css/components/buttons.css`, `src/css/components/cards.css`, `src/css/components/experience.css`, `src/css/components/footer.css`
**Tipo:** Refactor (nomenclatura a español)
**Autor:** Claude

**Qué cambió:**
Refactor masivo de nomenclatura CSS solicitado por el usuario. Se renombraron **clases descriptivas BEM** a español (manteniendo en inglés las técnicas universales como `nav`, `btn`, `card`, `grid`, `footer`, `hero`, `logo`, `inner`, `meta`) y **todas las variables CSS** a español con estilo compuesto simple (sin preposiciones "de"). Se preservaron intactos los modificadores BEM (`--center`, `--alt`, `--ghost`) y los `data-attributes` (`data-reveal`, `data-reveal-delay`).

**Clases renombradas (BEM descriptivo → español):**
- `nav__link/links` → `nav__enlace/enlaces`
- `hero__title/subtitle/actions/socialmedia/typing/eyebrow` → `hero__titulo/subtitulo/acciones/redes/escribiendo/etiqueta`
- `hero__title-accent` → `hero__titulo-destacado`
- `section__header/title/subtitle/eyebrow` → `section__cabecera/titulo/subtitulo/etiqueta`
- `section__header--center` → `section__cabecera--center`
- `card__tag/title/text/footer` → `card__etiqueta/titulo/texto/pie`
- `timeline__item/date/company/content/role/text` → `timeline__elemento/fecha/empresa/contenido/rol/texto`
- `footer__brand/tagline/nav/heading/link/bottom` → `footer__marca/lema/menu/titulo/enlace/base`

**Variables renombradas (ejemplos representativos):**
- Colores por tono genérico: `--color-sage` → `--color-verde-claro`, `--color-leaf` → `--color-verde`, `--color-teal` → `--color-verde-azulado`, `--color-moss` → `--color-verde-oscuro`, `--color-forest` → `--color-verde-muy-oscuro`, `--color-slate` → `--color-azul-grisaceo`
- Neutros: `--color-white` → `--color-blanco`, `--color-off-white` → `--color-casi-blanco`, `--color-gray-100/600/900` → `--color-gris-claro/gris/gris-oscuro`
- Semánticos: `--color-bg` → `--color-fondo`, `--color-bg-alt` → `--color-fondo-alterno`, `--color-text` → `--color-texto`, `--color-text-muted` → `--color-texto-suave`, `--color-accent` → `--color-acento`, `--color-accent-dark` → `--color-acento-oscuro`, `--color-primary` → `--color-acento-secundario`
- Tipografía: `--font-display` → `--fuente-titulos`, `--font-mono` → `--fuente-mono`, `--font-size-*` → `--tamano-fuente-*`, `--font-weight-normal/medium/semibold/bold` → `--peso-fuente-normal/medio/seminegrita/negrita`
- Línea y letras: `--line-height-tight/normal/loose` → `--altura-linea-cerrada/normal/suelta`, `--letter-spacing-*` → `--espaciado-letras-*`
- Espaciado: `--spacing-*` → `--espaciado-*`
- Bordes: `--border-radius-sm/md/lg/full` → `--radio-borde-pequeno/mediano/grande/completo`
- Sombras: `--shadow-sm/md/lg` → `--sombra-suave/media/fuerte`
- Transiciones: `--transition-ease` → `--transicion-suavizado`, `--transition-duration` → `--transicion-duracion`
- Layout: `--content-width` → `--ancho-contenido`, `--narrow-width` → `--ancho-estrecho`

**Otros ajustes:**
- En `js/main.js` se actualizó la referencia `'.nav__links'` → `'.nav__enlaces'`.
- En `buttons.css` se sustituyó `var(--font-body)` (inexistente) por `var(--fuente-mono)`.
- En `cards.css` se reemplazó el color hardcodeado `#1F2D28` por `var(--color-fondo-alterno)`.
- Se agregó `--color-acento-secundario: #6c63ff` a `tokens.css` (antes era fallback inline en `hero.css`).

**Verificación:**
`grep` final confirma 0 referencias a nombres antiguos de variables y clases. El render visual debe ser idéntico al anterior.

---

## [2026-06-19 17:24] — Cambio de código

**Archivo:** `src/css/base/typography.css`, `src/css/base/tokens.css`, `index.html`
**Tipo:** Style
**Autor:** Claude

**Qué cambió:**
Se integraron las fuentes locales del proyecto en lugar de cargarlas de Google Fonts:
- En `typography.css`, se añadieron las declaraciones `@font-face` para las fuentes locales `Archivo` (variable normal e itálica) e `IBM Plex Mono` (variantes Regular, Italic, Medium, SemiBold y Bold) utilizando rutas relativas correctas a `public/assets/fonts/`.
- En `tokens.css`, se cambiaron las variables `--font-display` y `--font-body` para apuntar a `Archivo`, y se agregó `--font-mono` apuntando a `IBM Plex Mono`.
- En `index.html`, se eliminaron los enlaces `<link>` preconnect y stylesheet externos de Google Fonts.

---

## [2026-06-19 17:12] — Cambio de código

**Archivo:** `index.html`
**Tipo:** Style / Refactor
**Autor:** Claude

**Qué cambió:**
Se reemplazaron todas las referencias a "Habilidades" por "Skills". Esto incluye cambiar los identificadores de sección (de `id="habilidades"` a `id="skills"`), los comentarios del código, las referencias en las etiquetas del menú de navegación y del pie de página (`href="#skills"`), así como el texto visual visible de la sección.

---

## [2026-06-19 17:02] — Cambio de código

**Archivo:** `index.html`
**Tipo:** Feature / Style
**Autor:** Claude

**Qué cambió:**
Se quitó el apartado "Sobre mí" y en su lugar se insertó un nuevo apartado de "Experiencia" diseñado con una línea de tiempo (timeline). Se reestructuró el layout para colocar el apartado "Proyectos" en primer lugar, justo después del Hero, alternando correctamente los colores de fondo de las secciones. Finalmente, se actualizaron todos los enlaces de navegación del nav header y el footer para reflejar estos cambios.

---

## [2026-06-19 17:02] — Cambio de código

**Archivo:** `src/css/main.css`
**Tipo:** Style
**Autor:** Claude

**Qué cambió:**
Se importó el nuevo stylesheet modular `@import './components/experience.css';` para aplicar los estilos del timeline de la sección de experiencia.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/base/tokens.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Se renombraron las variables CSS abreviadas o poco claras por nombres más explícitos y sencillos de entender para mejorar la mantenibilidad y legibilidad del código base:
- `--fs-` se cambió a `--font-size-` (por ejemplo, `--font-size-sm`).
- `--fw-` se cambió a `--font-weight-` (por ejemplo, `--font-weight-semibold`).
- `--leading-` se cambió a `--line-height-`.
- `--tracking-` se cambió a `--letter-spacing-`.
- `--space-` se cambió a `--spacing-`.
- `--radius-` se cambió a `--border-radius-`.
- `--duration` se cambió a `--transition-duration`.
- `--ease-out` se cambió a `--transition-ease`.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/base/typography.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las referencias a las variables CSS de tipografía y espaciado para que correspondan con los nuevos nombres simplificados y explícitos.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/components/buttons.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las referencias a las variables CSS de espaciado, tipografía, bordes y transiciones en el componente de botones.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/components/cards.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las referencias a las variables CSS de espaciado, tipografía, bordes y transiciones en el componente de tarjetas (.card).

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/components/footer.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las referencias a las variables CSS de espaciado, tipografía y transiciones en el componente footer.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/components/nav.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las referencias a las variables CSS de espaciado, tipografía, bordes y transiciones en el componente de navegación (.nav).

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/layouts/grid.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las variables de espaciado a los nuevos nombres simplificados en el layout grid.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/layouts/hero.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las variables de espaciado, tipografía y transiciones a los nuevos nombres simplificados en el layout hero.

---

## [2026-06-19 14:34] — Cambio de código

**Archivo:** `src/css/layouts/sections.css`
**Tipo:** Refactor
**Autor:** Claude

**Qué cambió:**
Actualización de las variables de espaciado, tipografía y línea de altura en el layout de secciones.
