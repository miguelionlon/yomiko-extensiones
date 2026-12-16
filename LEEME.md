# Repositorio de extensiones de Kitsuyomi

Contiene `index.json` (el catálogo) y `apk/` (una extensión por archivo), de manga y de anime.

## Cómo usarlo
1. Sube **el contenido de esta carpeta** (`index.json` y `apk/`) a la raíz de un repositorio **público** de GitHub, en la rama `main`.
2. En Kitsuyomi: Explorar → Extensiones → Repositorios → añade `https://github.com/TU_USUARIO/TU_REPO`
   (la app lo traduce a `https://raw.githubusercontent.com/TU_USUARIO/TU_REPO/main/index.json`).
3. Todas las extensiones salen en «Extensiones de manga» y «Extensiones de anime», con Instalar / Actualizar.

## Actualizar
`python3 scripts/make_repo.py "Kitsuyomi — extensiones de manga y anime"` y copiar de nuevo `repo/index.json` y `repo/apk/` aquí.
Sube la versión (`extVersionCode`) de la extensión que cambies para que la app ofrezca la actualización.
