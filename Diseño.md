## Diseño de Paquetes: MVC
Para realizar el Diseño del **Motor de Generación** de Juegos del tipo "Nikoli" lo primero que se planteó fue utilizar el Patrón de Arquitectura: **MVC**. Esta consideración se realizó ya que al separar la **Vista** del **Controlador** y del **Modelo** se obtiene un mayor control sobre cada una de estas separando los conceptos y genera un desacoplamiento entre las mismas.
En el siguiente Diagrama de Paquetes puede verse el diseño del Patrón aplicado sobre nuestra aplicación:
[Diagrama de Paquetes](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-Paquetes)

Como puede verse existe un **Controller** que es el encargado de realizar la interacción con el Usuario, recibiendo como entrada las jugadas que el usuario desea realizar.
Este controlador es quién interactúa con el Tablero del Juego (**GameBoard**) realizando las jugadas (inserciones).

Para realizar la interacción entre el modelo y la vista se decidió utilizar el Patrón de Diseño: **Observer**. Esta decisión se tomó para dejar que la Vista cambie sólo cuando el Modelo cambia. De esta forma, al realizarse alguna jugada (inserción en el Tablero del Modelo), este (que es del tipo Observable) notifica al Tablero de Vista (**BoardView**) (que es del tipo Observer).
El Tablero de Vista es quien se encargar de dibujar el tablero, a partir de un conjunto de Celdas de Vista (**CellView**). Estas celdas tienen la propiedad de saber dibujar a una Celda del Modelo (**Cell**), por lo tanto, cuando se requiere que el tablero del Juego sea dibujado, BoardView recorre todo el conjunto de CellView que posee e indica a cada CellView que se dibuje.


## Diseño del Modelo
Distinguimos dos módulos importantes dentro del modelo. Estos son: el Tablero junto con las Celdas y las Reglas junto con los Caminos.
El Diagrama de clases del mismo puede observarse en el siguiente diagrama:
[Diagrama de Clases: Modelo](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-clases:-Modelo)

### Tablero
Como ya se ha explicado anteriormente, el Modelo consta de un Tablero **GameBoard** que contiene un conjunto de celdas, las cuales a su vez pueden ser de distintos tipos, y dependiendo de qué juego se desarrolle, se aplicarán una o más de ellas.

_Nota_: Para la primera versión del Motor de Generación, se definió que las celdas puedan ser del tipo: **InputCell** (pueden modificarse por el usuario. Contienen un valor), **NullCell** (representa un espacio ocupado dentro del tablero que no puede ser modificado y no carece de uso) y **FixedCell** (representa una celda que si bien no puede ser modificada es utilizada para definir las reglas del juego).
Decidimos abstraer los tipos de Celdas mediante una Interfaz Celda para que el tablero solo trate con abstracciones y no con implementaciones de celdas. De esta manera, nos queda un modelo extensible para agregar nuevos tipos de celdas.

### Reglas
Las reglas, como el nombre lo indica, son las encargadas de verificar que se cumplen todas las condiciones explicitadas sobre un Juego, para que el Usuario pueda ganar el mismo. Éstas están representadas por una abstracción **Rule**, y se define sobre un camino, llamado **Walk**, que es quien se encarga de devolver un conjunto de Celdas para que la Regla se chequee en base a las mismas.

_Nota_: Para la primera versión del Motor de Generación, se definió que las Reglas puedan ser del tipo: 
NoRepetitionRule (dado un conjunto de celdas, verifica que no haya ninguna repetición de las mismas), SumRule (dado un conjunto de celdas, y un objeto suma, verifica que la suma de los contenidos de las celdas no supere el valor de la suma)
En el caso de los Walks, se definieron los siguientes tipos: **WalkRow** (dada una celda inicial, devuelve todas las celdas que se encuentren sobre su misma fila hasta que se encuentra un celda inválida), **WalkColum** (dada una celda inicial, devuelve todas las celdas que se encuentren sobre su misma columna hasta que se encuentra un celda inválida), **WalkRegion** (dada una celda inicial y una región devuelve todas las celdas que se encuentren sobre la región definida)

Se decidió definir una Abstracción Regla para que el Tablero pueda depender sólo de abstracciones y no de implementaciones y de esta manera, poder chequear las mismas sin saber qué tipo de Regla está evaluando.
En el caso de definir Caminos sobre los cuales la Regla se aplica, se tomó esta decisión para separar la idea de que una regla deba tener un sólo camino para recorrer, que sea predefinido. De esta manera, una Regla sólo depende de abstracciones y al querer utilizar un camino, puede recorrerlo sin saber de qué tipo es.

### Factories
Para la creación de los tipos de celdas de Vistas, de Celdas, de Reglas y de Caminos se estableció que los mismos sean cargados desde dos archivos distintos (uno con reglas y caminos y otro con la estructura del tablero (celdas)).
A partir de la información obtenida de los archivos, el juego utiliza el Patrón **Factory Method** para realizar la creación de las entidades mencionadas. De esta manera delegamos la responsabilidad de crear cada tipo de entidad al Factory y nos abstraemos de qué tipo manejamos


## Diseño de la Vista
La configuración de las vistas se lo pensó de la forma que cada tipo de celda posea un tipo de celda de vista que sepa cómo dibujarla, de esta manera el **BoardView** sólo trabaja con la abstracción **Cell** y con cada tipo de celda. Así queda un modelo extensible para agregar nuevos tipos de celdas.
Nota: Los tipos de celdas que se crearon son: **DataCellView** (que sabe cómo dibujar una **InputCell** ), **KakuroCellView** (que sabe cómo dibujar una **KakuroCell** ) y **NullCellView** (que sabe cómo dibujar una **NullCell** )