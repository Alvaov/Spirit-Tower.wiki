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



# Servidor

