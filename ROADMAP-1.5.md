# Anotá 1.5 · Mejoras incluidas

[Descargar Anotá 1.5 para Android](README.md)

## Inicio y partidas

Estas reglas se aplican a Truco, Generala, UNO, 10.000, Chinchón, Escoba del 15, Tute y a todos los juegos que se incorporen en el futuro.

- [x] Quitar el botón exclusivo «Nueva partida de Truco» del inicio.
- [x] Al tocar cualquier juego, abrir su configuración inicial, incluso si hay una partida en curso.
- [x] Reservar «Continuar partida» para retomar una partida con los puntajes guardados.
- [x] Usar los mismos botones, diseño, ubicación y comportamiento en todos los anotadores.

| Acción | Qué pasa |
| --- | --- |
| Reiniciar partida | Pedir confirmación, volver a cero y seguir en el anotador con los mismos jugadores, equipos y configuración. |
| Terminar partida | Pedir confirmación, descartar la partida en curso, quitarla de «Continuar partida» y volver al inicio. |
| Volver ← | Salir al inicio y conservar el progreso para continuar después. |

- [x] Al cancelar una confirmación, dejar intacta la partida.
- [x] Registrar automáticamente en Historial y Estadísticas solo las partidas que terminen con un ganador. Reiniciar, terminar manualmente o volver al inicio no genera registros.

## UNO · Modalidad eliminatoria por defecto

- [x] Permitir agregar y quitar jugadores y editar sus nombres antes de empezar.
- [x] Ofrecer límites de 150, 200, 300 o 500 puntos y un valor personalizado.
- [x] Mostrar primero los totales acumulados en números grandes. Debajo aparecen el límite, «Anotar ronda» y el historial de rondas.
- [x] Sumar a cada jugador los puntos de las cartas que le quedaron. Quien alcance o supere el límite queda eliminado. Gana el último jugador en juego.

### Una sola carga por ronda

- [x] Mostrar un campo por jugador activo y conservar cada valor al pasar al siguiente.
- [x] Actualizar los nuevos totales mientras se escribe y tomar los campos vacíos como cero.
- [x] Guardar todos los puntajes juntos al tocar «Guardar ronda» una sola vez.

**Ejemplo con límite de 150 puntos**

| Jugador | Acumulado | Esta ronda | Nuevo total |
| --- | ---: | ---: | ---: |
| Ana | 120 | 30 | **150** |
| Leo | 85 | 40 | **125** |
| Sol | 110 | En blanco | **110** |

Al guardar, Ana queda eliminada por alcanzar el límite. Leo y Sol siguen jugando. La ronda queda visible en el anotador y la partida todavía no entra en el historial general.

## Truco

- [x] Permitir restar puntos a cualquiera de los dos equipos desde el marcador en las vistas Tradicional, Numérico y Mixto.

## Chinchón

- [x] Permitir corregir una anotación directamente en la tabla de rondas y recalcular los totales.
- [x] Mostrar a quién le toca repartir y actualizar el turno al pasar a la siguiente ronda.
- [x] Quitar «Detalle de jugadas» porque la tabla ya muestra las anotaciones de cada ronda.

### Cierre o corte

- [x] Quitar la opción «Cierre con comodín (−25)».
- [x] Permitir elegir en cada ronda cómo puntúa quien corta. Así, cada grupo puede jugar con o sin el descuento de 10 puntos.

| Opción | Puntos para quien corta |
| --- | ---: |
| Cierre normal | 0 |
| Sin cartas sueltas | −10 |

Si el grupo juega sin descuento, puede elegir «Cierre normal» incluso cuando quien corta se queda sin cartas sueltas.
