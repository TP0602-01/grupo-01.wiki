La idea del flujo del programa en la versión final es la siguiente: 

Al iniciar, desde el módulo principal se cargan los archivos de configuración (estructura del tablero, conjuntos de celdas, reglas, información de linkeo de celdas y jugadas permitidas para validar con el usuario) y se crean las estructuras que permitirán jugar el juego: el Tablero junto con sus Celdas, la Vista, los Conjuntos de Celdas, las Reglas y un Grafo que posee toda la información del linkeo entre celdas. 
Tanto el Tablero como los Conjuntos son pasados por parámetro a un Game, que será quién controle el ingreso de las jugadas y sea responsable de chequear las Reglas.

Luego, se permite que el Usuario realice jugadas, las cuales se ingresan en el tablero, modificando el contenido de la celda correspondiente además de notificar a la Vista que se produjo un cambio en el Modelo (para que sea actualizada) se actualizan las conexiones entre celdas mediante el Linker. Por otro lado, se chequean todas las Reglas de cada Conjunto y en caso de que todas las reglas sean válidas, se da por terminado el Juego con un estado Ganado.
En caso que la jugada cause que haya más de 2 reglas inválidas de las que habían antes de ingresarse la jugada, entonces, invalida la jugada (se toma como jugada inválida).

El Flujo del programa descripto puede verse en el siguiente diagrama:

[Diagrama de Flujo](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-del-Flujo-del-Programa-Final)
