# 🎱 Bingo - Cantador de balotas y verificador de cartones

Página web que saca las balotas al azar, las anuncia en voz alta en español y verifica los cartones cuando alguien canta bingo. No necesita servidor ni instalar nada: es un solo archivo (`index.html`).

## Funciones

- Bingo de **75 balotas** (B-I-N-G-O) o de **90 balotas**.
- Sorteo aleatorio sin repetir (usa `crypto.getRandomValues`).
- **Voz en español de mujer, de hombre o alternando las dos.** Si el dispositivo no tiene una voz masculina o femenina, usa la misma voz con el tono cambiado.
- Modo **automático** con intervalo configurable (4 a 20 segundos).
- **Tómbola animada:** las balotas rebotan en un globo de cristal, se mezclan con aire y una sale por el tubo hasta la pantalla grande, donde aparece con tu foto y el número. La balota se marca en el tablero y se anuncia cuando termina de salir (unos 5 segundos). Se puede apagar en «Animación de tómbola»; si el equipo va lento, la página reduce los efectos sola.
- Tablero con las balotas que ya salieron y orden de salida.
- Botones para **repetir** la última balota, **deshacer** y **nuevo juego**.
- **Registro de cartones** con su número interno: se pegan, se cargan desde un archivo o se descargan como copia.
- **Registro por foto**: tomas o eliges la foto del cartón, el navegador lee los números y tú solo revisas y guardas.
- **Verificación de bingo**: escribes el número del cartón y el sistema dice si tiene bingo; si no, muestra qué números le faltan (uno o varios) y lo anuncia en voz alta.
- Figuras: cartón lleno, cualquier línea, horizontal, vertical, diagonal, cuatro esquinas, letra X y marco (en 90 balotas: cartón lleno o una línea).
- Opción para **avisar y pausar** automáticamente cuando algún cartón registrado ya tenga bingo.
- Lista de **cartones más cerca de ganar**.
- Todo se guarda en el navegador, así que si recargas la página no se pierde.
- Atajos: `Espacio` saca una balota, `R` repite la última.

## Registrar cartones con foto

1. Presiona **📷 Tomar foto** (en el celular abre la cámara) o **🖼 Elegir fotos** (puedes escoger varias a la vez).
2. Arrastra las **4 esquinas amarillas** hasta las esquinas de la cuadrícula de números del cartón (sin el título ni el número del cartón). Las líneas amarillas del interior deben quedar sobre las líneas del cartón; así la página corrige la inclinación de la foto. Si la foto está de lado, usa **↻ Girar**.
3. Presiona **🔍 Leer cartón**. Aparece la cuadrícula con lo que leyó el sistema, junto a la foto.
4. Revisa: las casillas **rojas** faltan o están mal (por ejemplo, un número fuera de su columna o repetido) y las **amarillas** tienen poca seguridad. Corrígelas escribiendo encima.
5. Escribe el **número interno** del cartón y presiona **💾 Guardar cartón**. Con varias fotos, pasa solo a la siguiente.

Notas:
- La lectura se hace en el navegador, sin enviar las fotos a ningún servidor. La primera vez necesita internet para descargar el lector (unos MB); después puede quedar en caché.
- Funciona mejor con buena luz, sin reflejos y con la foto de frente. Siempre se revisa antes de guardar, porque ninguna lectura automática es perfecta.
- Si la lectura falla, la ventana te deja escribir los números a mano mirando la foto. También existe **✍ Ingresar a mano** sin foto.

## Cómo registrar los cartones con texto o archivo

Un cartón por línea: primero su número interno, luego los números en orden de lectura (fila por fila, de izquierda a derecha).

```
1: 5 22 33 51 70 12 18 40 47 62 8 29 55 66 14 16 36 58 74 1 25 44 60 68
2: 3 17 31 46 61 7 21 38 50 64 11 26 53 72 15 30 42 57 75 9 19 45 59 63
```

- **75 balotas:** 24 números por cartón (el centro es libre y no se escribe).
- **90 balotas:** 15 números por cartón, 5 por fila.
- Archivos admitidos: `.txt`, `.csv` y `.json`. Mira `ejemplo-cartones.txt`.
- Los cartones de 75 y de 90 balotas se guardan por separado.

## Guardar los cartones en GitHub

Los cartones se guardan en el navegador, pero puedes dejarlos también en el repositorio para usarlos en cualquier dispositivo:

1. Registra los cartones y presiona **💾 Descargar copia**. Se descarga `cartones-75.txt` (o `cartones-90.txt` si estás en el bingo de 90).
2. Sube ese archivo a la carpeta principal del repositorio (**Add file → Upload files**) y confirma el cambio. Si ya existía, se reemplaza.
3. Al abrir la página, si el navegador no tiene cartones registrados, los carga solos desde ese archivo. También puedes usar **☁ Cargar del repositorio** en cualquier momento (agrega los nuevos y actualiza los que tengan el mismo número).

Ojo: si el repositorio es público, cualquiera puede ver los cartones. Quitar un cartón de la página no lo borra del archivo del repositorio; hay que actualizar el archivo.

## Voces grabadas (para Smart TV sin voz)

Si el navegador del TV no tiene voz integrada, puedes grabar las balotas con tu propia voz:

1. En el celular o el computador abre `grabador.html` (hay un enlace «Graba tus propias voces» en el bingo).
2. Elige la voz (mujer u hombre) y el tipo de bingo, y graba cada balota: pulsas **Grabar**, dices la frase (por ejemplo «Be, doce») y pulsas **Detener**. Pasa sola a la siguiente.
3. Pulsa **Descargar grabaciones (.zip)** y súbelo al chat con Claude, que lo convierte a MP3, limpia silencios, iguala el volumen y lo agrega al repositorio en `voces/<f|m>/<75|90>/<número>.mp3`.
4. En el bingo, «Fuente de la voz» queda en *Grabada si existe, si no la del navegador*: usa los MP3 y, si falta alguno, la voz del navegador. Con *Alternar* usa una balota con cada voz si grabaste las dos.

Las grabaciones del navegador se guardan en ese dispositivo hasta que se descargan. Con grabar 75 balotas basta para el bingo de 75; el de 90 es un grupo aparte.

## Publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `bingo`).
2. Sube `index.html`, `README.md` y `ejemplo-cartones.txt` a la rama `main`.
3. Entra a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. Espera uno o dos minutos. La página quedará en `https://TU-USUARIO.github.io/bingo/`.

## Consejos

- Usa **Chrome** o **Edge** para que la voz en español suene mejor. En «Voz específica» puedes elegir otra voz del dispositivo.
- En el celular, toca la pantalla una vez antes de empezar para que el navegador permita el audio.
- **Smart TV (Hisense VIDAA, etc.):** muchos navegadores de TV reproducen sonido pero no traen voz de síntesis, así que no pueden decir las balotas. La página lo detecta, lo avisa debajo de «Probar voz» y emite un tono por cada balota; el número se ve grande en pantalla. Para tener voz, duplica en el TV la pantalla de un celular o computador (Smart View, AirPlay, Chromecast) o conéctalo por HDMI.
- Los cartones quedan guardados solo en el navegador donde se registraron. Usa «Descargar copia» para llevarlos a otro equipo.
