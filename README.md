# Guía de Uso y Personalización - Plantilla Aureum Barber

¡Felicidades por adquirir esta plantilla web premium para Barberías y Peluquerías! Este diseño ha sido desarrollado con estándares modernos, garantizando un aspecto sofisticado (fondos oscuros, acentos dorados y estilo cartelera clásica) y una experiencia fluida e interactiva en dispositivos móviles y de escritorio.

---

## 📂 Estructura de Archivos para Publicar

Para subir el sitio web a producción (por ejemplo, en servicios como Netlify, Vercel, GitHub Pages o un hosting tradicional como Hostinger), solo necesitás subir los siguientes archivos y carpetas:

```text
├── plantilla.html     <-- Cambiar el nombre a "index.html" para que sea la página principal
├── css/
│   └── style.css      <-- Estilos optimizados y compilados (no modificar este archivo directamente)
└── README.md          <-- Esta guía explicativa
```

---

## 📝 Guía de Comentarios en el Código HTML

Para facilitarle la edición a tus clientes sin conocimientos en código, el archivo `plantilla.html` contiene **comentarios explicativos estructurados y numerados en español**. Pueden abrir el archivo con cualquier bloc de notas o editor y buscar las siguientes secciones para personalizar la web de inmediato:

### 🔍 Secciones de Edición Rápida en el Código:

*   **Sección 1. CONFIGURACIÓN SEO Y PESTAÑA** (Líneas 4-11):
    *   *Qué cambiar:* El título del sitio web en la etiqueta `<title>` y la descripción del negocio en el meta descriptor.
*   **Sección 2. MENÚ DE NAVEGACIÓN Y LOGO** (Líneas 23-45):
    *   *Qué cambiar:* El nombre comercial del logo y las palabras del menú si se quiere renombrar alguna sección.
*   **Sección 3. SECCIÓN HERO (Presentación)** (Líneas 70-109):
    *   *Qué cambiar:* El título principal de bienvenida, el subtítulo explicativo, el texto de los botones principales y el recuadro de estadísticas cuantitativas de la barbería.
*   **Sección 4. MENÚ DE SERVICIOS Y TARIFAS** (Líneas 144-245):
    *   *Qué cambiar:* Los textos, descripciones y precios de cada corte de cabello, perfilado de barba o tintura.
*   **Sección 5. EL EQUIPO / PROFESIONALES** (Líneas 264-325):
    *   *Qué cambiar:* El nombre de los barberos, sus cargos, la biografía corta, sus especialidades y los enlaces a sus redes sociales.
*   **Sección 6. GALERÍA DE TRABAJOS (Feed de Fotos)** (Líneas 339-390):
    *   *Qué cambiar:* Los enlaces a las imágenes en formato cuadrícula.
*   **Sección 7. CONTACTO, HORARIOS Y UBICACIÓN** (Líneas 400-475):
    *   *Qué cambiar:* Los horarios de lunes a sábados, la dirección escrita, el link de WhatsApp y la dirección URL del mapa embebido de Google Maps.
*   **Sección 8. PIE DE PÁGINA (Footer)** (Líneas 485-508):
    *   *Qué cambiar:* Las redes sociales generales de la barbería.
*   **Sección 9. PROGRAMACIÓN JAVASCRIPT** (Líneas 535-555):
    *   *Qué cambiar:* La lista de imágenes ampliables (`galleryImages`) para que correspondan exactamente con las URLs que se configuren en la galería visual.

---

## 🛠️ Instrucciones paso a paso para el Cliente

### 1. Renombrar el archivo principal
Para que los servidores web reconozcan la plantilla como la página de inicio, renombrá el archivo `plantilla.html` a `index.html`.

### 2. Modificar Servicios y Precios
Buscá la sección 4 y editá el nombre y precio dentro de cada bloque de servicio. Por ejemplo:
```html
<span class="font-display font-medium text-lg text-zinc-200">Corte Clásico</span>
...
<span class="font-display font-bold text-lg text-amber-500">$3.500</span>
```

### 3. Cambiar Fotos del Equipo y de la Galería
Esta plantilla utiliza imágenes de alta definición alojadas en **Unsplash**, permitiendo que cargue inmediatamente sin requerir una carpeta de imágenes local pesada.
*   **Para el equipo (Sección 5)**: Busca las etiquetas `<img src="https://images.unsplash.com..." ...>` y reemplaza la URL por la foto del estilista.
*   **Para la galería (Sección 6 y Sección 9)**: Cambiá las URLs de las fotos en el HTML (Sección 6) y también en la lista de JavaScript (Sección 9) para que coincidan cuando el usuario amplíe la imagen (Lightbox).
*   *Nota:* Si querés usar imágenes locales propias, guárdalas en una carpeta llamada `img` y enlázalas como `src="./img/foto.jpg"`.

### 4. Configurar el Mapa de Google Maps (Sección 7)
Reemplazá el enlace `src` del `iframe` de Google Maps con el de tu propio local:
1. Ve a [Google Maps](https://maps.google.com).
2. Busca la dirección física de la barbería.
3. Haz clic en **Compartir** -> **Incorporar un mapa**.
4. Copia únicamente la URL que aparece dentro de `src="..."` y pégala en el código.
5. *Tip de Diseño:* Deja intactos los filtros oscuros de estilo (`style="border:0; filter: grayscale(1) invert(0.9) contrast(1.1) brightness(0.8);"`) para que el mapa siga luciendo estético y a tono con la paleta oscura de la web.

---

## 📞 Enlazar Botones a WhatsApp o Redes Sociales

Por defecto, los botones de "Reservar Turno" y "Contactar" de la plantilla desplazan la página suavemente hasta la sección de **Contacto** en el pie de página. 

Si deseas que al hacer clic se abra directamente un chat de WhatsApp con el negocio, puedes cambiar el enlace del botón en el archivo HTML muy fácilmente:

### Configurar WhatsApp Directo:
1. Busca el botón en el código HTML. Por ejemplo, en la sección Hero (Línea 109):
    ```html
    <a href="#contacto" class="w-full sm:w-auto px-8 py-4 bg-gradient-to-r from-amber-500 ...">
        <span>Reservar Turno</span>
        <i data-lucide="phone" ...></i>
    </a>
    ```
2. Cambia el atributo `href="#contacto"` por la URL de WhatsApp del local, incluyendo el código de país (sin el signo `+` ni espacios). Por ejemplo:
    ```html
    href="https://wa.me/541123456789?text=Hola!%20Quiero%20reservar%20un%20turno%20en%20Aureum%20Barber."
    ```
3. Se puede aplicar el mismo cambio al botón de "Contactar" en la barra de navegación (Línea 44) o al botón inferior en el menú de servicios.
