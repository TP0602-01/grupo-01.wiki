Para jugar a los Juegos de Nikoli que soporta el Sistema se deben tener algunas consideraciones:

Para compilar el proyecto y poder jugarlo se debe:
* Clonar el Repositorio o descargarlo.
* Descargar Gradle en su versión más reciente.
* Situarse en la carpeta principal del Proyecto.
* Ejecutar el comando por consola: gradle build
* Luego, se compilará el proyecto se generará el archivo ejecutable del juego (lo llamaremos archivoGenerado)
* También se puede utilizar InteliJ y clonar el proyecto dentro del mismo (indicando que se compilará con Gradle), y dirigiéndose a View -> Tool Windows -> Gradle y seleccionando Gradle.build dentro de la ventana se compilará el proyecto y ejecutando el Sistema desde la clase Main también se podrá jugar.

Para Jugar se deberá:
* Para jugar a los Juegos desarrolados se deberá ejecutar el archivo: ./archivoGenerado (con el nombre del juego que se desee jugar como único parámetro).
* Ejecutar una jugada del tipo:

1. play x y content  (donde x e y es la posición de la celda en el tablero y content es el contenido de la misma)
1. undo (para deshacer una jugada)
1. stop (para detener el juego. El mismo se dará por perdido)

* Además en la vista principal se podrán ver las jugadas válidas que el usuario puede realizar. En caso de no cumplir alguna, se informará de dicho error.
* En caso de que el Usuario realice una jugada que viole más de 2 conjuntos de los que en la anterior jugada se violaban, la jugada se determina inválida.
