# Carrera Turbo RD — listo para Android / APK

Juego de carreras con **mapa 3D completo** (circuito cerrado con curvas y
subidas, ciudad, montañas, gradas, guardarraíles, tráfico) y **carros 3D
reales** (modelos GLB en `assets/`, no texturas montadas).

## Contenido (192 MB de recursos reales, dentro del rango 100–200 MB del APK)

- **7 mapas**: Costa Caribe 🌅, Ciudad Neón 🌃, Montaña Verde ☀️, Arena
  Dorada 🏜️, Pico Blanco ❄️, Tierra Quemada 🌋 y Cantera de Grava 🪨.
  Cada uno con **textura real** de suelo y asfalto (Poly Haven, CC0;
  4K en los seis primeros, 2K en la cantera) y su propia música.
- **9 vehículos 3D** en el garaje, cada uno con estadísticas
  (velocidad/aceleración/manejo) y su propio sonido de motor: Super V10,
  GT de carrera, Muscle V8, Pickup diésel 4×4, Rally Grupo B, Mini
  Clásico, Camión Lechero, Fórmula Turbo y Concepto Futurista (los
  cuatro últimos se desbloquean con monedas).
- **3 modos de juego**: Contrarreloj (checkpoints +10 s), 3 Vueltas y
  Derrape (puntos con el freno de mano). 3 niveles de tráfico.
- **12 misiones** con recompensa en monedas para desbloquear carros.
- **9 pistas de música** originales (bachata, dembow, synthwave,
  merengue, rock, chill, trap, reguetón y phonk), una por mapa más el
  menú y el garaje; botón 🎵 para cambiarla.
- 8 carteles publicitarios en alta resolución y 6 props 3D reales
  (carro cubierto, arbustos, barriles, gomas, barreras de concreto y
  farolas) repartidos por el circuito.
  Cada prop es un solo `.glb` autocontenido (geometría y texturas
  dentro del mismo archivo), sin piezas sueltas que se puedan perder.

**Exportación sin recursos perdidos:** en `index.html` todas las rutas
van escritas completas y literales (nada de armarlas por pedazos en el
código) y la constante `RECURSOS` lista los 54 archivos de `assets/`
uno por uno. Al exportar el juego o copiarlo al repo del APK, incluye
`index.html` + la carpeta `assets/` completa: son 192 MB, así que el
APK queda en el rango de 100–200 MB con los recursos reales completos.

**Carga progresiva para que rinda en el teléfono:** aunque el paquete
completo pesa 192 MB, el juego solo descarga/decodifica lo que usa —
la textura 4K del mapa elegido (la anterior se libera), su música, el
vehículo seleccionado y, ya en reposo, carteles y props. Además tiene
resolución dinámica: si el teléfono va justo, baja la resolución y las
sombras sola para mantenerlo fluido.

## Controles (diferentes en página y en APK)

- **Página web:** volante táctil que se arrastra en círculo.
- **APK/Android:** el juego detecta que corre dentro de la app y cambia
  solo a **inclinación**: girar el teléfono como un volante mueve el
  carro (el volante en pantalla se mueve como indicador y se puede
  agarrar si no hay sensor).
- En ambos: pedales de freno y gas a la derecha, nitro y freno de mano
  para derrapar. El modo también se puede cambiar en el menú
  («Controles nuevos»). El teclado es opcional, no hace falta.
- Pantalla completa al tocar «¡A CORRER!» (y botón ⛶), orientación
  horizontal y pantalla despierta durante la carrera.
- Manifiesto instalable (`manifest.webmanifest`) con iconos 192/512.
- Sin permisos especiales: no usa cámara, micrófono, ubicación ni
  cuentas. Solo necesita internet la primera vez si se sirve por web
  (fuentes); empaquetado en APK funciona sin conexión.

## Pasarlo a un repositorio y convertirlo en APK (Capacitor)

Estructura que va al repo (tal cual está aquí):

```
index.html
assets/
  three.min.js
  *.glb                  (9 vehículos 3D)
  texturas/              (suelos y asfalto reales 4K/2K/1K por mapa)
  musica/                (9 pistas MP3)
  carteles/              (8 carteles en alta resolución)
  props/                 (6 props 3D .glb autocontenidos: carro cubierto, arbustos, barriles, gomas, barreras, farolas)
  icon-192.png
  icon-512.png
  manifest.webmanifest
```

Pasos con Capacitor (gratis):

```bash
mkdir carrera-turbo-rd && cd carrera-turbo-rd
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
mkdir www
# copia index.html y la carpeta assets/ dentro de www/
npx cap init "Carrera Turbo RD" com.lmproduce.carreraturbord --web-dir=www
npx cap add android
npx cap sync android
npx cap open android
```

En Android Studio: **Build → Build APK(s)** para el APK de prueba, o
**Build → Generate Signed App Bundle** para publicar en Google Play.

Ajustes recomendados en `android/app/src/main/AndroidManifest.xml`:

- En la actividad principal: `android:screenOrientation="landscape"` y
  `android:configChanges="orientation|screenSize|keyboardHidden"`.
- Tema sin barra de título y pantalla completa (el juego ya pide
  fullscreen por su cuenta al empezar la carrera).
- `minSdkVersion` 24 o superior (WebGL y Web Audio funcionan bien desde
  ahí).
- Icono de la app: usar `assets/icon-512.png` en el generador de iconos
  de Android Studio (res/mipmap).

Sin servidor: todo corre dentro del teléfono. Los modelos, texturas,
música y el motor 3D (`three.min.js`) viajan dentro del APK.

## Créditos de recursos

- Texturas y props: Poly Haven (CC0). Rally Grupo B y Fórmula Turbo:
  modelos CC0 de Mint (mint.gg), igual que el Superdeportivo.
- Concepto Futurista: © 2024 Darmstadt Graphics Group GmbH, CC-BY 4.0
  (vía Khronos glTF Sample Assets).
- Mini Clásico: CC0 (Guido Odendahl / Eric Chadwick, vía Khronos).
- Camión Lechero: © 2017 Cesium, CC-BY 4.0 (vía Khronos).
- Música y carteles: originales de LM Produce para este juego.
