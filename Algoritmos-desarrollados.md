# CreateMap

Se implementó un mapa que trabaja con un tamaño de 120x120 celdas que funcionan como representación en el servidor del mapa mostrado como escenario del lado del cliente. Este mapa contiene nodos con la información de si son obstáculos, si están visitados, su posición, lista de vecinos y un padre, así como la distancia a la meta que se quiere alcanzar. De esta manera se consigue obtener una representación exacta del mapa para el cálculo del pathfinding según se necesite. Las diferentes celdas del mapa se acomodan en un array unidimensional, donde la forma de acceder a una posición (x,y) se obtiene mediante la fórmula:

`(y * nMapWidth + x)`

El cliente posee un grid encargado de dividir el mapa en celdas de un tamaño predefinido y convertir las coordenadas del mundo tridimensional a una posición 2D (x,y) y enviar estas coordenadas junto con la información de si es o no un obstáculo al servidor. Con esta información el server se encarga de crear un nuevo mapa e inicializar todos son nodos con valores negativos o nulos salvo la posición y el estado de obstáculo que recibe del cliente. Una vez creados e inicializados todos los nodos necesarios para el mapa (que corresponden a un total 14400 nodos) se procede a realizar sus interconexiones, en esta implementación se trabaja con la posibilidad de movimiento tanto diagonal como horizontal y vertical, por lo tanto cada nodo contará con ocho miembros en su lista de vecinos, la lista utilizada es de diseño propio. Se menciona además que previo al proceso de inserción de nuevos nodos en la lista de vecinos se valida primeramente en caso de que el nodo evaluado se encuentre en algún extremo del mapa por lo tanto la cantidad de vecinos sea menor a ocho.

Para la conversión de posición bidimensional a unidimensional se utiliza la misma fórmula indicada anteriormente en este mismo apartado. Se inicializa además los nodos inicial y final pertenecientes al mapa para evitar que estos sean `nullptr`

# Pathfinding A*

El pathfinding A*¨implementado recibe la posición inicial y el destino que debe alcanzar, inicia por limpiar todos los nodos del mapa hasta devolverlos a su estado base y así poder realizar el cálculo de la ruta solicitada sin errores producidos por información residual de cálculos anteriores. Una vez reiniciada la información del mapa se comienzan a calcular los heurísticos para cada cada nodo, se utiliza el método Euclidiano de manera

`sqrtf((a->x - b->x) * (a->x - b->x) + (a->y - b->y) * (a->y - b->y));`

Posteriormente al cálculo del heurístico se configuran las condiciones necesarias para el inicio, tales como el F local, el valor G (denominado fLocalGoa en el código implementado) y el nodo inicial. Se agrega el nodo que inicia la ruta solicitada al openList y posterior a esto se inicia un proceso iterativo que permite evaluar la el algoritmo hasta que no se encuentre ningún elemento en la lista abierta, es decir, hasta que se encuentre la ruta más corta hasta el objetivo solicitado. Se realiza un ordenamiento a la openList de manera tal que el primer elemento de dicha lista sea el de menor costo y así se que se evalúe siempre el nodo que proporcione una mejor solución.

Se implementa una validación al openList que permite verificar si existe algún nodo visitado en el openList para eliminarlo de ahí y que perjudique el proceso de obtención de la ruta. Se obtiene el nodo actual tomando el primer elemento del openList ordenado, se configura como visitado y se comienza a realizar su evaluación.

Dicha evaluación ocurre con la revisión de los vecinos del nodo actual, donde, si el nodo no es un obstáculo y no está visitado y no está en el openList se agrega para ser evaluado posteriormente. Se calcula el F del nodo actual tomando el heurístico y el valor G, se evalúa si este F es menor que el correspondiente al vecino evaluado, de esta forma para cada uno de los nodos vecinos siendo que cuando se encuentre el vecino con mejor resultado, se agrega a la ruta, se cuenta como nodo actual y el nodo actual anterior pasaría a ser el padre de este. Así, al terminar todas las iteraciones se obtiene la ruta deseada.

# Algoritmos genéticos

Para este algoritmo se decidió representar en el cromosoma, cuatro atributos de los espectros: vida, velocidad, rango de visión y la velocidad de persecución. El cromosoma tiene un espacio total en memoria de 4 bytes, es decir 1 byte para cada uno de los atributos del enemigo. Como 1 byte equivale a 8 bits, se calcula (2^8) y de esta manera, la representación significa que el atributo de cada individuo puede tener un valor de 0 a 256.

