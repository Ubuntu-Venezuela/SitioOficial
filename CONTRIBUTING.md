# Contribuir a Ubuntu Venezuela

## Probar cambios con una vista previa

Las vistas previas se publican en GitHub Pages desde tu propio fork. Son públicas: publica únicamente contenido que pueda estar disponible públicamente. Cada fork puede alojar una vista previa activa; si necesitas probar varios PR al mismo tiempo, usa forks separados.

1. Sincroniza tu fork con `Ubuntu-Venezuela/Ubuntu-Venezuela.github.io` para incluir el workflow de GitHub Pages.
2. En tu fork, abre **Settings → Actions → General** y habilita GitHub Actions. En **Settings → Pages**, selecciona **GitHub Actions** como origen de publicación. Pages debe estar habilitado para el fork.
3. Crea o actualiza tu rama del PR y súbela al fork:

   ```bash
   git push fork nombre-de-la-rama
   ```

4. En tu fork, abre **Actions**, selecciona la ejecución de **Publish GitHub Pages** correspondiente a esa rama y copia la URL `page_url` que aparece en el resumen del trabajo.
5. Pega esa URL en un comentario del PR abierto contra `Ubuntu-Venezuela/Ubuntu-Venezuela.github.io`. El workflow no comenta automáticamente en el PR.
6. Para actualizar la vista previa, sube otro commit a la misma rama del fork. La nueva publicación reemplaza la vista previa anterior de ese fork.

El sitio principal `Ubuntu-Venezuela.github.io` se publica en la raíz de su dominio. En un fork, la vista previa se publica bajo la ruta del repositorio (por ejemplo, `/Ubuntu-Venezuela.github.io/`). No configures `beta.ubuntu.org.ve` como dominio personalizado en tu fork; el archivo `CNAME` del repositorio no configura Pages por sí solo.
