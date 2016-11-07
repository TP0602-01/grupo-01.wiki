## Diseño de Paquetes: MVC
Para realizar el Diseño del **Motor de Generación** de Juegos del tipo "Nikoli" lo primero que se planteó fue utilizar el Patrón de Arquitectura: **MVC**. Esta consideración se realizó ya que al separar la **Vista** del **Controlador** y del **Modelo** se obtiene un mayor control sobre cada una de estas separando los conceptos y genera un desacoplamiento entre las mismas.
En el siguiente Diagrama de Paquetes puede verse el diseño del Patrón aplicado sobre nuestra aplicación:
[Diagrama de Paquetes](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-Paquetes)

Como puede verse existe un **Controller** que es el encargado de realizar la interacción con el Usuario, recibiendo como entrada las jugadas que el usuario desea realizar.
Este controlador es quién interactúa con el Juego (**Game**) realizando las jugadas (inserciones) e informando el estado de las mismas.
En el modelo existe una entidad llamada GameLoop que mediante una clase llamada InputCellData permite ingresar y validar las jugadas que realiza el Usuario y luego éstas son ingresadas en el Modelo mediante el Game.

Para realizar la interacción entre el modelo y la vista se decidió utilizar el Patrón de Diseño: **Observer**. Esta decisión se tomó para dejar que la Vista cambie sólo cuando el Modelo cambia. De esta forma, al realizarse alguna jugada (inserción en el Tablero del Modelo), este (que es del tipo Observable) notifica al Tablero de Vista (**BoardView**) (que es del tipo Observer).
El Tablero de Vista es quien se encargar de dibujar el tablero, a partir de un conjunto de Celdas de Vista (**CellView**). Estas celdas tienen la propiedad de saber dibujar a una Celda del Modelo (**Cell**), por lo tanto, cuando se requiere que el tablero del Juego sea dibujado, BoardView recorre todo el conjunto de CellView que posee e indica a cada CellView que se dibuje.


## Diseño del Modelo

[Diagrama de Clases: Modelo](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-clases:-Modelo)


### Game
Como ya se ha mencionado, el sistema utiliza una entidad Game que es quién permite ingresar las jugadas del usuario y controla que todas las reglas del juego se chequeen correctamente. Esto lo lleva a cabo cada vez que se realiza una jugada, ya que, luego de ingresar en el Tablero (Board) el valor ingresado por el usuario, Game actualiza lo que llamamos el Linker (conjunto de celdas relacionadas entre si en forma de grafo que según el valor que ingresa el usuario en la celda permite formar una o más conexiones), y luego chequea que todos los conjuntos cumplan con las reglas que tienen asociadas. En caso que alguno no las cumpla, determina que el juego aún no se ha terminado y se vuelve a realizar una jugada.

 
### Link Manager


### Tablero
El tablero se define como una matriz de celdas, al cuál se puede acceder a cada una de ellas y modificar su contenido. Éste es controlado por el Game para ingresar los valores en las celdas, y es inicializado por el GameParser (que carga el estado inicial de las mismas). 

### Celdas
Las celdas se definen dentro del modelo como la únidad mínima que contiene información del tipo: posición (x, y dentro del tablero) y contenido y representa un nodo de un grafo, que puede estar linkeado a otras celdas. Éstas son utilizadas para definir conjuntos (conjuntos de celdas) y utilizadas para, a partir de su información contenida, determina si dicha celda debe estar linkeada a otra y para ser evaluada por las reglas.



### Reglas
La idea de las reglas es simple e intuitiva, pero aún así son una de las entidadades más importantes del sistema. Éstas son cargadas desde un archivo y su función es evaluar si un conjunto de celdas cumple con la regla que se evalúa; para lo cual, como explicaremos más adelante existen distintos tipos de reglas.

### Grafo
Una de las entidades que se agregaron respecto a la versión anterior fue la entidad Grafo. Esta representa un conocido Grafo, pero de celdas, en el que se encuentra toda la información de las conexiones entre celdas. La idea de crearla fue la de tener una entidad que represente un conjunto de celdas y defina un conjunto de conexiones entre las mismas; de esta manera se puede abstraerse de tener cualquier tipo de conjunto de celdas, no importa la posición que tenga en el tablero (así, se puede ver una gran diferencia con la versión anterior, dónde los conjuntos sólo se definían en Columnas, Filas o regiones cuadradas).

### Conjunto
Esta fue otra de las entidades que se agregaron con respecto a la primera versión. Ahora un Conjunto contiene un Grafo de celdas y un conjunto de reglas a aplicar sobre ese Grafo. La idea de crear esta entidad fue la de abstraer la idea de que una regla contenga una lista de conjuntos a evaluar y cambiarla por la idea de que una regla en realidad sea una herramienta para saber si un conjunto es válido con respecto a esa regla o no y que la entidad Grafo, sólo sepa interpretar cómo están conectadas las celdas. De esta manera, al chequearse un Conjunto, se chequean todas las reglas que contiene para cierto Grafo de Celdas.

### Conjuntos Variables
Como ya se ha mencionado, los conjuntos Fijos son aquellos conjuntos de celdas que son cargados de archivos y no cambian en tiempo de ejecución, pero aún ha quedado por mencionar qué son los Conjuntos Variables. Éstos, a diferencia de los Fijos, sí cambian en tiempo de ejecución y por ahora son utilizados para juegos como Country Road, Gokigen Naname y Slitherlink. En estos tipos de juegos, cuando el Usuario ingresa una jugada que cambia el valor de una celda, una estructura llamada (Linker) es responsable de determinar si ese valor ingresado en esa celda implica que ésta sea ingresada o sacada de un conjunto (se agregue una arista al Grafo entre la celda mencionada y alguna de sus vecinas); y ¿Cómo hace esto?. El Linker, posee toda la información de qué valor debe tener tal celda para ser linkeada con otra vecina. Esta información es cargada de un archivo, para que pueda ser genérica la creación de cada juego, es decir, sólo se deba indicar la información de Linkeo desde un archivo.

### Construccion de Reglas y Celdas: Factories
Para la creación de los tipos de celdas de Vistas, de Celdas, de Reglas y de Caminos se estableció que los mismos sean cargados desde dos archivos distintos (uno con reglas y caminos y otro con la estructura del tablero (celdas)).
A partir de la información obtenida de los archivos, el juego utiliza el Patrón **Factory Method** para realizar la creación de las entidades mencionadas. De esta manera delegamos la responsabilidad de crear cada tipo de entidad al Factory y nos abstraemos de qué tipo manejamos
TIPOS DE REGLAS
TIPOS DE CELDAS

## Diseño de la Vista


## Test
Una de las funcionalidades que vale la pena destacar es que cuando un usuario realiza una jugada, el Controlador guarda la misma en un archivo con el estado de la ejecución de la misma y un número indicando su jugada. Esto resultó de mucha utilidad ya que, al tener como resultado de la ejecución de jugadas un archivo con las mismas, la tarea de testear el resultado fue más sencilla.

## Conclusiones


### Ventajas y Desventajas del Modelo


### Cambios y modificaciones realizados desde el comienzo


### Conclusiones
