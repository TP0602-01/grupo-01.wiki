## Diseño de Paquetes: MVC
Con respecto al diseño de paquetes a mas alto nivel y al utilizado en la versión 1.0, podemos afirmar que ya que el diseño fue lo suficientemente extensible, fue utilizado completamente de la misma manera; por lo tanto, se sigue teniendo un modelo en el cual la Vista se encuentra separada del Modelo y también del Controlador utilizando el Diseño MVC. De esta forma, al igual que en la anterior versión, al cambiar el modelo, utilizando el Patron Observer, la Vista es notificada de este cambio, mientras que el Controlador es quien realiza los cambios en el modelo.
[Diagrama de Paquetes](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-Paquetes)

## Diseño del Modelo
Para encarar la nueva versión del modelo, es necesario aclarar los problemas que se tuvieron en la primera versión (1.0) y que llevaron a que se deba realizar otra versión del modelo.
Por ese motivo, resaltamos que el problema que mas repercusión tuvo en el modelo, fue el hecho de que el modelo planteado no era suficientemente genérico, abierto a cambios y cerrado a extensiones. Esto pudimos verlo con claridad ya que al querer agregar un nuevo juego a la versión 1.0, si bien se pudo terminarlo, llevo un tiempo prudente el cambio, se tuvieron que realizar varias modificaciones al código, quedando no tan presentable como antes de agregar el nuevo juego.
En base a este problema se pensaron los siguientes cambios:

1) En V1.0 se definieron los conjuntos a partir de Walks, donde, se indicaba una posición inicial, una dirección y se recorrían las celdas del recorrido; luego, a partir de estas se aplicaban las reglas. En V2.0 la idea de Walk se elimino completamente; en lugar de eso se definio la idea de Conjuntos, en los que directamente se indican las celdas que están incluidas en dicho conjunto y las Reglas se aplican sobre estos conjuntos (y no alreves como ocurría antes); mas adelante se profundizara esta idea.

2) En V1.0 la entidad que contenía todas las reglas era el Tablero, que al mismo tiempo contenía todas las celdas y al mismo tiempo chequeaba que estas se cumplieran; por lo tanto, se decidió separar las responsabilidades de Tablero y se paso a tener una entidad llamada Game quien conoce al Tablero (que ahora solo es un conjunto de celdas), y contiene a todos los Conjuntos (por separado). Esta entidad también posee la responsabilidad de chequear si el juego ha terminado o no; mas adelante se profundizara esta idea.

3) Otra de las cuestiones que notamos en la versión 1.0 era que los conjuntos solo podían ser fijos y había muchos juegos que no podían ser representados ya que dependían de conjuntos variables; por lo tanto, esto llevo a pensar a los conjuntos de otra manera. Los conjuntos de celdas, ahora, son representados con Grafos. Esta idea se tomo ya que la representación de grafos como conjuntos de celdas agrega la extensibilidad de poder agregar nuevas celdas y nuevas uniones entre ellas, de esta forma, ademas pueden formarse recorridos por ejemplo (que podrán ser utilizados en los nuevos juegos de esta versión)

El Diagrama de clases del mismo puede observarse en el siguiente diagrama:
[Diagrama de Clases: Modelo](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-clases:-Modelo)
CAMBIAR DIAGRAMA POR ACTUAL

### Game
Como ya se ha mencionado, el sistema utiliza una Clase Game que es quién controla que todas las reglas del juego se chequeen correctamente. Esto lo lleva a cabo cada vez que se realiza una jugada, ya que, luego de ingresar en el Tablero (Board) el valor ingresado por el usuario, Game actualiza lo que llamamos el Conjunto Variable (conjunto de celdas relacionadas entre si en forma de grafo que según el valor que ingresa el usuario en la celda permite formar una o más conexiones), y luego chequea que todos los conjuntos cumplan con las reglas que tienen asociadas. En caso que alguno no las cumpla, determina que el juego aún no se ha terminado y se vuelve a realizar una jugada.
Lo que si se conservó con respecto a la versión 1.0 es que existe una entidad llamada GameLoop que mediante una clase llamada InputCellData que permite ingresar y validar las jugadas que realiza el Usuario y luego éstas son ingresadas en el Modelo mediante el Game.
 
### Tablero
El tablero en este nuevo modelo pasó a ser sólo una representación física de las celdas, es decir es el encargado de guardar su estado, posición y valor. Este en controlado por el Game para ingresar los valores en las celdas, y es inicializado por el GameParser (que carga el estado inicial)

### Reglas
Si bien la idea de Regla se mantuvo, ahora las Reglas no contienen un conjunto a chequear, sino que éstas reciben por parámetro un Grafo de celdas para chequear, y según el tipo de regla, se chequeará el conjunto de celdas (grafo) de distinta manera.

### Grafo
Una de las entidades que se agregaron respecto a la versión anterior fue la entidad Grafo. Esta representa un conocido Grafo, pero de celdas, en el que se encuentra toda la información de las conexiones entre celdas. La idea de crearla fue la de tener una entidad que represente un conjunto de celdas y defina un conjunto de conexiones entre las mismas; de esta manera se puede abstraerse de tener cualquier tipo de conjunto de celdas, no importa la posición que tenga en el tablero (así, se puede ver una gran diferencia con la versión anterior, dónde los conjuntos sólo se definían en Columnas, Filas o regiones cuadradas).

### Conjunto
Esta fue otra de las entidades que se agregaron con respecto a la primera versión. Ahora un Conjunto contiene un Grafo de celdas y un conjunto de reglas a aplicar sobre ese Grafo. La idea de crear esta entidad fue la de abstraer la idea de que una regla contenga una lista de conjuntos a evaluar y cambiarla por la idea de que una regla en realidad sea una herramienta para saber si un conjunto es válido con respecto a esa regla o no y que la entidad Grafo, sólo sepa interpretar cómo están conectadas las celdas. De esta manera, al chequearse un Conjunto, se chequean todas las reglas que contiene para cierto Grafo de Celdas.

### Conjuntos Variables
Como ya se ha mencionado, los conjuntos Fijos son aquellos conjuntos de celdas que son cargados de archivos y no cambian en tiempo de ejecución, pero aún ha quedado por mencionar qué son los Conjuntos Variables. Éstos, a diferencia de los Fijos, sí cambian en tiempo de ejecución y por ahora son utilizados para juegos como Country Road, Gokigen Naname y Slitherlink. En estos tipos de juegos, cuando el Usuario ingresa una jugada que cambia el valor de una celda, una estructura llamada (Linker) es responsable de determinar si ese valor ingresado en esa celda implica que ésta sea ingresada o sacada de un conjunto (se agregue una arista al Grafo entre la celda mencionada y alguna de sus vecinas); y ¿Cómo hace esto?. El Linker, posee toda la información de qué valor debe tener tal celda para ser linkeada con otra vecina. Esta información es cargada de un archivo, para que pueda ser genérica la creación de cada juego, es decir, sólo se deba indicar la información de Linkeo desde un archivo.

## Diseño de la Vista
La configuración de las vistas se lo pensó de la forma que...