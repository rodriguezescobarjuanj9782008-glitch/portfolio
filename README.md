# 💼 Portfolio — Juan Jesús Rodríguez Escobar

Este es el proyecto del portfolio personal de **Juan Jesús Rodríguez Escobar**, Desarrollador Full Stack. El sitio web destaca por un diseño moderno, minimalista, de alto rendimiento y con una arquitectura modular CSS limpia.

---

## 🚀 Características Principales

- **Diseño Responsive & Fluid**: Adaptado para todo tipo de pantallas (móviles, tablets y ordenadores).
- **CSS Modular**: Estructura organizada por módulos (base, layouts y componentes) sin depender de frameworks pesados como TailwindCSS o Bootstrap, manteniendo el rendimiento al máximo.
- **Interactividad Fluida**: Animaciones de scroll reveal nativas con `IntersectionObserver`, respetando las preferencias de reducción de movimiento del usuario (`prefers-reduced-motion`).
- **Navegación Dinámica**: Menú de navegación responsive con efecto traslúcido y cambio de estilo dinámico al hacer scroll.
- **Rendimiento y SEO**: Optimizado con fuentes de Google Fonts cargadas de forma eficiente, semántica HTML5 adecuada y meta descripciones completas.

---

## 🛠️ Tecnologías Utilizadas

- **Core**: HTML5 y JavaScript (ES6+).
- **Estilos**: CSS3 con Variables CSS avanzadas e imports modulares.
- **Interactividad**: Vanilla JS nativo (sin dependencias de librerías externas).

---

## 📁 Estructura del Proyecto

El proyecto sigue una estructura limpia y fácil de mantener:

```text
portfolio/
├── js/
│   └── main.js           # Lógica de navegación e interactividad (Scroll Reveal)
├── src/
│   └── css/
│       ├── base/         # Reset, tokens globales y tipografía
│       ├── components/   # Estilos de botones, tarjetas, menú nav y pie de página
│       ├── layouts/      # Grid, secciones y estructura del Hero
│       └── main.css      # Archivo index que importa todos los archivos CSS
├── index.html            # Estructura principal del sitio web
└── README.md             # Documentación del proyecto (este archivo)
```

---

## 💻 Desarrollo Local

Para visualizar y trabajar en el proyecto localmente, simplemente abre el archivo `index.html` en cualquier navegador web o utiliza una extensión de servidor local como *Live Server* en tu editor de código preferido.

---

## 📝 Registro de Cambios (Hyperlog)

El proyecto cuenta con un sistema de registro de cambios automático (`.md` logs) ubicado en la raíz del proyecto para realizar un seguimiento continuo del desarrollo:
- [log.md](file:///home/juanjesus/work/repos/portfolio/log.md): Historial de cambios y refactorizaciones de código.
- [add.md](file:///home/juanjesus/work/repos/portfolio/add.md): Historial de nuevos archivos añadidos.
