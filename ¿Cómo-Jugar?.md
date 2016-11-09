Para jugar a los Juegos de Nikoli que soporta el Sistema se deben tener algunas consideraciones:

Para compilar el proyecto y poder jugarlo se debe:
* Clonar el Repositorio o descargarlo.
* Descargar Gradle en su versión más reciente.
* Situarse en la carpeta principal del Proyecto.
* Ejecutar el comando por consola: gradle build
* Luego, se compilará el proyecto y ejecutando sólo el archivo generado en el punto anterior se podrá jugar a los Juegos desarrolados.

Para Jugar se deberá:
* Como se ha explicado en el punto 5 se deberá ejecutar el archivo: ./ (con el nombre del juego que se desee jugar como único parámetro).
* Ejecutar una jugada del tipo:

1. play x y content  (donde x e y es la posición de la celda en el tablero y content es el contenido de la misma)
1. undo (para deshacer una jugada)
1. stop (para detener el juego. El mismo se dará por perdido)

* Además en la vista principal se podrán ver las jugadas válidas que el usuario puede realizar. En caso de no cumplir alguna, se informará de dicho error.

