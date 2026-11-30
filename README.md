# El Secreto

Juego de misterio que ocurre dentro de un teléfono antiguo de pantalla táctil.
El jugador empieza con el móvil bloqueado y tiene que investigar para descubrir el código.

## Estado actual

Versión base de la interfaz, todavía sin misterio:

- Pantalla de bloqueo con "desliza para desbloquear" y código de 4 cifras (por ahora **0000**).
- Pantalla de inicio con 12 apps y 4 en el dock.
- Apps que funcionan: Calculadora, Notas (se guardan), Fotos (carrete y visor), Mensajes,
  Calendario, Reloj (reloj mundial y cronómetro), Teléfono (teclado), Mail, Ajustes
  (modo avión, brillo, fondo de pantalla), iPod, Bolsa, Tiempo.
- Safari, Mapas y Vídeos muestran "sin conexión a Internet".
- Botón de inicio (cierra la app) y botón de reposo (bloquea el móvil).

## Dónde está

Todo el juego está en un único archivo: `docs/index.html`.
Se abre directamente en el navegador. El código de desbloqueo se cambia en `CONFIG` al principio del script.
