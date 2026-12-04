# ANCODARQ | ESCUADRA

## Servir la web

Sirve la carpeta `entrega-it/` como raíz de un servidor HTTP estático. Para una prueba local desde esa carpeta, puedes ejecutar `python -m http.server 8000 --bind 127.0.0.1` y abrir `http://127.0.0.1:8000/`. Las rutas de sección usan su `index.html`. La ficha de proyecto usa `proyectos/detalle.html?slug=…`. El servidor debe conservar las consultas de la URL y servir `404.html` con estado HTTP 404 para rutas inexistentes.

- Los HTML de raíz y de cada sección contienen las páginas. `robots.txt` y `sitemap.xml` apuntan a `https://ancodarq.com`.
- `css/` contiene estilos propios y Tailwind compilado. `js/` contiene la navegación compartida, el catálogo y su renderizado.
- `assets/fonts/`, `assets/logos/` y `assets/documentos/` contienen las fuentes licenciadas, la marca y los PDF. `assets/home/` y `assets/proyectos/` contienen las imágenes, las variantes responsivas y los manifiestos JSON de las galerías.

## Regenerar el CSS

Desde la raíz del código fuente, ejecuta el CLI de Tailwind CSS 3.4.17. El comando usa la configuración y las clases de los HTML y de las plantillas en `js/`. [CLI oficial de Tailwind CSS 3.4.17](https://github.com/tailwindlabs/tailwindcss/releases/tag/v3.4.17).

~~~sh
tailwindcss -c tailwind.config.cjs -i css/tailwind.input.css -o css/tailwind.css --minify
~~~

La web estática carga `css/tailwind.css` y `css/styles.css`. Los TTF locales y sus licencias están en `assets/fonts/`. Tailwind y su configuración solo se necesitan para regenerar el CSS desde el código fuente.

## Cookies

`cookies/index.html` contiene la página enlazada desde el pie compartido en `js/main.js` y desde los textos legales. El código de la web carece de gestor de consentimiento, analítica, widgets de redes y escrituras de cookies o almacenamiento web identificadas. Fuentes, estilos y fotos se sirven localmente. LinkedIn e Instagram son enlaces de salida. IT debe inventariar las cookies técnicas efectivas y completar la configuración y el texto de cookies conforme a las tecnologías que active.

## Formularios

Los formularios son HTML y están preparados con el botón deshabilitado y sin `action` ni receptor. `css/styles.css` y `js/main.js` se comparten con el resto de páginas. Conectar los receptores HTTPS, habilitar el envío, validar en servidor y devolver confirmaciones y errores accesibles.

| Formulario | Codificación y campos |
| --- | --- |
| `contacto/index.html` | `POST` con `application/x-www-form-urlencoded`. Obligatorios `contact_name`, `contact_email`, `contact_message` y `contact_privacy_accepted`. Opcionales `contact_phone`, `contact_company` y `contact_subject`. El correo corporativo figura como alternativa visible. |
| `trabaja-con-nosotros/index.html` | `POST` con `multipart/form-data`. Obligatorios `application_full_name`, `application_email`, `application_phone`, `application_profile`, `application_cv` y `application_privacy_accepted`. Opcional `application_cover_letter`. El validador inline admite un PDF de hasta 5.000.000 bytes. |

Las casillas obligatorias envían `accepted` y enlazan a `privacidad/`. La validación HTML comprueba obligatoriedad, formato de correo y longitud. El receptor de candidaturas debe comprobar el contenido y tamaño real del PDF, así como aplicar las condiciones de acceso, almacenamiento y conservación acordadas con la empresa.
