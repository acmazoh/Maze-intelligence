# Proyecto Final
## Integrantes
- Samuel Montoya 
- Andres Mazo
- Santiago Lafont
## Juego de laberinto en Jack

Este proyecto es un juego hecho en el lenguaje Jack para la plataforma nand2tetris. El jugador aparece en un laberinto, debe llegar al punto de victoria y evitar que el enemigo lo alcance.

## Objetivo del juego

El objetivo es mover al jugador hasta el punto de victoria. Si el jugador llega al punto, aparece una pantalla negra con el mensaje `YOU WIN`. Si el enemigo alcanza al jugador, aparece una pantalla negra con el mensaje `GAME OVER`.

## Controles

El jugador se puede mover con las flechas del teclado o con WASD:

- Arriba: flecha arriba, `W` o `w`
- Abajo: flecha abajo, `S` o `s`
- Izquierda: flecha izquierda, `A` o `a`
- Derecha: flecha derecha, `D` o `d`

Al iniciar, el juego muestra `PRESS ANY KEY`. Mientras se espera una tecla, la semilla pseudoaleatoria cambia. Por eso las posiciones iniciales pueden variar dependiendo del momento en que se presione la tecla.

## Archivos principales

- `Main.jack`: controla el flujo principal del juego.
- `Map.jack`: crea, valida y dibuja el laberinto.
- `Player.jack`: maneja la posicion, movimiento y dibujo del jugador.
- `Enemy.jack`: maneja la posicion, estado y dibujo del enemigo.
- `EnemyAI.jack`: decide el estado del enemigo y calcula distancias.
- `EnemyMovement.jack`: contiene la logica de persecucion y movimiento del enemigo.

Los archivos `.vm` son la version compilada que usa el VM Emulator.

## Funcionamiento general

`Main.main()` crea el mapa, espera una tecla inicial y genera posiciones pseudoaleatorias para el jugador, el enemigo y el punto de victoria.

Las posiciones no se eligen libremente en cualquier lugar: deben estar dentro de celdas validas del laberinto. Ademas, se controlan las distancias para que el juego no empiece de forma injusta:

- El enemigo aparece a una distancia entre `12` y `22` del jugador.
- El punto de victoria aparece al menos a distancia `10` del jugador.
- El punto de victoria aparece a una distancia entre `6` y `16` del enemigo.

Esto hace que el jugador tenga espacio para empezar, pero que el enemigo siga siendo una amenaza cerca de la ruta hacia la meta.

## Mapa

El mapa mide `32` columnas por `16` filas. Cada celda mide `16 x 16` pixeles, por eso ocupa toda la pantalla de `512 x 256`.

En `Map.jack`, el arreglo `cells` guarda el estado de cada celda:

- `1` significa pared.
- `0` significa camino libre.

El metodo `init()` primero llena todo el mapa con paredes y luego abre pasillos usando:

- `openCell(row, col)`: abre una celda especifica.
- `openHorizontal(row, firstCol, lastCol)`: abre un tramo horizontal.

El metodo `canMove(row, col)` revisa si una posicion esta dentro del mapa y si no es pared. Tanto el jugador como el enemigo usan esta funcion para evitar atravesar muros.

## Jugador

`Player.jack` guarda la fila y columna actual del jugador. Tambien guarda la posicion anterior para poder borrar el dibujo anterior cuando se mueve.

El movimiento tiene un estilo parecido a Pac-Man:

1. Se guarda la ultima direccion presionada como direccion pendiente.
2. Si esa direccion ya es posible, se activa.
3. El jugador sigue avanzando en la direccion activa mientras no choque con una pared.
4. Si choca, se detiene hasta que haya una nueva direccion valida.

## Enemigo

`Enemy.jack` guarda la posicion del enemigo y permite moverlo con `moveTo(newRow, newCol, gameMap)`. Ese metodo solo actualiza la posicion si la nueva celda es valida.

`EnemyAI.jack` hace que el enemigo persiga siempre al jugador. Si el enemigo esta en la misma celda que el jugador, devuelve estado `3`. En cualquier otro caso devuelve estado `2`, que significa perseguir.

`EnemyMovement.jack` mueve al enemigo hacia el jugador:

1. Intenta acercarse por fila.
2. Si no puede, intenta acercarse por columna.
3. Si esta bloqueado, prueba movimientos laterales.
4. Como ultimo recurso, intenta cualquier direccion valida para no quedarse quieto.

## Pantallas finales

`Main.showEndScreen(message)` pinta toda la pantalla de negro y escribe un mensaje en blanco.

Se usa para:

- `YOU WIN`, cuando el jugador llega al punto de victoria.
- `GAME OVER`, cuando el enemigo alcanza al jugador.

Despues de mostrar el mensaje, el programa llama a `Sys.halt()`.

## Flujo del juego

1. Se crea el mapa.
2. Se espera una tecla inicial.
3. Se generan posiciones validas para jugador, enemigo y meta.
4. Se dibujan el mapa, la meta, el jugador y el enemigo.
5. En cada ciclo:
   - Se lee el teclado.
   - Se mueve el jugador.
   - Se revisa si gano.
   - Se calcula el estado del enemigo.
   - El enemigo persigue al jugador.
   - Se revisa si el enemigo alcanzo al jugador.
   - Se espera un momento con `Sys.wait(150)`.

