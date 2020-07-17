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

# Backtracking

# Cliente

# Servidor

