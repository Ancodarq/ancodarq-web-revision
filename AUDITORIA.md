# Auditoría de cambio visual

## Filtros del catálogo de proyectos

| Estado | Color anterior | Color final | Contraste anterior sobre blanco | Contraste final sobre blanco |
| --- | --- | --- | --- | --- |
| Inactivo | `neutral-600` (`#525252`) | `neutral-700` (`#404040`) | 7,81:1 | 10,37:1 |
| Activo | Negro (`#000000`) | Negro (`#000000`) | 21:1 | 21:1 |

El filtro activo conserva el subrayado. El filtro «OBRAS EN EJECUCIÓN» conserva su rojo propio (`#B51817`).

### Otros textos pequeños del sitio

- `#525252` (`neutral-600`, 7,81:1 sobre blanco). Enlaces de certificaciones en la portada, enlace de vuelta al catálogo y etiquetas de la ficha de proyecto, texto del selector de archivo del CV y línea legal del pie.
- `#737373` (`neutral-500`, 4,74:1 sobre blanco). Etiquetas de sección como «PROYECTOS», «ABOUT» y «SERVICIOS», números de servicios, navegación del encabezado, rótulos de detalles adicionales y de proyecto anterior y siguiente, textos de proyectos sin fotos, enlaces secundarios de la portada y de Nosotros, y textos auxiliares de Contacto y Trabaja con nosotros.

### Verificación de la entrega

- Tailwind CSS 3.4.17 regeneró `css/tailwind.css` con las fuentes de compilación del checkout vecino `web`. El resultado es idéntico byte a byte, por lo que conserva todas las clases existentes y ya incluye `text-neutral-700`.
- En Chrome a 1440 px y 390 px, los seis filtros se ven completos. Se verificaron el gris de los inactivos y el negro y el subrayado de «TODOS» y de «REFORMAS» al seleccionarlos. También se probaron el visor de galería, el menú móvil y el control de pausa del carrusel.
- Se regeneró `entrega-it/` con 798 archivos. Los 80 URL del sitemap respondieron HTTP 200, al igual que `404.html` al solicitarlo directamente, `robots.txt`, `sitemap.xml` y el PDF. La revisión de páginas y galerías se completó sin rutas locales rotas ni peticiones externas. El catálogo conserva 78 registros, con 71 fichas publicadas.
