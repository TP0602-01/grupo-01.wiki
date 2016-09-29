## Flujo del Programa
La idea del flujo del programa es: Al iniciar, desde el módulo principal se cargan los archivos de configuración y se crean las estructuras que permitirán jugar el juego: el **Tablero** junto con sus **Celdas**, la **Vista** y las **Reglas** con sus **Caminos** definidos.
Luego, se permite que el **Usuario** realice jugadas, las cuales se ingresan en el tablero, este modifica la celda correspondiente y notifica a la **Vista** que se produjo un cambio en el **Modelo**. 
Al completarse el tablero, éste chequea cada una de las reglas que posee y en caso que cada una de ellas se cumpla, se notifica al Usuario que ha ganado el juego.
Para chequearse las reglas, éstas recorren un camino de celdas predefinido y chequean que la Regla se cumpla para ese conjunto de celdas.

El Flujo del programa descripto puede verse en el siguiente diagrama:
[Diagrama de Flujo](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-del-Flujo-del-Programa)