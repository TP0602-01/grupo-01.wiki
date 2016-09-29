## Diseño de Paquetes: MVC
Para realizar el Diseño del **Motor de Generación** de Juegos del tipo "Nikoli" lo primero que se planteó fue utilizar el Patrón de Arquitectura: **MVC**. Esta consideración se realizó ya que al separar la **Vista** del **Controlador** y del **Modelo** se obtiene un mayor control sobre cada una de estas separando los conceptos y genera un desacoplamiento entre las mismas.
En el siguiente Diagrama de Paquetes puede verse el diseño del Patrón aplicado sobre nuestra aplicación:


Como puede verse existe una clase **InputController** dentro del paquete Controller que es la encargada de realizar la interacción con el Usuario, recibiendo como entrada las jugadas que el usuario desea realizar.
Este controlador es quién interactúa con el Tablero del Juego (**GameBoard**) realizando las jugadas (inserciones).

Para realizar la interacción entre el modelo y la vista se decidió utilizar el Patrón de Diseño: **Observer**. Esta decisión se tomó para dejar que la Vista cambie sólo cuando el Modelo cambia. De esta forma, al realizarse alguna jugada (inserción en el Tablero del Modelo), este (que es del tipo Observable) notifica al Tablero de Vista (**BoardView**) (que es del tipo Observer).
El Tablero de Vista es quien se encargar de dibujar el tablero, a partir de un conjunto de Celdas de Vista (**CellView**). Estas celdas tienen la propiedad de saber dibujar a una Celda del Modelo (**Cell**), por lo tanto, cuando se requiere que el tablero del Juego sea dibujado, BoardView recorre todo el conjunto de CellView que posee e indica a cada CellView que se dibuje.


## Diseño del Modelo
Distinguimos dos módulos importantes dentro del modelo. Estos son: el Tablero junto con las Celdas y las Reglas junto con los Caminos

### Tablero
Como ya se ha explicado anteriormente, el Modelo consta de un Tablero GameBoard que contiene un conjunto de celdas, las cuales a su vez pueden ser de distintos tipos, y dependiendo de qué juego se desarrolle, se aplicarán una o más de ellas.
_Nota_: Para la primera versión del Motor de Generación las celdas pueden ser del tipo: InputCell (pueden modificarse por el usuario. Contienen un valor), NullCell (representa un espacio ocupado dentro del tablero que no puede ser modificado y no carece de uso) y FixedCell (representa una celda que si bien no puede ser modificada es utilizada para definir las reglas del juego).
Decidimos abstraer los tipos de Celdas mediante una Interfaz Celda para que el tablero solo trate con abstracciones y no con implementaciones de celdas. De esta manera, nos queda un modelo extensible para agregar nuevos tipos de celdas.

### Reglas
