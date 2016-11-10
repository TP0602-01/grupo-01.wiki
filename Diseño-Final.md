## Diseño de Paquetes: MVC
Para realizar el Diseño del **Motor de Generación** de Juegos del tipo "Nikoli" lo primero que se planteó fue utilizar el Patrón de Arquitectura: **MVC**. Esta consideración se realizó ya que al separar la **Vista** del **Controlador** y del **Modelo** se obtiene un mayor control sobre cada una de estas separando los conceptos y genera un desacoplamiento entre las mismas.
En el siguiente Diagrama de Paquetes puede verse el diseño del Patrón aplicado sobre nuestra aplicación:
[Diagrama de Paquetes](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-de-Paquetes)

Como puede verse existe un **Controller** que es el encargado de realizar la interacción con el Usuario, recibiendo como entrada las jugadas que el usuario desea realizar.
Este controlador es quién interactúa con el Juego (**Game**) realizando las jugadas (inserciones) e informando el estado de las mismas.
En el modelo existe una entidad llamada GameLoop que mediante una clase llamada InputCellData permite ingresar y validar las jugadas que realiza el Usuario y luego éstas son ingresadas en el Modelo mediante el Game.
[Diagrama de Controlador](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-Controlador-Final)

Para realizar la interacción entre el modelo y la vista se decidió utilizar el Patrón de Diseño: **Observer**. Esta decisión se tomó para dejar que la Vista cambie sólo cuando el Modelo cambia. De esta forma, al realizarse alguna jugada (inserción en el Tablero del Modelo), este (que es del tipo Observable) notifica al Tablero de Vista (**BoardView**) (que es del tipo Observer).
El Tablero de Vista es quien se encargar de dibujar el tablero, a partir de un conjunto de Celdas de Vista (**CellView**). Estas celdas tienen la propiedad de saber dibujar a una Celda del Modelo (**Cell**), por lo tanto, cuando se requiere que el tablero del Juego sea dibujado, BoardView recorre todo el conjunto de CellView que posee e indica a cada CellView que se dibuje.


## Diseño del Modelo

[Diagrama de Modelo](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-Modelo-Final)


### Juego (Game)
Como ya se ha mencionado, el sistema utiliza una entidad Game que es quién permite ingresar las jugadas del usuario y controla que todas las reglas del juego se chequeen correctamente. Esto lo lleva a cabo cada vez que se realiza una jugada, ya que, luego de ingresar en el Tablero (Board) el valor ingresado por el usuario, Game actualiza lo que llamamos el Linker (conjunto de celdas relacionadas entre si en forma de grafo que según el valor que ingresa el usuario en la celda permite formar una o más conexiones), y luego chequea que todos los conjuntos cumplan con las reglas que tienen asociadas. En caso que alguno no las cumpla, determina que el juego aún no se ha terminado y se vuelve a realizar una jugada.

### Tablero (GameBoard)
El tablero se define como una matriz de celdas, al cuál se puede acceder a cada una de ellas y modificar su contenido. Éste es controlado por el Game para ingresar los valores en las celdas, y es inicializado por el GameParser (que carga el estado inicial de las mismas). 

### Celdas (Cell)
Las celdas se definen dentro del modelo como la únidad mínima que contiene información del tipo: posición (x, y dentro del tablero) y contenido y representa un nodo de un grafo, que puede estar linkeado a otras celdas. Éstas son utilizadas para definir conjuntos (conjuntos de celdas) y utilizadas para, a partir de su información contenida, determina si dicha celda debe estar linkeada a otra y para ser evaluada por las reglas.

### Reglas (Rules)
La idea de las reglas es simple e intuitiva, pero aún así son una de las entidadades más importantes del sistema. Éstas son cargadas desde un archivo y su función es evaluar si un conjunto de celdas cumple con la regla que se evalúa; para lo cual, como explicaremos más adelante existen distintos tipos de reglas.

