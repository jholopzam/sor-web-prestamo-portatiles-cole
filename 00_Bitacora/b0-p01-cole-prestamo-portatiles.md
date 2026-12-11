- **Alumno:** Jhoseen lopez zambrano
- **Bloque:** B0 — Prerrequisitos
- **Fase / ejercicio:** Fase 0.8 — Práctica 01
- **Fecha de inicio:** 11/12/2026
- **Fecha de entrega:** 11/12/2026

---

## 🎯 Qué se pedía

En esta práctica tenía que crear desde cero una bóveda de Obsidian llamada `Boveda_HTML_Centro` y dentro un proyecto web con HTML y su propio repositorio Git.

Tenía que crear una página de préstamo de portátiles, guardar tres versiones diferentes utilizando Git y subirlas a GitHub mediante SSH. También tenía que aprender a consultar versiones anteriores, volver a la actual y grabar un vídeo de todo el proceso.

## ⌨️ Comandos y pasos importantes

- `git --version` — comprueba la versión de Git instalada.
- `git config --global user.name` — muestra el nombre configurado para los commits.
- `git config --global user.email` — muestra el correo configurado.
- `ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub` — comprueba que existen las claves SSH.
- `ssh -T git@github.com` — comprueba la conexión SSH con GitHub.
- `pwd` — muestra la carpeta en la que estoy trabajando.
- `git init` — crea un repositorio Git en la carpeta actual.
- `git branch -M main` — establece el nombre de la rama principal como main.
- `git status` — muestra el estado de los archivos.
- `git remote add origin DIRECCION_SSH` — conecta el repositorio local con GitHub.
- `git remote -v` — muestra las direcciones de los repositorios remotos.
- `git add .` — prepara todos los archivos que no estén ignorados.
- `git add RUTA_DEL_ARCHIVO` — prepara un archivo concreto.
- `git diff -- web/index.html` — muestra los cambios de la portada que todavía no se han preparado.
- `git diff --cached --stat` — muestra un resumen de los cambios preparados.
- `git commit -m "MENSAJE"` — guarda una versión en el historial local.
- `git push -u origin main` — sube la primera versión a GitHub y configura el seguimiento de la rama.
- `git push` — sube los siguientes cambios a GitHub.
- `git check-ignore -v RUTA` — comprueba qué regla de `.gitignore` excluye un archivo.
- `git log --oneline` — muestra el historial de commits.
- `git switch --detach CODIGO_PRIMER_COMMIT` — permite visitar una versión anterior.
- `git switch main` — vuelve a la rama principal.

## 🛠️ Qué he hecho

1. Comprobé que Git estaba instalado, que mi nombre y correo estaban configurados y que tenía las claves SSH necesarias para conectarme a GitHub.
    
2. Creé una bóveda nueva llamada `Boveda_HTML_Centro` en Obsidian.
    
3. Dentro creé las carpetas `00_Grabaciones` y `01_Proyecto`, además de las carpetas necesarias para la bitácora y la página web.
    
4. Creé el archivo `.gitignore` para evitar que los vídeos MP4, MKV y MOV se subieran al repositorio.
    
5. Creé `index.html` con el título Préstamo de portátiles y el mensaje de que el Equipo 01 estaba disponible.
    
6. Abrí la página en el navegador para comprobar que funcionaba.
    
7. Inicialicé Git dentro de `01_Proyecto` y cambié el nombre de la rama principal a `main`.
    
8. Creé un repositorio vacío en GitHub llamado `sor-web-prestamo-portatiles-cole` y lo conecté mediante SSH utilizando `origin`.
    
9. Guardé la primera versión de la página con un commit y la subí a GitHub.
    
10. Modifiqué el estado del Equipo 01 para indicar que estaba reservado para mantenimiento. Revisé el cambio con `git diff`, hice otro commit y lo subí.
    
11. Amplié la web creando `normas.html`, `contacto.html` y una carpeta de imágenes con `portatil.png`. También añadí los enlaces correspondientes en la portada.
    
