# Unlock This Phone

Juego de misterio que ocurre dentro de un teléfono antiguo de pantalla táctil.
El jugador empieza con el móvil bloqueado y tiene que investigar para descubrir el código.

## Estado actual

Versión base de la interfaz, todavía sin misterio:

- Pantalla de bloqueo con "desliza para desbloquear". El fondo (incrustado en el HTML) es la foto de Buzz Aldrin en la Luna
  (Apolo 11, NASA, AS11-40-5875: Aldrin saludando a la bandera, dominio público) y el código es el año de esa foto.
- Se puede fallar el código sin límite; a partir del tercer fallo aparece un botón de pista.
- El código no aparece tal cual en el archivo: solo se guarda su huella (hash).
- El móvil está vacío salvo lo que forma parte de la prueba, y empieza con el modo avión activado.
- Primer paso: en Fotos hay un teclado con los números desordenados (cada número indica en qué orden
  se pulsa esa tecla). Al llamar al número que sale, descuelgan, cuelgan y llega un SMS.
- Las apps funcionan como en un móvil de la época: Teléfono (con llamadas recientes), Mensajes
  (recibir y enviar), Notas, Calculadora, Calendario, Reloj, Ajustes (modo avión, brillo, fondo)...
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

## Idioma

El juego está en español e inglés. Sale en el idioma del navegador y se cambia en Ajustes › General › Idioma.
Los textos se traducen con el diccionario `EN_DICT` del script; lo que afecta a las pruebas (nota de la tienda, combinación L/R, formato de los decimales) está en el propio código.