### Grafo (Graph)
Ésta entidad representa un conocido Grafo, pero de celdas, en el que se encuentra toda la información de las conexiones entre las misma; de esta manera cualquier tipo de regla que necesite conocer ésta información, sólo debe acceder al Grafo, que dadas sus características es representado por una sola entidad, por lo tanto el patrón de diseño que se utilizó para crearlo fue el de **Singletton**

### Conjunto (Set)
Un Conjunto se define como una entidad que contiene una lista de celdas (a ser evaluadas) y una lista de reglas (que evaluarán la lista de celdas). 
La idea de crear esta entidad fue la de abstraer la idea de que una regla contenga una lista de conjuntos a evaluar y cambiarla por la idea de que una regla en realidad sea una herramienta para saber si un conjunto es válido con respecto a esa regla o no. De esta manera, al chequearse un Conjunto, se chequean todas las reglas que contiene para ciertas Celdas.

### Jugada (Play)
Una jugada se define como una posición x, y en el Tablero y el contenido de la celda en esa posición.

### InputCellData
Input Cell Data llamamos a la entidad que se encarga de leer una jugada realizada por el Usuario y parsearla de tal manera que se pueda procesar luego por el GameLoop y el Game.

### Construccion de Reglas y Celdas: Factories
Para la creación de los tipos de Celdas y de Reglas se estableció que los mismos sean cargados desde dos archivos distintos (uno con reglas y otro con la estructura del tablero (celdas)).
A partir de la información obtenida de los archivos, el juego utiliza el Patrón **Factory Method** para realizar la creación de las entidades mencionadas. De esta manera delegamos la responsabilidad de crear cada tipo de entidad al Factory y nos abstraemos de qué tipo manejamos

### LinkingTable
La estructura de esta tabla es:

(rowOffset, colOffset) | originToken | destinationToken 

Cada entrada de la tabla indica: si al pararse en una determinada posición y moviéndose en el offset indicado por la tabla, si el "token" de la posición inicial y el "token" de la posición a la que se movió coinciden con un registro de la tabla entonces se puede agregar un link del origen al destino.

### LinkingSymbolTable
La estructura de esta tabla es:

símbolo | [lista de Tokens]

Cada entrada indica los "tokens" que contiene un determinado símbolo.

### Linker
El Linker es el encargado de determinar si dos celdas deben ser linkeadas a partir de su data.
Para determinarlo utiliza la LinkingSymbolTable y LinkingTable.






