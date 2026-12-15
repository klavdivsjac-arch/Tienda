# Crear el APK con GitHub (sin instalar nada)

## Subir archivos (cuenta GitHub: klavdivsjac-arch)
En https://github.com/klavdivsjac-arch/Tienda/upload/main subí, respetando carpetas:
1. `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `twa-manifest.json` (van sueltos en la raíz).
2. El workflow: la ruta debe ser `.github/workflows/apk.yml`. Desde el celular es más fácil crearlo a mano:
   en el repositorio tocá **Add file > Create new file**, en el nombre escribí `.github/workflows/apk.yml` (las barras crean las carpetas) y pegá el contenido de `apk.yml`.

Esperá 1–2 minutos a que GitHub Pages publique los íconos (abrí https://klavdivsjac-arch.github.io/Tienda/icon-512.png y tiene que mostrarse la imagen).

## Generar el APK
1. Repositorio > pestaña **Actions** > **Crear APK** > **Run workflow**.
2. Esperá unos 5–10 minutos. Si sale ✅, entrá a esa ejecución y bajá el archivo **APK** (abajo, en "Artifacts"). Es un .zip con el `app-release-signed.apk`.
3. Si es la primera vez, dentro viene también la carpeta `clave/` con `android.keystore` y `CLAVE_GUARDAR.txt`. **Guardalos en tu Drive**: sin ellos no podés actualizar el mismo APK.
4. Pasalo al teléfono, abrilo y aceptá "Instalar apps desconocidas".

## Notas
- No lo pude probar desde mi entorno. Si el workflow falla, copiame el mensaje de error rojo y lo corrijo.
- Como el sitio está en `klavdivsjac-arch.github.io/Tienda` (no en un dominio propio), la app se abre con una barrita de dirección arriba. Para quitarla hace falta dominio propio.
- El login con Google funciona dentro del APK (usa Chrome por dentro, no el navegador de WhatsApp).
- La app se sigue actualizando sola: al subir un `plataforma.html` nuevo, el APK ya muestra la versión nueva.
