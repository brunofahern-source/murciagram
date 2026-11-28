# MurciaGram — El Pinterest de la Región de Murcia

Plataforma visual de promoción turística desarrollada para la Consejería de Turismo de la Región de Murcia con HTML5 semántico y CSS3 moderno.

## Características técnicas implementadas
- **Arquitectura 100% semántica**: uso exclusivo de `<header>`, `<nav>`, `<aside>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<figcaption>`, `<menu>` y `<footer>`.
- **SEO & Open Graph**: metadatos optimizados para motores de búsqueda y previsualización en redes sociales.
- **Mobile-First con Media Queries Level 4**: sintaxis moderna de rangos (`>=`, `<=`, `>`) sin `min-width` ni `max-width`:
  - **Móvil (`< 600px`)**: columna única con Flexbox.
  - **Tableta (`600px–800px`)**: cuadrícula CSS Grid de 2 columnas.
  - **Escritorio (`> 800px`)**: CSS Grid avanzado con `aside` fijo (`260px`) y galería Flexbox fluida.
  - **Impresión (`@media print`)**: hoja optimizada en blanco y negro con ocultación de elementos no imprimibles y URLs visibles.
- **UI/UX estilo Pinterest**: overlay reactivo al hover/foco con curvas `cubic-bezier`, oscurecimiento de imagen, enlace oficial al municipio y estado permanente de "Me gusta" mediante selectores de estado CSS (`:checked` / `:has()`), preparado con clases `.is-liked` y `order` para la integración futura con JavaScript.
- **Rendimiento**: imágenes adaptables mediante `<picture>` y carga diferida con `loading="lazy"`.

## Automatización de imágenes (ImageMagick + VS Code)
1. Instala [ImageMagick](https://imagemagick.org/) y asegúrate de que el comando `magick` esté en tu `PATH`.
2. Coloca las fotografías originales en `/assets/raw` (ej. `murcia.jpg`, `cartagena.jpg`, `lorca.jpg`, `caravaca.jpg`, `aguilas.jpg`, `mazarron.jpg`).
3. Ejecuta la tarea de VS Code con `Ctrl + Shift + B` (`Optimizar imágenes MurciaGram`).
4. Las versiones optimizadas (`*-mobile.jpg` a 400px y `*-desktop.jpg` a 1000px) se exportarán automáticamente a `/assets/img`.

## Despliegue
Accesible en producción a través de GitHub Pages: `https://tu-usuario.github.io/murciagram/`