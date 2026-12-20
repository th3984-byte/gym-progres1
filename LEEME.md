# Diario de gym: cómo conseguir el APK

## Opción A: sin instalar nada (GitHub)
1. Crea una cuenta en github.com y un repositorio nuevo (privado vale).
2. Sube todo el contenido de esta carpeta, incluida la carpeta oculta .github.
3. Ve a la pestaña Actions, elige "Crear APK" y pulsa Run workflow.
4. Espera unos 5 minutos. Dentro de la ejecución, en Artifacts, descarga diario-gym-apk.
5. Descomprime, pasa app-debug.apk al móvil y ábrelo (Android te pedirá permitir instalar apps desconocidas).

## Opción B: en tu ordenador
Necesitas Node 18 o superior, Java 17 y Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android
En Android Studio: Build > Build APK(s).

## Notas
- Los datos se guardan en el propio teléfono. Si desinstalas la app, se pierden.
- Para cambiar la app, edita www/index.html y vuelve a generar el APK.
- Exportar: en la pestaña Lista, el botón "Exportar a Excel (CSV)" abre el menú de compartir de Android (Drive, WhatsApp, correo...). La copia JSON sirve para restaurar los datos con "Importar".
- Hecho para un Xiaomi Redmi Note 14 Pro (pantalla alta 20:9): barra de navegación abajo y botones grandes.
