# MusicFlow Android 1.0
Proyecto de Android que incluye la aplicación web previa dentro de un WebView con origen HTTPS local. Conserva el catálogo de Audius, favoritos, búsqueda y playlists. YouTube Music se abre externamente, usando tu sesión habitual. No se almacenan canciones. Android 6 o posterior; se recomienda actualizar Android System WebView.

## Compilación sin instalar Android Studio (GitHub Actions)
1. Crea un repositorio privado vacío en github.com/new, con rama main.
2. Descomprime el ZIP. Sube todo el contenido de la carpeta MusicFlow_Android a la raíz del repositorio, incluidos `.github/workflows/android.yml`, `settings.gradle`, `build.gradle` y `app/`. Si usas Git en tu computadora, desde esa carpeta ejecuta `git init -b main`, `git add .`, `git commit -m "MusicFlow Android"`, `git remote add origin URL_DE_TU_REPOSITORIO` y `git push -u origin main`. No subas contraseñas ni claves.
3. En GitHub, entra en Actions > Compilar MusicFlow APK > Run workflow (si no se ejecutó automáticamente al subir main).
4. Si termina correctamente, abre la ejecución y descarga el artefacto MusicFlow-APK. Descomprime el artefacto; contiene app-debug.apk.
5. Transfiere la APK a Android y ábrela. Si Android solicita autorización para instalar desde esa fuente, verifica que sea tu archivo y permite esa instalación. Puedes desactivar el permiso después.

## Compilación local
Instala Android Studio, SDK Platform 35, Build Tools 35.0.0, JDK 17 y Gradle 8.9. Abre la carpeta MusicFlow_Android como proyecto Gradle. Si solicita una distribución Gradle, selecciona Gradle 8.9 local. Desde una terminal con Gradle disponible y ANDROID_HOME configurado: `gradle :app:assembleDebug`. Resultado: `app/build/outputs/apk/debug/app-debug.apk`.

## Notas
- Esta entrega incluye el código fuente, no una APK compilada. No se pudo compilar ni probar en dispositivo porque faltan SDK/Gradle y red en el entorno de creación.
- La APK de depuración está firmada con una clave de depuración. Las compilaciones de distintos entornos pueden tener firmas diferentes; para actualizar conservando datos, usa siempre una misma clave de firma. Exporta tu biblioteca antes de reinstalar.
- Reproducción al bloquear pantalla: no se garantiza con este WebView, ni si Android mata el proceso. Para una implementación fiable se necesita un servicio multimedia nativo de Android y pruebas en teléfono. YouTube Music mantiene sus propias restricciones y sesión.
- Audius tiene catálogo independiente y su disponibilidad/cuota depende del proveedor. No se verificó streaming real en este entorno. Los artistas comerciales que falten pueden abrirse en YouTube Music, no se extrae su audio.
- Favoritos y listas quedan guardados localmente; exportación/importación JSON permite trasladarlos manualmente. No existe sincronización automática.
- GitHub Actions requiere cuenta y puede estar sujeto a minutos/cuotas del plan.
