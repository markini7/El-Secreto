# El Secreto

Juego de misterio que ocurre dentro de un teléfono antiguo de pantalla táctil.
El jugador empieza con el móvil bloqueado y tiene que investigar para descubrir el código.

## Estado actual

Versión base de la interfaz, todavía sin misterio:

- Pantalla de bloqueo con "desliza para desbloquear". El fondo (incrustado en el HTML) es la foto de Buzz Aldrin en la Luna
  (Apolo 11, NASA, AS11-40-5875: Aldrin saludando a la bandera, dominio público) y el código es el año de esa foto.
- Bloqueo por intentos fallidos como en un iPhone real: 6 fallos = 1 minuto, 7 = 5 min, 8 = 15 min, 9 o más = 60 min.
- El código no aparece tal cual en el archivo: solo se guarda su huella (hash).
- Pantalla de inicio con 12 apps y 4 en el dock.
- Apps que funcionan: Calculadora, Notas (se guardan), Fotos (carrete y visor), Mensajes,
  Calendario, Reloj (reloj mundial y cronómetro), Teléfono (teclado), Mail, Ajustes
  (modo avión, brillo, fondo de pantalla), iPod, Bolsa, Tiempo.
- Safari, Mapas y Vídeos muestran "sin conexión a Internet".
- Solo se ve la pantalla, sin el marco del teléfono, y ocupa toda la ventana.
- Sin botones físicos:
  - Con una app abierta, el botón "‹ Inicio" de arriba a la izquierda (en la barra de la hora) vuelve a la pantalla de inicio. En ordenador también vale la tecla Esc.
  - Mantener pulsada la barra de arriba (la de la hora) 1 segundo = bloquear el móvil.

## Dónde está

Todo el juego está en un único archivo: `docs/index.html`.
Se abre directamente en el navegador. Para cambiar el código: abre la consola del navegador con el juego cargado, ejecuta `hashCode('1234')`
y pega el resultado en `CONFIG.passHash`, al principio del script.

## Jugar en el móvil

La web se publica con GitHub Pages desde la carpeta `docs/` de `main`:
https://markini7.github.io/El-Secreto/

Para tenerlo como app: ábrelo en Safari, pulsa Compartir → "Añadir a pantalla de inicio".
En Android (Chrome): menú ⋮ → "Añadir a pantalla de inicio".
