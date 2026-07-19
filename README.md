# Óptica J&C — Sitio Web

> **"Vé donde quieras"**

Sitio web corporativo desarrollado para el emprendimiento **Óptica J&C**, un servicio de salud visual con más de 16 años de experiencia que ofrece atención a domicilio en Santiago, operativos a terreno para empresas e instituciones, venta online asistida y envíos a todo Chile.

## Sitio publicado

**https://optica-jyc.netlify.app**

## Descripción del proyecto

El objetivo del proyecto fue construir una presencia digital para un emprendimiento que hasta ahora operaba únicamente a través de redes sociales y WhatsApp. El sitio funciona como catálogo de productos y canal de contacto directo, resolviendo tres necesidades concretas del negocio:

1. **Mostrar el catálogo completo** — más de 180 variedades de armazones y lentes que antes solo se compartían por mensajería.
2. **Explicar el modelo de atención** — el negocio no tiene local físico, por lo que era clave comunicar con claridad las modalidades de servicio (domicilio, terreno, envíos).
3. **Facilitar el contacto** — enlace directo a WhatsApp con mensaje predefinido, formulario de contacto y acceso a las cuatro redes sociales del emprendimiento.

## Estructura del sitio

| Página | Contenido |
|---|---|
| `index.html` | Página principal: banner hero, servicios, sección parallax con el slogan, quiénes somos (misión y visión), catálogo destacado, garantías y respaldo, formulario de contacto y footer |
| `page-gallery.html` | Catálogo completo de productos con galería de 152 fotografías reales del emprendimiento, generada dinámicamente con JavaScript |

## Tecnologías utilizadas

- **HTML5** — estructura semántica del contenido
- **CSS3** — hoja de estilos personalizada (`css/jyc-custom.css`) sobre la base del template
- **JavaScript** — generación dinámica de la galería de productos
- **Bootstrap 4** — sistema de grillas, navbar responsivo, formularios y clases utilitarias
- **Template ASSAN v3.8** (variante Beauty Spa) — base estructural del diseño
- **Google Fonts** — Playfair Display (títulos) y Lato (cuerpo de texto)
- **dzsparallaxer** — efecto parallax de la sección del slogan

## Decisiones de diseño

**Identidad visual.** Se definió una paleta corporativa de dos colores: azul petróleo `#0E4D5F` como color primario y beige crema `#E8D5C0` como secundario, tomados del logotipo del emprendimiento. La tipografía combina Playfair Display con serifas para los títulos, que aporta un carácter elegante y profesional acorde al rubro óptico, con Lato sin serifas para el cuerpo, priorizando la legibilidad.

**CSS en capa adicional.** En lugar de modificar el `style.css` original del template, se creó un archivo `jyc-custom.css` que sobrescribe selectivamente los valores necesarios. Esto mantiene íntegro el sistema de estilos base y permite ajustar la identidad visual sin riesgo de romper el framework.

**Reemplazo del Revolution Slider.** El template incluía un slider que requiere licencia comercial. Se sustituyó por un banner hero estático construido con componentes nativos de Bootstrap 4, eliminando la dependencia y sus errores de consola asociados.

**Galería dinámica con JavaScript.** El catálogo completo se genera en tiempo de ejecución a partir de un array definido en `js/catalogo.js`. Agregar o quitar productos requiere únicamente actualizar ese array y el archivo de imagen correspondiente, sin tocar el HTML.

**Optimización de imágenes.** Las fotografías originales del emprendimiento, tomadas con teléfono, pesaban entre 5 y 6 MB cada una. Se redimensionaron a un ancho máximo de 1400 px con compresión JPEG progresiva de calidad 82, reduciendo la carpeta de imágenes de 324 MB a 23 MB — un 93% menos — sin pérdida perceptible de calidad en pantalla. Sin esta optimización el catálogo de 152 imágenes habría resultado inutilizable en conexiones móviles.

**Contacto flotante.** Se incorporó un botón fijo de WhatsApp con mensaje predefinido, visible en ambas páginas y posicionado en el extremo inferior izquierdo para no interferir con el botón de retorno al inicio del template.

## Estructura de archivos

```
optica_jyc/
├── bootstrap/           Framework Bootstrap 4 compilado
├── bower_components/    Dependencias del template
├── css/
│   ├── style.css        Estilos base del template
│   ├── jyc-custom.css   Estilos personalizados de Óptica J&C
│   └── plugins/         Estilos de plugins
├── dzsparallaxer/       Plugin de efecto parallax
├── et-line-font/        Fuente de iconos
├── images/
│   ├── lentes/          152 fotografías del catálogo
│   ├── logo_jyc.jpg     Isotipo
│   └── ...
├── js/
│   ├── catalogo.js      Array de imágenes de la galería
│   └── plugins/         Scripts del template
├── linearicons/         Fuente de iconos
├── index.html           Página principal
└── page-gallery.html    Catálogo completo
```

## Responsividad

El sitio fue verificado en tres resoluciones de referencia:

- **375 px** — móvil, con menú hamburguesa y galería en dos columnas
- **768 px** — tablet
- **1200 px** — escritorio, con galería en cuatro columnas

## Datos de contacto del emprendimiento

- **Correo:** opticajyc@gmail.com
- **WhatsApp:** +56 9 2755 0322
- **Instagram:** [@optica_jyc](https://www.instagram.com/optica_jyc)
- **TikTok:** [@opticajyc](https://www.tiktok.com/@opticajyc)
- **Threads:** [@optica_jyc](https://www.threads.com/@optica_jyc)
- **Facebook:** [Óptica J&C](https://www.facebook.com/profile.php?id=61587900249837)

## Contexto académico

Proyecto desarrollado para la asignatura **Diseño Web** — Examen Final.

- **Autor:** Mauricio Antonio Abarca Rodríguez
- **Docente:** Carolina Desiree Tapia Bahamonde
- **Año:** 2026
