# Portfolio personal

Portfolio web estático, adaptable a dispositivos móviles y escrito en español. Está construido con HTML, CSS y JavaScript, sin dependencias ni proceso de compilación.

## Personalización

Antes de publicarlo, busca y reemplaza en `index.html`:

- `Tu Nombre` y la inicial de la marca.
- `Tu ciudad, País`.
- `hola@tudominio.com`.
- `tu-usuario` en los enlaces de GitHub y LinkedIn.
- Los textos, tecnologías y proyectos de ejemplo por tu experiencia real. Las tres tarjetas actuales son solo demostraciones visuales.

También puedes ajustar los colores y tipografías al inicio de `styles.css`.

## Vista previa local

Abre `index.html` en el navegador o ejecuta desde esta carpeta:

```bash
python3 -m http.server 8000
```

Luego visita <http://localhost:8000>.

## Publicar en GitHub

1. Crea un repositorio público vacío llamado `my-portfolio` en la cuenta `publico` (sin generar README ni `.gitignore`).
2. Desde esta carpeta, conecta el remoto y sube la rama `main`:

   ```bash
   git remote add origin https://github.com/publico/my-portfolio.git
   git push -u origin main
   ```

3. Para publicarlo con GitHub Pages, abre **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`, y guarda.
