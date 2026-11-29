# GrabaClip

Grabador de pantalla y **clips instantáneos** para Windows, ligero y open source.
Guarda los últimos segundos de tu partida con una tecla, como el "Instant Replay" de NVIDIA.

<p align="center">
  <a href="docs/GrabaClip-anuncio.mp4"><img src="docs/anuncio.webp" alt="Anuncio de GrabaClip" width="100%"></a>
</p>

<p align="center"><a href="https://github.com/s1xl/GrabaClip/releases/latest"><b>⬇ Descargar GrabaClip</b></a> · <a href="docs/GrabaClip-anuncio.mp4">Ver el anuncio con sonido</a> (<a href="docs/GrabaClip-anuncio-vertical.mp4">vertical</a>) · <a href="docs/GrabaClip-anuncio-2.mp4">Anuncio 2</a> · <a href="PRIVACIDAD.md">Privacidad</a></p>

## Funciones

- **Clips instantáneos:** GrabaClip graba en segundo plano y, al pulsar **F9**, guarda los últimos 10–300 segundos.
- **Clip largo:** **Shift+F9** guarda más tiempo (30 s a 10 min) que el clip normal.
- **Grabación normal:** **F10** empieza y termina una grabación larga. **F8** activa o desactiva los clips desde el juego.
- **Capturas y marcas:** **F7** guarda una captura de pantalla del juego en la biblioteca; **F6** pone una marca durante una grabación, que luego aparece en el editor y como capítulo del video.
- **Codificación por GPU:** usa NVIDIA NVENC, AMD AMF o Intel QuickSync. Si la tarjeta lo permite, la captura va directo de la pantalla a la GPU, casi sin usar el procesador.
- **Graba solo el juego:** captura únicamente la ventana del juego (aunque haya otras ventanas encima), sigue automáticamente al juego que uses y, si quieres, graba la pantalla cuando no hay ningún juego abierto. También se puede grabar una pantalla completa a elegir.
- **Audio a tu gusto:** todo junto en una sola pista (lo más simple) o **pistas separadas**: una mezcla con todo, micrófono aparte y una pista por cada app que elijas (Discord, Spotify, el juego…), en el orden que quieras, para silenciarlas al editar. Las apps cerradas aparecen como inactivas y no ocupan lugar en el orden. Las pistas que quedan sin sonido (por ejemplo, si Discord estaba cerrado) se quitan al guardar.
- **Comandos de voz:** "Jarvis, sácale clip" y las frases que tú quieras para guardar clips, grabar o activar los clips. Usa el reconocimiento de voz de Windows, sin internet.
- **Overlay en el juego:** indicador de clips activos / REC y aviso al guardar un clip, con sonidos suaves. No recibe clics y no aparece en las grabaciones (se puede desactivar).
- **Clip al cerrar el juego** (opcional): guarda solo los últimos segundos de la partida al salir del juego.
- **Estadísticas:** clips por semana, juegos más clipeados, horas de video y tu racha de días clipeando.
- **Organización por juego:** cada clip se guarda en una carpeta con el nombre del juego o la app que estaba en primer plano.
- **Carpeta a elegir:** por defecto en `Videos\GrabaClip`, o en la carpeta o disco que quieras (*Ajustes → General → Carpeta de videos*).
- **Biblioteca:** lista de clips con miniatura y un color por juego, panel lateral con filtros y tus juegos, buscador, ordenar por fecha, tamaño, duración o **por juego** (en grupos que se pueden cerrar), **favoritos** ⭐ (el límite de espacio nunca los borra), renombrar con un clic y seleccionar varios para mandarlos a la Papelera.
- **Discord Rich Presence** (opcional): "Clipeando con GrabaClip" en tu perfil, con el juego y un botón para descargarlo.
- **Espacio en disco:** muestra cuánto ocupan tus videos y, si pones un límite (20–500 GB), manda los clips más viejos a la Papelera automáticamente.
- **Compartir:** copia el clip para pegarlo con Ctrl+V en Discord o WhatsApp, o crea una **versión para Discord** de menos de 10 MB que se copia sola.
- **Editor:** recorta con vista previa (barra, teclas I y O), elige qué pistas de audio van en la copia (por ejemplo, sin Discord) y exporta en **vertical 9:16** para TikTok, Shorts y Reels.
- **Unir clips:** selecciona varios y GrabaClip los junta en un video con un fundido corto entre cada uno.
- **Cámara lenta, marca de agua y GIF** en el editor (0.5x / 0.25x, tu @ en una esquina, GIF de hasta 20 s que queda copiado).
- **Resumen de la semana:** un video con 8 s de cada favorito de los últimos 7 días (*Estadísticas*).
- **AV1** (NVIDIA RTX 40 o más nueva): archivos ~35 % más ligeros con la misma calidad.
- **Búfer en RAM** (opcional): los últimos segundos se guardan en memoria en vez de escribir al disco todo el tiempo.
- **Webcam en el video:** tu cámara en una esquina de los clips y grabaciones.
- **Momentos automáticos** (experimental): en **Fortnite** lee el contador de eliminaciones y en **Overwatch** detecta el aviso de eliminación; guarda el clip solo y junta las rachas (doble, triple…) en un solo clip. Solo mira esa zona de la pantalla: no toca el juego ni su memoria. Valorant, cuando tengamos clips para enseñarle.
- **Silenciar el micrófono** con una tecla (Ctrl+Alt+M) o un botón, sin cortar nada.
- **Etiquetas** propias para organizar y filtrar tus clips, **respaldo de ajustes** en un archivo y **medidor de impacto** (CPU, GPU, RAM y disco que usa GrabaClip).
- **Idiomas:** español, inglés, portugués (Brasil), francés, árabe (de derecha a izquierda) y ruso. Usa el idioma de Windows o el que elijas en *Ajustes → Apariencia*.
- **Tutorial de bienvenida** la primera vez que abres la app (se puede repetir desde Ayuda).
- **Ajustes:** FPS (30–240), calidad, resolución, duración del clip, teclas personalizables, 13 temas de color más **los tuyos** (eliges cada color), esquinas rectas, normales o redondas, tamaño del texto, y **ajustes por juego** (por ejemplo, Overwatch a 120 FPS y el resto a 60).
- **Ctrl+Shift+G** muestra u oculta GrabaClip; en la biblioteca, los clips se reproducen en la miniatura al pasar el mouse.
- **Iniciar con Windows** (opcional) y activar los clips automáticamente.
- **Perfiles:** *Completo*, *Esencial*, *Solo clips* o *Solo grabación* (o personalizado): lo que apagas no se carga ni escucha teclas.
- **Ligero:** al quedar junto al reloj, la interfaz se descarga y libera su memoria. El **modo rendimiento** deja solo lo necesario (clips, grabación y teclas).
- **Junto al reloj:** al cerrar la ventana, GrabaClip sigue funcionando en los íconos ocultos de la barra de tareas, con un menú para guardar clips, grabar o salir.
- **Actualizaciones con un botón:** *Ajustes → General → Buscar actualizaciones* descarga la última versión de GitHub y la instala sola, sin perder ajustes ni clips.