## Diseño de la Vista
[Diagrama de Vista](https://github.com/TP0602-01/grupo-01/wiki/Diagrama-Vista-Final)

El diseño de la vista consistió basicamente en una serie de representaciones de las clases del modelo ( celdas, links y sets de celdas ) los cuales fueron especificados en dos archivos de configuracion en formato json y que, con la ayuda de la libreria grafica swing, se dibujan en la pantalla. La representación de las celdas actua como un contenedor de componentes que especifican y ademas tienen la logica de qué debe ser dibujado (borde, dato o constante).

Por cuestiones de flexibilidad, los archivos con los cuales se genera la vista son independientes de los de configuración del modelo, por lo es muy importante el mantener la coherencia entre ellos.

## Test
Dentro de los objetivos del trabajo práctico, uno de los que más priorizamos fueron los Test. Consideramos que tener todo el sistema suficientemente testeado, además de indicar un parámetro de calidad sobre el sistema, es de gran ayuda cuando se necesitan realizar cambios, ya que, al tener un ambiente testeado y realizar cambios, correr los test y verificar que sigan siendo válidos es un excelente parámetro para determinar si el cambio fue válido o no.
Por lo tanto, para realzar test, no solo utilizamos test unitarios sobre todas las clases, sino que además se realizaron test de integración sobre cada uno de los juegos que se decidió implementar. De esta manera se logró obtener un **90% de code coverage** , lo cuál es un buen parámetro para estimar que el sistema funciona correctamente.
Además, una de las funcionalidades que vale la pena destacar es que cuando un usuario realiza una jugada, el Controlador guarda la misma en un archivo con el estado de la ejecución de la misma y un número indicando su jugada. Esto resultó de mucha utilidad ya que, al tener como resultado de la ejecución de jugadas un archivo con las mismas, la tarea de testear el resultado fue más sencilla.

## Conclusiones
Las conclusiones que podemos sacar luego de haber realizado el sistema detallado en sus tres etapas son las siguientes:

Si bien las ideas para resolver los problemas en cada iteración fueron muchas y muy variadas, luego de haberlas pensado y repensado elegimos soluciones que se adelantaban a los objetivos que se nos plateaban. Por ejemplo: en la primera iteración decidimos incorporar la idea de Walks en lugar de utilizar la idea de Conjuntos de celdas definidos. Esta idea apresurada que se tomó en un principio nos trajo muchos problemas, ya que si bien la pensado a futuro además de que debiera cumplir con los objetivos, al ir agregando nuevos Juegos al Sistema nos dimos cuenta que la idea de Walk y el modelo en base a la misma no era extensible, y por lo tanto tuvimos que modificar el diseño nuevamente. 

Esto consideramos que ocurrió por haber tomado una decisión apresurada que superaba los objetivos del momento y por lo tanto aprendimos que si bien está bueno siempre pensar en el futuro para realizar un diseño, no está bueno basar todo el modelo presente en cambios y metas que ni siquiera se saben si van a ocurrir o no; por lo tanto es mejor no extenderse demasiado de la solución que se pide.

Para la segunda entrega, si bien aprendimos de la primera, se volvió a caer en una trampa del mismo estilo que en la primera. Al concentrarnos en los nuevos Juegos y pensar a futuro, si bien el modelo resultó más genérico al utilizar el concepto de Linker y Grafos de Celdas y abstraernos de la idea de tener sólo conjuntos de celdas fijos, cometimos el error de irnos para el otro lado, y tratamos de representar a todos los conjuntos como grafos, cuando en realidad no eran más que un conjunto de celdas.

De esta iteración aprendimos que nunca es conveniente forzar un modelo a una una idea que no está acoplada a la misma simplemente por reutilizar código o ideas, sino que es mejor abstraerse y utilizar y crear las clases que se deban para dejar un modelo estable, ya que, es muy probable que si en el futuro el sistema sigue creciendo, deban modificarse estas cosas, por no haberlas planteado de manera abstracta en un principio.

Por lo que acabamos de explicar, en la iteración 3, teniendo en cuenta todos los problemas que tuvimos en las otras iteraciones que nos hicieron perder tiempo borrando y escribiendo código nuevamente, pero dándonos la oportunidad de aprender mucho, encaramos el modelo de una manera más genérica y abstracta, identificando a cada entidad y concepto por separado, desacoplando clases, ideas y llevando el modelo hacia un punto en el cual extender el modelo no sea complicado y no dependa de cambiar código, sino de sólo cambiar archivos de configuraciones.

De esta manera, al haberlo planteado así y tener que agregar nuevos juegos, la tarea resultó sumamente sencilla y al no demorar mucho tiempo agregar estos juegos nos hizo darnos cuenta que el modelo planteado por fin funciona y tomándonos el trabajo para pensar en agregar más juegos pudimos ver muchos de los juegos de Nikoli ya son posibles implementarlos simplemente cambiando los archivos de configuración para los mismos o como mucho agregando una nueva Regla, pero no más que eso para agregar un nuevo juego.

Por lo tanto concluimos que si bien diseñar y desarrollar el sistema llevó mucho tiempo, se aprendió mucho de qué decisiones se deben tomar en diferentes situaciones y se pudo lograr el objetivo que era el de crear un Motor de Generación de Juegos en el cuál agregar nuevos juegos sea sencillo y no se deba modificar ćodigo.