Dicho cromosoma se representó como `uint8_t bitArray[4]` en la cual se guardan todos los siguientes atributos:
 `int health`
 `int speed`
 `int vision_range`
 `int follow_speed`

Para construir la función de fitness se obtiene el valor asignado al atributo en el cromosoma, se calcula un valor normalizado (es decir con base 100) que se obtiene de `health/ max_value * 100` y eso para cada valor de atributo. Además se le asigna el peso porcentual que significa qué tan importante es ese atributo para el individuo, en este caso se tomó la decisión de que todos tendrían un 25%. 
Luego el valor del fitness será 

`fitness = health_normalized * health_weight + speed_normalized * speed_weight + vision_range_normalized * vision_range_weight + follow_speed_normalized * follow_speed_weight;`

En la construcción de esta función se utilizó la herramienta excel para establecer los cálculos y verlo de una manera más organizada en un tabla, si un individuo tiene los valores máximos la función de fitness se vería de la siguiente manera:

![](https://cdn.discordapp.com/attachments/722222282138714126/733907462595412049/fitness.PNG)

El algoritmo, tiene un método que selecciona a los individuos cuyo fitness sea mayor a 70. 

Para el método de mutación se obtiene un bit random de la cadena y en dicho bit se realiza la operación, de manera similar se crea el método de inversión, el cual difiere en que se obtiene una cadena de bits desde un bit random inicial hasta uno final que sea menor que el último bit de la cadena, y se aplica la operación.

Se crea un método que realiza todos los procesos de reproducción, incluyendo cruce, mutación e inversión. Esta función recibe un individuo, crea un nuevo individuo _child_ y cuando es aplicado al individuo que se desea, combina los cromosomas de dicho individuo y el individuo recibido como parámetro por medio del operador _&&_, el valor heredado se asigna a _child_.


# Bresenham

Este algoritmo es el utilizado por los chuchus del juego con el propósito de encontrar un camino en línea recta hacia el jugador, tomando en cuenta que no deben atravesar paredes y nuevamente realiza los ajustes necesarios específicados arriba para convertir las posiciones del array de dos dimensiones al de una única dimensión, dicho algoritmo recibe los puntos para las coordenadas de inicio y de final, con las cuales calcula una diferencia en X y una en Y con una inclinación apropiada para el caso. Se asigna un valor temporal de coordenadas `X Y` con valor donde `X` va a ser el inicio en `x` y `Y` va a ser el inicio en `y`. Se utilizan tres variables de la siguiente forma:

`int avR = (2 * dY);`

`int av = (avR - dX);`

`int avI = (av - dX);`

Respectivamente avR consiste en el avance en línea recta, av el avance de esa posición que debe efectuarse y avI es el avance inclinado, seguidamente se crea una variable que será la encargada de almacenar la ruta final que se solicitó. Una vez se les asigna el valor a estas variables se inicia un ciclo que se ejecuta mientras la posición X actual sea diferente al objetivo en X y la posición Y actual sea diferente al objetivo en Y. Dentro de este ciclo primeramente ocurre una validación donde si la posición que se está evalúa es un obstáculo retorna el mensaje que tenga hasta el momento. En caso de que esto no se cumpla se agrega la posición actual de forma`"X,Y;"` al resultado e inmediatamente se evalúa si `av`  es mayor o igual a cero, de cumplirse esta condición se incrementa la posición actual en `X` y `Y` y en la variable `av` con el valor de inclinación respectivo de esta manera

`X = (X + IncXi);`

`Y = (Y + IncYi);`

`av = (av + avI);`

Caso contrario se aumentan estos valores pero con su inclinación respectiva en línea recta de manera

`X = (X + IncXr);`

`Y = (Y + IncYr);`

`av = (av + avR);`

Al concluir este ciclo se agrega la posición final en sus dos coordenadas al mensaje resultante y se retorna dicho valor.


# Backtracking

El backtracking es el algoritmo implementado por los espectros para regresar a sus rutas de patrullaje una vez que el jugador haya ingresado a la zona segura. La lógica del backtracking implementada consiste en la creación de una instancia en el stack que se crea con un mapa sin obstáculos de tamaño 120x120 con el propósito de reducir la cantidad de iteraciones que deba realizar y así evitar un desborde del stack que termine por causar un error en el juego o en el servidor. El servidor envía un `send_route()`, que es el encargado de construir el mensaje que debe enviar el server y llama a una función llamada `backtrack()` que se encarga de reinicar el mapa utilizado en el backtracking para así evitar usar información residual de cálculos anteriores de backtracking, una vez limpio el mapa llama a una función llamada `find_shortest_path()` que opera de manera recursiva, donde su condición de parada es si la posición inicial es igual a la posición final, seguidamente ordena los nodos por medio del algoritmo quick sort que ordena los nodos de menor a mayor distancia, luego comienza a revisar con los nodos vecinos al actual y si es válido y es seguro lo asigna como padre y la función se llama a sí misma en un condicional que en caso de cumplirse retorna true. Esta función es de tipo booleana por lo tanto al cumplir su misión retorna true o false y con esto es que se logra saber si es un camino adecuado o no, en caso de no serlo se devuelve en el sentido recursivo de la palabra y si lo es continúa en en ese mismo camino hasta que encuentre un true y pueda así terminar la lista de llamadas resursivas y de esta manera sea capaz de devolver la ruta obtenida.

# Cliente

El cliente es construido en C# y forma parte directa del proyecto de Unity donde se desarrolla el aparto el jugador, la interfaz gráfica. El cliente se implementó con el protocolo denominado TCP, se eligió el IP local así como un puerto de `54100` para establecer la conexión con el servidor. Al iniciar se crea a sí mismo y se almacena en una instancia estática que permite llamar al cliente desde cualquier parte del código lo que facilita su manejo. A su vez debido a los requerimientos del proyecto cuenta con referencias al jugador y a los distintos enemigos que aparecen en los diferentes niveles con el fin de procurar una correcta administración de los mensajes recibidos por parte del servidor debido a que los enemigos cuentan con un ID único en su tipo que se utiliza para un control más preciso de qué acción debe realizar cada enemigo. De igual forma el cliente cuenta con una instancia única del socket TCP que será el encargado de enviar y recibir mensajes. 

Una vez establecida la conexión con el servidor el cliente está preparado para enviar mensajes al servidor, dicha función recibe una cadena de caracteres que una vez entra en dicha función se codifica como una serie de bytes almacenado en un buffer de tipo `byte[]` y es este array el que es enviado al servidor. Posee una función cuya tarea es la de recibir mensajes de manera asincrónica donde de igual manera recibe un `byte[]` y lo codifica utilizando `UTF8` lo que resulta en un cadena de caracteres que se envía a una función encargada de interpretar cada mensaje y ejecutar su acción respectiva, todo esto dentro de un bloque

`try{

     //Codificación del mensaje

     //Interpretación y ejecución del mensaje

}

catch{

     //Error en el mensaje

}`


Para así conservar la integridad y correcto funcionamiento del cliente en caso de recibir un mensaje corrupto por parte del servidor. El mensaje recibido por el servidor utiliza la siguiente sintaxis

`id:Sujeto:Acción:ParámetrosNecesarios`

Done el id permite conocer a cuál objeto del tipo indicado en el sujeto se le debe realizar la acción indicada en el tercer apartado del mensaje, y como cuarto elemento se reciben los parámetros necesarios, ejemplo de esto sería si se tiene `0:Spectrum:Pathfinding:ruta` donde dicho mensaje se interpreta por el cliente como: Modifique la ruta del pathfinding al espectro que tenga un id igual a cero. De esta manera se llevan a cabo todas las funcionales asignadas al cliente.


# Servidor

Se compone de dos partes principales, Tcplistener y Server Unity en la implementación, dichos elementos poseen una relación de asociación donde la primera corresponde a la creación de un socket servidor del protocolo TCP donde se eligió el IP local así como un puerto de `54100` para realizar la conexión con el cliente, se asigna por lo tanto dichos parámetros así como una función encargada de interpretar los mensajes recibidos, esta función recibe el socket que deberá utilizar para enviar un mensaje de respuesta al cliente en caso de ser requerido, el puerto del cliente al cual deberá enviar el mensaje y el mensaje recibido por parte del socket servidor, una vez iniciada esta función se realiza un parsing del mensaje que permite obtener un `string[]` a partir del string recibido con la misma sintaxis utilizada en el cliente de 

`id:Sujeto:Acción:ParámetrosNecesarios`

En caso de recibir un mensaje con sintaxis incorrecta se finaliza la función lo que descarta el mensaje para así evitar una caída del servidor por causa de un mensaje corrupto. El servidor a su vez cuenta con funciones que permite parsear los parámetros recibidos a partir de separadores escogidos por los desarrolladores del código así como las respectivas conversiones de tipo que se necesiten para obtener el resultado deseado.




