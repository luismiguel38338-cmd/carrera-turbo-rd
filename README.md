# Carrera Turbo RD

Juego de carreras de carros de LM Produce para Android.

- Paquete: `com.lmproduce.carreraturbord`
- Versión: 1.0.0 (versionCode 1)
- Pantalla completa horizontal (landscape), WebView con el juego en `app/src/main/assets/index.html`.

## Compilar el APK

La compilación se hace gratis con GitHub Actions: al subir este proyecto a un
repositorio y hacer push a `main` (o correr el workflow a mano), el workflow
`.github/workflows/build-apk.yml` compila el APK debug y lo publica en la
release `v1.0.0` como `CarreraTurboRD-v1.0.0.apk`.

El `debug.keystore` se genera solo en CI si no existe; no hace falta subir
ninguna clave.