## Descarga

En [Releases](https://github.com/s1xl/GrabaClip/releases/latest) hay dos opciones (Python, FFmpeg y todo lo demás vienen incluidos):

- **Instalador** (`GrabaClip-vX.Y.Z-instalador.exe`): se instala sin permisos de administrador, con acceso directo en el menú Inicio y desinstalador en *Configuración → Aplicaciones*.
- **Portable** (`GrabaClip-vX.Y.Z-portable.zip`): descomprímelo en el Escritorio o en Documentos y abre `GrabaClip.exe`. Después puedes crear sus accesos directos (escritorio y menú Inicio) desde *Ajustes → General* o al final del tutorial, y ya no tienes que entrar a la carpeta.

Las dos se actualizan solas desde *Ajustes → General → Buscar actualizaciones*.

Requisitos: Windows 10 (versión 2004 o más nueva) u 11 de 64 bits, y el runtime WebView2 (incluido en Windows 11 y en Windows 10 actualizado).

## Problemas comunes

- **"Windows protegió su PC" (SmartScreen):** pulsa *Más información → Ejecutar de todas formas*. Sale porque GrabaClip todavía no está firmado.
- **Todas las opciones de "Codificar con" dicen "No funcionó":** casi siempre es el **Control inteligente de aplicaciones** de Windows 11 bloqueando FFmpeg, que no viene firmado. Se puede apagar en *Seguridad de Windows → Control de aplicaciones y navegador → Control inteligente de aplicaciones*. Con Windows 11 actualizado (abril de 2026 o más nuevo) se puede volver a encender después; en versiones anteriores, apagarlo es permanente hasta reinstalar Windows.
- **Si la ventana deja de responder:** cierra GrabaClip desde el Administrador de tareas y manda la carpeta `logs` al crear un *issue*.

## Desinstalar

Si usaste el instalador: *Configuración → Aplicaciones → GrabaClip → Desinstalar* (tus videos no se borran). Con la versión portable:

1. Si activaste **Iniciar con Windows**, desactívalo en *Ajustes → General* (o borra el valor `GrabaClip` en `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).
2. Cierra GrabaClip (clic derecho en su ícono junto al reloj → *Salir*) y borra su carpeta.
3. Tus videos están en `Videos\GrabaClip` (o en la carpeta que elegiste); bórralos solo si ya no los quieres.

GrabaClip no instala servicios, controladores ni nada fuera de su carpeta, salvo esa entrada opcional de inicio.

## Compilar

El paquete se compila en Linux (o en GitHub Actions) con [llvm-mingw](https://github.com/mstorsjo/llvm-mingw):

```bash
./build/build.sh   # -> dist/GrabaClip-vX.Y.Z-portable.zip
```

Las versiones publicadas se compilan automáticamente con GitHub Actions a partir de este repositorio (ver `.github/workflows/build.yml`).

## Firma de código

Por ahora los ejecutables **no están firmados**, por eso Windows puede mostrar el aviso de SmartScreen la primera vez (ver *Problemas comunes*). Se compilan públicamente con GitHub Actions a partir del código de este repositorio, así que cualquiera puede revisar cómo se arman.

## Privacidad

Consulta [PRIVACIDAD.md](PRIVACIDAD.md). En resumen: este programa no transfiere ninguna información a otros sistemas de la red, a menos que el usuario lo pida expresamente.

## Conducta

Consulta [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Licencia

© 2026 s1xl. [Licencia MIT](LICENSE). Componentes de terceros en [docs/TERCEROS.txt](docs/TERCEROS.txt).
