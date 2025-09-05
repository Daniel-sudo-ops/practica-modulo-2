# Práctica Módulo 2 — Daniel

Proyecto en **un único archivo HTML** con navegación por secciones:
- Inicio
- Detalle
- Portfolio

## Ver online (GitHub Pages)
Una vez subido al repositorio y activado Pages, tu URL será:
**https://Daniel-sudo-ops.github.io/practica-modulo-2/**

## Cómo ver en local
Abre `index.html` haciendo doble clic en Windows. No necesita nada más.

## Publicar en GitHub Pages
1. Crea un repositorio público llamado `practica-modulo-2` en tu cuenta **Daniel-sudo-ops**.
2. Sube `index.html` y `README.md` (puedes hacerlo desde la web de GitHub o con Git).
3. En GitHub: **Settings → Pages** → Source: `main` y Folder: `/ (root)`.
4. Tu web quedará publicada en: **https://Daniel-sudo-ops.github.io/practica-modulo-2/**

## Subir con Git (opción en Windows con Git Bash)
```bash
cd "C:/ruta/a/practica-modulo-2-repo"
git init
git add .
git commit -m "Publicar práctica módulo 2 (archivo único)"
git branch -M main
git remote add origin https://github.com/Daniel-sudo-ops/practica-modulo-2.git
git push -u origin main
```

## Notas
- El proyecto es estático: todo el CSS e imágenes SVG están embebidos en `index.html`.
- Si ves una página en blanco en Pages, revisa que el archivo se llame **index.html** y que Pages apunte a `/(root)`.
