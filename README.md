# Página personal de Abel Chuquillanqui

Hecha con la plantilla [al-folio](https://github.com/alshedivat/al-folio) (licencia MIT).


1. En GitHub, crea un repositorio **público** llamado exactamente `ARomuloChuquillanqui.github.io` (sin README ni licencia).
2. Sube el contenido de esta carpeta:
   ```bash
   cd ARomuloChuquillanqui.github.io   # la carpeta que descomprimiste
   git init -b main
   git add -A
   git commit -m "Primera versión de mi página"
   git remote add origin https://github.com/ARomuloChuquillanqui/ARomuloChuquillanqui.github.io.git
   git push -u origin main
   ```
3. En el repositorio: **Settings → Actions → General → Workflow permissions** → marca **Read and write permissions** y guarda.
4. Espera a que termine la acción **Deploy** en la pestaña **Actions** (unos minutos). Se creará la rama `gh-pages`.
5. **Settings → Pages** → en "Branch" elige **gh-pages** (no `main`) y guarda.
6. Tu página quedará en https://aromulochuquillanqui.github.io

## Pendientes (busca "TODO" en los archivos)

- `assets/img/prof_pic.jpg`: reemplázala por tu foto (mismo nombre).
- `_data/socials.yml` y `_data/cv.yml`: tu correo y LinkedIn.
- `assets/pdf/`: sube tu CV compilado como `CV_Abel_Chuquillanqui.pdf` y activa `cv_pdf` en `_data/socials.yml` y `_pages/cv.md`.
- `_projects/*.md`: agrega fotos, diagramas, capturas de simulación y enlaces a GitHub o videos.
- `_news/*.md`: revisa las fechas (algunas son aproximadas).
