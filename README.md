<div align="center">

<img src="fotos/pebble.svg" width="128" alt="El icono de Pebble: la cara de un cachorro de bulldog francés">

# Pebble

**Un navegador pequeño y pulido para Windows, hecho en Rust.**

[**Descargar Pebble**](https://github.com/MacacooMC/pebble/releases/latest/download/pebble-setup.exe) · [Web](https://macacoomc.github.io/pebble/) · [Todas las versiones](https://github.com/MacacooMC/pebble/releases)

Windows 10 y 11 de 64 bits

<img src="fotos/portada.webp" width="860" alt="Pebble con una foto de una aurora boreal. La barra y los espacios son de cristal y dejan pasar los colores de la página">

</div>

## Tráiler

<div align="center">

<a href="https://macacoomc.github.io/pebble/video/pebble-trailer-es.mp4"><img src="fotos/trailer-es.webp" width="860" alt="Ver el tráiler de Pebble, de 45 segundos"></a>

[**Ver en español**](https://macacoomc.github.io/pebble/video/pebble-trailer-es.mp4) · [**Watch in English**](https://macacoomc.github.io/pebble/video/pebble-trailer-en.mp4)

Voz: ElevenLabs

</div>

La RAM está medida en un mismo PC con Windows 10: las mismas 10 páginas en cada navegador, casi dos minutos sin tocarlas, media de tres vueltas.

## Qué es

Pebble es un navegador con aspecto de cristal: la barra, los menús y los paneles dejan pasar los colores de la página que tienen debajo.

El programa pesa unos 3 MB. Las páginas las dibuja WebView2, el motor de Edge. Windows 11 ya lo trae y Windows 10 casi siempre también, así que no hace falta descargar otro navegador entero. Si te falta, el instalador te avisa.

Se llama así por los *pibbles*, los cachorros de bulldog francés del meme.

## Qué hace

### Descargas en 32 piezas

Parte cada archivo y baja hasta 32 trozos a la vez. Empieza con pocos, suma mientras vaya más rápido y afloja si el servidor se queja. Las descargas se pueden pausar, y siguen donde estaban aunque se corte internet o cierres el navegador.

Antes de cada descarga eliges dónde se guarda y con qué nombre. Si prefieres que vayan siempre a la misma carpeta, apágalo en Ajustes, General.

<img src="fotos/descargas.webp" width="360" alt="Panel de descargas con un archivo que baja por 32 conexiones a la vez">

### Vídeos y música

Abre un vídeo de YouTube, TikTok u otras webs, y el panel de descargas te lo ofrece. Eliges máxima calidad, 1080p, 720p o solo el sonido, en MP3 o M4A.

La primera vez, Pebble te pide permiso para traer de GitHub los tres programas que lo hacen posible: [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org) y [QuickJS](https://github.com/quickjs-ng/quickjs). Son unos 120 MB, una sola vez, y comprueba que sean los publicados. Después solo renueva yt-dlp cuando sale una versión.

No baja vídeos con protección anticopia, los que piden una cuenta ni los directos. En máxima calidad, alguno puede necesitar un reproductor como VLC. Baja solo lo que tengas permiso para guardar.

<img src="fotos/videos.webp" width="378" alt="Panel de descargas con un vídeo de YouTube y sus botones: máxima calidad, 1080p, 720p, solo MP3 y solo M4A. Debajo, un vídeo de 43,6 MB y su copia para Discord, de 19,1 MB">

### Para Discord

Discord gratis admite archivos de hasta 20 MB. Si una foto, un vídeo o un sonido se pasa, pulsa «Convertir» y luego «Para Discord»: Pebble hace una copia que cabe y deja el original como estaba. Los vídeos WebM necesitan antes los programas del apartado anterior.

### Arrastra y convierte
El panel de descargas enseña cada archivo con su foto, también lo último de tu carpeta. Un clic lo abre. Si lo coges, lo sueltas en la página, en Discord o en el escritorio.

Con «Convertir» lo pasas a otro formato sin salir de Pebble y sin subirlo a ninguna web. El original no se toca.

| De | A |
| --- | --- |
| SVG, PNG, JPG, WebP, GIF, BMP, ICO, AVIF, TIFF | PNG, JPG, WebP, ICO, GIF, BMP, TIFF, PDF |
| MP3, M4A, WAV, FLAC, WMA | MP3, M4A, WAV, FLAC, WMA |
| MP4, MOV, AVI, WMV | MP4, WMV, o solo el sonido |
| PDF | PNG o JPG, una imagen por página |
| TXT, MD, HTML | PDF |
| CSV y JSON | El uno al otro, o PDF |

El audio y el vídeo usan los códecs de Windows. Si falta alguno, Pebble te lo dice.

<img src="fotos/convertir.webp" width="378" alt="Panel de descargas: la foto de cada archivo, su nombre, el botón de su carpeta y el de convertir, con los formatos a los que se puede pasar un SVG">

### Extensiones de Chrome

Entra en la [Chrome Web Store](https://chromewebstore.google.com/category/extensions), pulsa «Añadir a Pebble» y acepta los permisos. Se actualizan solas, y se apagan o se quitan en Ajustes, Extensiones.

Funcionan las de Manifest V3, que son las que admite Chrome hoy. Las que dependen de piezas propias de Chrome, como su panel lateral, pueden fallar.

### Pestañas, grupos y espacios

Los grupos juntan pestañas con un nombre y un color. Los espacios separan temas enteros, como Estudio, Música o Juegos, cada uno con su icono. Todo se ordena arrastrando y sigue ahí cuando vuelves a abrir Pebble.

<img src="fotos/lateral.webp" width="760" alt="Barra lateral con los espacios General, Estudio, Música y Juegos, y sus pestañas">

### Todo a mano con Ctrl+K

Busca a la vez en las pestañas abiertas, el historial, los marcadores y las acciones del navegador.

<img src="fotos/paleta.webp" width="760" alt="Buscador de Ctrl+K con pestañas abiertas e historial">

### Menos memoria

Las pestañas que no miras se duermen a los 15 segundos. Si llevas un rato sin abrirlas, se cierran por dentro y sueltan toda su memoria. Tú eliges cuándo: tras 1, 5, 15 o 60 minutos, o nunca. También puedes ver cuánto gasta cada una.

### Sin anuncios ni rastreadores

El bloqueo viene incluido, usa la lista [EasyList](https://easylist.to) y se actualiza solo. Si una web lo necesita, puedes permitirla.

### A tu gusto

Tema claro, oscuro o el del sistema. Puedes cambiar la opacidad y el desenfoque del cristal, y cuánto rebota todo al moverse.

| Claro | Ajustes |
| --- | --- |
| <img src="fotos/claro.webp" alt="Pebble en tema claro con el artículo de Wikipedia sobre el bulldog francés"> | <img src="fotos/ajustes.webp" alt="Ajustes de apariencia y cristal"> |

### Trae tus cosas

Un botón, «Traer todo», y llegan los marcadores, el historial, las pestañas y los grupos de Chrome, Edge, Brave, Vivaldi, Opera, Opera GX, Arc o Firefox. Los *pinboards* de Opera y las carpetas de marcadores llegan a Tableros, un sitio propio que no se mezcla con tus grupos de pestañas.

Para las contraseñas, Pebble abre el otro navegador, tú tocas «Exportar contraseñas» y guardas el archivo. Pebble lo encuentra solo, lo guarda cifrado y te deja borrarlo ahí mismo.

### Tus cuentas

En Ajustes, Cuentas, un botón abre la página oficial de Google dentro de Pebble. Entras una vez y la sesión sigue ahí al volver a abrirlo. Puedes añadir más de una cuenta.

Pebble no copia cookies ni sesiones de ningún otro navegador, así que en las demás webs también tendrás que entrar una vez.

<img src="fotos/cuentas.webp" width="760" alt="Ajustes de Pebble, sección Cuentas, con los botones para iniciar sesión en Google y añadir otra cuenta">

### Tu navegador principal

Desde Ajustes, General, puedes hacer que los enlaces de Discord y de las demás apps se abran en Pebble. Windows te pide que lo confirmes en su Configuración.

### Se actualiza solo

Pebble mira cada 6 horas si hay una versión nueva, la descarga, comprueba que sea la publicada y la deja lista. No cierra nada por su cuenta: reinicias cuando quieras o entra la próxima vez que lo abras. Puedes apagarlo en Ajustes, General.

## Instalarlo

1. Descarga [`pebble-setup.exe`](https://github.com/MacacooMC/pebble/releases/latest/download/pebble-setup.exe), que pesa unos 2 MB.
2. Ábrelo y elige el disco. El instalador baja la última versión.
3. Disfruta de la lluvia de pibbles.

<img src="fotos/instalador.webp" width="760" alt="El instalador de Pebble, con cachorros de bulldog francés cayendo por el fondo">

> [!NOTE]
> Pebble no tiene firma digital, así que Windows puede avisar al abrir el instalador.
>
> En la versión 1.2.0, 1 de 67 antivirus marcó el instalador en [VirusTotal](https://www.virustotal.com/gui/file/ebc07dce8cee517fd22e1869c9feae6b5aa26a038efc554880c5687733234e8b): CrowdStrike Falcon, con un 60 % de confianza y sin señalar ningún virus concreto. Lo más probable es que fuera una falsa alarma, habitual en programas nuevos y sin firma.
>
> Para comprobar que tu descarga de la 1.7.1 es la original, su SHA-256 debe ser `bf11e3ce64e20bf683151b66b1028508e137229086b0e2b06691ea2cf09eddb2`.

Desde la 1.5.0 se actualiza solo. Si tienes una versión anterior, abre una última vez el instalador y elige la misma carpeta. Para quitarlo, ve a Configuración, Aplicaciones, Pebble.

## Atajos

| Teclas | Qué hacen |
| --- | --- |
| `Ctrl` + `K` | Buscar en todo |
| `Ctrl` + `T` | Pestaña nueva |
| `Ctrl` + `W` | Cerrar la pestaña |
| `Ctrl` + `Tab` | Pestaña siguiente (con `Mayús`, la anterior) |
| `Ctrl` + `L` | Ir a la dirección |
| `Ctrl` + `D` | Guardar en marcadores |
| `Ctrl` + `Mayús` + `L` | Barra lateral |
| `Ctrl` + `J` | Descargas |
| `Ctrl` + `,` | Ajustes |
| `Alt` + flechas | Mover la pestaña |

## Tus datos

El historial, los marcadores y las pestañas se guardan en tu equipo, en la carpeta `datos` que está junto al programa. Las contraseñas que importas se cifran con tu cuenta de Windows.

## Créditos

- El bloqueo usa [EasyList](https://easylist.to), con licencia GPLv3 o CC BY-SA 3.0.
- Los vídeos los bajan [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org) (GPL) y [QuickJS](https://github.com/quickjs-ng/quickjs) (MIT). No van dentro de Pebble: se descargan de sus páginas de GitHub.
- El vídeo de ejemplo es *Big Buck Bunny*, de la Blender Foundation, con licencia CC BY 3.0.
- Las capturas muestran artículos de [Wikipedia](https://es.wikipedia.org), con licencia CC BY-SA 4.0. La foto de la aurora es de Joshua Strang, de la Fuerza Aérea de Estados Unidos, y es de dominio público.
- Las fotos de los pibbles son de sus autores.
