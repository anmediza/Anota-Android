# Anotá 1.5 · Plan de mejoras

**En planificación.** Las casillas indican qué cambios quedan pendientes. La versión disponible para descargar sigue siendo [Anotá 1.4.1](README.md).

## Inicio y partidas

Estas reglas se aplicarán a Truco, Generala, UNO, 10.000, Chinchón, Escoba del 15, Tute y a todos los juegos que se incorporen en el futuro.

- [ ] Quitar el botón exclusivo «Nueva partida de Truco» del inicio.
- [ ] Al tocar cualquier juego, abrir su configuración inicial, incluso si hay una partida en curso.
- [ ] Reservar «Continuar partida» para retomar una partida con los puntajes guardados.
- [ ] Usar los mismos botones, diseño, ubicación y comportamiento en todos los anotadores.

| Acción | Qué pasará |
| --- | --- |
| Reiniciar partida | Pedir confirmación, volver a cero y seguir en el anotador con los mismos jugadores, equipos y configuración. |
| Terminar partida | Pedir confirmación, descartar la partida en curso, quitarla de «Continuar partida» y volver al inicio. |
| Volver ← | Salir al inicio y conservar el progreso para continuar después. |

- [ ] Al cancelar una confirmación, dejar intacta la partida.
- [ ] Registrar automáticamente en Historial y Estadísticas solo las partidas que terminen con un ganador. Reiniciar, terminar manualmente o volver al inicio no generará registros.

## UNO · Modalidad eliminatoria por defecto

- [ ] Permitir agregar y quitar jugadores y editar sus nombres antes de empezar.
- [ ] Ofrecer límites de 150, 200, 300 o 500 puntos y un valor personalizado.
- [ ] Mostrar primero los totales acumulados en números grandes. Debajo irán el límite, «Anotar ronda» y el historial de rondas.
- [ ] Sumar a cada jugador los puntos de las cartas que le quedaron. Quien alcance o supere el límite queda eliminado. Gana el último jugador en juego.

### Una sola carga por ronda

- [ ] Mostrar un campo por jugador activo y conservar cada valor al pasar al siguiente.
- [ ] Actualizar los nuevos totales mientras se escribe y tomar los campos vacíos como cero.
- [ ] Guardar todos los puntajes juntos al tocar «Guardar ronda» una sola vez.

**Ejemplo con límite de 150 puntos**

| Jugador | Acumulado | Esta ronda | Nuevo total |
| --- | ---: | ---: | ---: |
| Ana | 120 | 30 | **150** |
| Leo | 85 | 40 | **125** |
| Sol | 110 | En blanco | **110** |

Al guardar, Ana queda eliminada por alcanzar el límite. Leo y Sol siguen jugando. La ronda queda visible en el anotador y la partida todavía no entra en el historial general.

## Truco

- [ ] Permitir restar puntos a cualquiera de los dos equipos desde el marcador en las vistas Tradicional, Numérico y Mixto.

## Chinchón

- [ ] Permitir corregir una anotación directamente en la tabla de rondas y recalcular los totales.
- [ ] Mostrar a quién le toca repartir y actualizar el turno al pasar a la siguiente ronda.
- [ ] Quitar «Detalle de jugadas» porque la tabla ya muestra las anotaciones de cada ronda.

### Cierre o corte

- [ ] Quitar la opción «Cierre con comodín (−25)».
- [ ] Permitir elegir en cada ronda cómo puntúa quien corta. Así, cada grupo puede jugar con o sin el descuento de 10 puntos.

| Opción | Puntos para quien corta |
| --- | ---: |
| Cierre normal | 0 |
| Sin cartas sueltas | −10 |

Si el grupo juega sin descuento, puede elegir «Cierre normal» incluso cuando quien corta se queda sin cartas sueltas.