12. Añadí dos vídeos MP4 a la carpeta `videos` y comprobé con `git check-ignore` que Git los ignoraba.
    
13. Preparé individualmente los cuatro archivos de la ampliación, comprobé los cambios y guardé la tercera versión mediante otro commit.
    
14. Consulté el historial, visité el primer commit para comprobar cómo era la página inicialmente y después volví a `main`.
    
15. Comprobé que la web actual funcionaba, que los cambios estaban subidos a GitHub y que el repositorio estaba limpio.
    
16. Finalmente, completé esta bitácora con la información de la práctica y el enlace del vídeo de entrega.

## 🚩 Qué me ha fallado y cómo lo he resuelto

Nada

## 🤔 Respuestas a las preguntas

**1. ¿Por qué** `git init` **se hizo en** `01_Proyecto` **y no en la raíz de la bóveda?**

Porque así Git controla únicamente los archivos del proyecto y no toda la bóveda de Obsidian. De esta manera, la configuración y las grabaciones quedan fuera del repositorio.

**2. ¿Qué mostró** `**git status**` **antes de add, después de add y después de commit?**

Antes de `git add` mostró los archivos nuevos o modificados que todavía no estaban preparados. Después de `git add` mostró los archivos preparados para el siguiente commit. Después de `git commit` mostró que ya no quedaban cambios pendientes.

**3. ¿Por qué creaste un repositorio de GitHub propio y lo conectaste con** `git remote add origin?

Porque necesitaba tener una copia remota del proyecto para guardar y publicar los cambios. Con `git remote add origin` conecté mi repositorio local con el repositorio de GitHub.

**4. ¿Por qué las páginas nuevas aparecen en** `git status` **pero no en** `git diff -- web/index.html`**?**

Porque `git status` muestra los archivos nuevos que Git todavía no sigue, mientras que `git diff -- web/index.html` solamente muestra los cambios de ese archivo respecto al índice. No muestra el contenido de otros archivos nuevos.

**5. ¿Cómo has comprobado que los vídeos existen pero no se van a subir?**

He comprobado que los dos archivos MP4 estaban en la carpeta `web/videos` y he utilizado `git check-ignore -v` para verificar que la regla `.mp4` de `.gitignore` los estaba ignorando.

**6. ¿Qué muestra** `git diff --cached --stat` **después de preparar los cuatro archivos?**

Muestra un resumen de los cuatro archivos preparados para el commit: la portada modificada, la página de normas, la página de contacto y la imagen. También muestra estadísticas de los cambios realizados.

**7. ¿Qué cambia al visitar el primer commit y qué recuperas al volver a** `main`**?**

Al visitar el primer commit vuelve a aparecer la página inicial con el Equipo 01 disponible. Desaparecen los cambios posteriores, como la imagen y los enlaces. Al volver a `main` recupero la versión actual con el estado de mantenimiento, la imagen y las páginas nuevas.

**8. ¿Por qué esta web necesita historial? ¿Qué aportaría GitHub si otro técnico trabajase contigo?**

Porque la web puede cambiar y necesitamos conservar las versiones anteriores para saber qué se ha modificado y recuperar una versión que funcionaba si algo sale mal. GitHub permitiría compartir el proyecto con otros técnicos, consultar los cambios y colaborar en su desarrollo.

**9. Si mañana corriges una errata en** `normas.html`**, ¿qué pasos repites y cuáles no?**

Primero modificaría y guardaría el archivo. Después ejecutaría `git status`, `git diff`, `git add web/normas.html`, `git status`, `git commit -m "Corregir errata en normas"` y `git push`.

No tendría que repetir `git init`, crear otro repositorio en GitHub ni configurar `origin`, porque todo eso ya estaría hecho.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/eSwXOR_CSyE
- **Playlist:** B0.P01 · Cole · Préstamo de portátiles con Git y GitHub https://www.youtube.com/playlist?list=PLCstFXCncFxE
- **Repositorio GitHub de Cole:** https://github.com/jholopzam/sor-web-prestamo-portatiles-cole.git
## 💭 Dudas / a repasar

- (lo que no te ha quedado claro)