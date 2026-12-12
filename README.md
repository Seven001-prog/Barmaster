# BARMASTER

Aplicación web instalable (PWA) para recetas, técnicas y herramientas de coctelería.

## Publicar con GitHub Pages

1. Entra en **Settings → Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)`.
4. Pulsa **Save** y espera a que GitHub complete la publicación.
5. Abre la URL que indique Pages en Chrome o Brave para Android y selecciona **Instalar aplicación** o **Añadir a pantalla de inicio**.

## Archivos principales

- `index.html`: aplicación BARMASTER.
- `manifest.json`: identidad y configuración de instalación.
- `service-worker.js`: caché de archivos para uso sin conexión después de la primera carga.
- `icons/icon.svg`: icono vectorial.

## Datos guardados

El almacenamiento local del Artifact original de Claude y el del sitio de GitHub Pages son independientes. Los favoritos, historial, Mi bar y recetas propias no se transfieren automáticamente entre ambos. Conserva el Artifact original como respaldo.
