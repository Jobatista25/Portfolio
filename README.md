# Portafolio de Proyectos · Jorge Batista, MBA

Sitio web **estático** (HTML + CSS + JS, sin dependencias ni compilación) con 50 proyectos de gestión.
Paleta corporativa: azul marino, azul, celeste y verde azulado.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `portafolio`).
2. Sube `index.html` y este `README.md` a la raíz del repositorio.
3. Ve a **Settings → Pages**.
4. En *Build and deployment* elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. En 1–2 minutos estará en `https://TU-USUARIO.github.io/portafolio/`.

## Personalizar
Abre `index.html` y edita:
- **Contacto:** objeto `CONFIG` al inicio del `<script>` (correo, LinkedIn, GitHub). Si queda vacío, no se muestra.
- **Proyectos:** arreglo `PROJECTS` (nombre, descripción, programa, rol, herramientas y métricas `[hitos, entregables, artefactos]`).
- **Colores:** variables CSS en `:root` (`--navy`, `--blue`, `--sky`, `--teal`, `--mint`).
