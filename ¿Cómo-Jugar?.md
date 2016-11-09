Para jugar a los Juegos de Nikoli que soporta el Sistema se deben tener algunas consideraciones:

Para compilar el proyecto y poder jugarlo se debe:
1. Clonar el Repositorio o descargarlo.
1. Descargar Gradle en su versión más reciente.
1. Situarse en la carpeta principal del Proyecto.
1. Ejecutar el comando por consola: gradle build
1. Luego, se compilará el proyecto y ejecutando sólo el archivo generado en el punto anterior se podrá jugar a los Juegos desarrolados.

Para Jugar se deberá:
1. Como se ha explicado en el punto 5 se deberá ejecutar el archivo: ./ (con el nombre del juego que se desee jugar como único parámetro).
1. Ejecutar una jugada del tipo:
* play x y content  (donde x e y es la posición de la celda en el tablero y content es el contenido de la misma)
* undo (para deshacer una jugada)
* stop (para detener el juego. El mismo se dará por perdido)

