# 📝 Log de Cambios de Código
> Retención: 7 días | Actualizado automáticamente por Hyperlog
> Registra ediciones, refactors, bugfixes y cambios de configuración.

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
