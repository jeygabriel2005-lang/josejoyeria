# Aurea — Joyería & Relojería

Página web estática (una sola página, HTML + CSS + JS en un único archivo) para una tienda de joyería y relojería con estética neutra y atemporal.

## Estructura

```
.
├── index.html      # La página completa (estilos y scripts incluidos)
├── .nojekyll       # Evita que GitHub Pages procese el sitio con Jekyll
└── README.md
```

## Cómo publicarlo en GitHub Pages

1. Entra a **github.com** y crea un repositorio nuevo.
   - Si quieres que la URL sea `https://TU-USUARIO.github.io`, llama al repositorio **exactamente** `TU-USUARIO.github.io`.
   - Si no, dale cualquier nombre (por ejemplo `aurea-web`) y se publicará en `https://TU-USUARIO.github.io/aurea-web`.
2. Sube el contenido de este ZIP al repositorio:
   - Arrastra los archivos (`index.html`, `.nojekyll`, `README.md`) a la web de GitHub, **o**
   - Clona el repo en tu PC, copia los archivos dentro y haz:
     ```
     git add .
     git commit -m "Página web joyería"
     git push
     ```
3. Ve a **Settings → Pages** del repositorio.
4. En **Build and deployment → Source**, selecciona **Deploy from a branch**.
5. En **Branch**, elige `main` (o `master`) y carpeta `/ (root)`. Guarda.
6. Espera 1–2 minutos. Tu página estará online en la URL que aparece arriba en esa misma sección.

## Personalización rápida

Edita `index.html` con cualquier editor de texto (VS Code, Sublime, Notepad…) y busca estos valores para cambiarlos por los tuyos:

- **Nombre de la marca:** busca `Aurea` y reemplázalo.
- **Colores:** en el bloque `:root` al inicio del `<style>` están las variables `--bg`, `--accent`, `--ink`, etc.
- **Textos:** hero, historia, datos de contacto (taller, teléfono, email, horario).
- **Imágenes:** cada `<img>` usa una URL de Unsplash. Sustituye el `src` por la URL de tu propia foto (puedes subirlas al propio repo y usar rases como `images/mi-foto.jpg`).
- **Productos:** dentro de la sección `#piezas`, cada `<article class="product">` es una tarjeta. Duplica o borra las que necesites.

## Notas

- El formulario de contacto es **demostrativo**: muestra un mensaje de agradecimiento pero no envía nada (GitHub Pages no tiene backend). Para recibir mensajes reales usa un servicio como [Formspree](https://formspree.io) y cambia el `action` del `<form>`.
- Las imágenes se cargan desde Unsplash (CDN). Si prefieres que todo viva en tu repo, descárgalas y guárdalas en una carpeta `images/`.
