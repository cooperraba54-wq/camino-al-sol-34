# Camino al Sol — Proyecto Android (APK) con efecto 4D

Este proyecto convierte el juego en un **APK real para Android** usando Kotlin + WebView + permisos de **notificaciones** y **superposición** (`SYSTEM_ALERT_WINDOW`).

## Qué hace la app real
1. Abrís el juego 2D normal (`game.html`).
2. Al tocar la estrella del final, la pantalla se glitchea y Android **te saca a tu pantalla de inicio real**.
3. Un segundo y medio después te llega la notificación real **«Abreme»**.
4. Al tocarla, se abre `EyeActivity` con el ojo que sigue tu dedo.
5. Después se activa `OverlayHandsService`, que dibuja las manos **ENCIMA de tu pantalla real de Android**, simula apretar el botón de salir (`CATEGORY_HOME`), mueve las manos, vuelve a abrir la app y finalmente la cierra (`finishAndRemoveTask()`).

## Cómo compilar el APK gratis solo con el celular (sin PC)
1. Creá una cuenta o iniciá sesión en **github.com** desde el navegador de tu celu.
2. Creá un repositorio nuevo llamado `camino-al-sol`.
3. Subí todos los archivos y carpetas de este `.zip` manteniendo la misma estructura (incluida la carpeta oculta `.github/workflows/build-apk.yml`).
4. Entrá a la pestaña **Actions** de tu repositorio en GitHub.
5. Tocá **Compilar APK Camino al Sol** -> **Run workflow** (o ya arranca solo al subir los archivos).
6. Cuando termine (unos 2 minutos), bajá hasta **Artifacts** y descargá **`CaminoAlSol-APK`**.
7. Descomprimí el archivo descargado y tocá **`app-debug.apk`** para instalarlo en tu Android.
8. Al abrirla por primera vez, aceptá el permiso de **Notificaciones** y activá **Mostrar sobre otras apps** si querés ver las manos encima del escritorio real.
