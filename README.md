<div align="center">

<img src="fotos/pebble.svg" width="128" alt="El icono de Pebble: la cara de un cachorro de bulldog francés">

# Pebble

**Un navegador pequeño y pulido para Windows, hecho en Rust.**

[**Descargar Pebble**](https://github.com/MacacooMC/pebble/releases/latest/download/pebble-setup.exe) · [Web](https://macacoomc.github.io/pebble/) · [Todas las versiones](https://github.com/MacacooMC/pebble/releases)

Windows 10 y 11 de 64 bits

<img src="fotos/portada.webp" width="860" alt="Pebble con una foto de una aurora boreal. La barra y los tableros son de cristal y dejan pasar los colores de la página">

</div>

## Qué es

Pebble es un navegador con aspecto de cristal: la barra, los menús y los paneles dejan pasar los colores de la página que tienen debajo.

El programa pesa unos 3 MB. Las páginas las dibuja WebView2, el motor de Edge. Windows 11 ya lo trae y Windows 10 casi siempre también, así que no hace falta descargar otro navegador entero. Si te falta, el instalador te avisa.

Se llama así por los *pibbles*, los cachorros de bulldog francés del meme.

## Qué hace

### Descargas en 32 piezas

Parte cada archivo y baja hasta 32 trozos a la vez. Empieza con pocos, suma mientras vaya más rápido y afloja si el servidor se queja. Las descargas se pueden pausar, y siguen donde estaban aunque se corte internet o cierres el navegador. También detecta los vídeos de la página que se pueden descargar.

<img src="fotos/descargas.webp" width="360" alt="Panel de descargas con un archivo que baja por 32 conexiones a la vez">

### Pestañas, grupos y tableros

Los grupos juntan pestañas con un nombre y un color. Los tableros separan espacios enteros, como Estudio, Música o Juegos, cada uno con su icono. Todo se ordena arrastrando y sigue ahí cuando vuelves a abrir Pebble.

<img src="fotos/lateral.webp" width="760" alt="Barra lateral con los tableros General, Estudio, Música y Juegos, y sus pestañas">

### Todo a mano con Ctrl+K

Busca a la vez en las pestañas abiertas, el historial, los marcadores y las acciones del navegador.

<img src="fotos/paleta.webp" width="760" alt="Buscador de Ctrl+K con pestañas abiertas e historial">

### Menos memoria

Las pestañas que llevas un rato sin mirar se duermen y sueltan su memoria. Tú eliges cuándo: tras 1, 5, 15 o 60 minutos, o nunca. También puedes ver cuánto gasta cada una.

### Sin anuncios ni rastreadores

El bloqueo viene incluido, usa la lista [EasyList](https://easylist.to) y se actualiza solo. Si una web lo necesita, puedes permitirla.

### A tu gusto

Tema claro, oscuro o el del sistema. Puedes cambiar la opacidad y el desenfoque del cristal, y cuánto rebota todo al moverse.

| Claro | Ajustes |
| --- | --- |
| <img src="fotos/claro.webp" alt="Pebble en tema claro con el artículo de Wikipedia sobre el bulldog francés"> | <img src="fotos/ajustes.webp" alt="Ajustes de apariencia y cristal"> |

### Trae tus cosas

Importa marcadores, historial y pestañas abiertas de Chrome, Edge, Brave, Vivaldi, Opera, Opera GX, Arc y Firefox. Si tenías varias ventanas, cada una llega como un grupo.

Las contraseñas se traen en tres pasos: Pebble te abre el otro navegador con la dirección ya copiada, tú exportas el archivo y lo eliges. Después puedes borrarlo desde ahí mismo. Las sesiones abiertas solo se pueden traer de Firefox. Los demás las cifran para que no salgan de ellos, así que tendrás que volver a entrar en cada web.

### Tu navegador principal

Desde Ajustes, General, puedes hacer que los enlaces de Discord y de las demás apps se abran en Pebble. Windows te pide que lo confirmes en su Configuración.

## Instalarlo

1. Descarga [`pebble-setup.exe`](https://github.com/MacacooMC/pebble/releases/latest/download/pebble-setup.exe), que pesa unos 2 MB.
2. Ábrelo y elige el disco. El instalador baja la última versión.
3. Disfruta de la lluvia de pibbles.

<img src="fotos/instalador.webp" width="760" alt="El instalador de Pebble, con cachorros de bulldog francés cayendo por el fondo">

> [!NOTE]
> Pebble no tiene firma digital, así que Windows puede avisar al abrir el instalador.
>
> En el [análisis de VirusTotal](https://www.virustotal.com/gui/file/ebc07dce8cee517fd22e1869c9feae6b5aa26a038efc554880c5687733234e8b) del instalador de la 1.2.0, 1 de 67 antivirus lo marca: CrowdStrike Falcon, con un 60 % de confianza. Lo más probable es que sea una falsa alarma. No señala ningún virus concreto: es el cálculo de una inteligencia artificial, y un programa nuevo y sin firma suele despertar sospechas. Los demás no lo marcan.
>
> Para comprobar que tu descarga es la original, su SHA-256 debe ser `ebc07dce8cee517fd22e1869c9feae6b5aa26a038efc554880c5687733234e8b`.

Para actualizarlo, abre otra vez el instalador y elige la misma carpeta. Para quitarlo, ve a Configuración, Aplicaciones, Pebble.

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
- Las capturas muestran artículos de [Wikipedia](https://es.wikipedia.org), con licencia CC BY-SA 4.0. La foto de la aurora es de Joshua Strang, de la Fuerza Aérea de Estados Unidos, y es de dominio público.
- Las fotos de los pibbles son de sus autores.
