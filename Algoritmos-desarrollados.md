# CreateMap

Se implementó un mapa que trabaja con un tamaño de 120x120 celdas que funcionan como representación en el servidor del mapa mostrado como escenario del lado del cliente. Este mapa contiene nodos con la información de si son obstáculos, si están visitados, su posición, lista de vecinos y un padre, así como la distancia a la meta que se quiere alcanzar. De esta manera se consigue obtener una representación exacta del mapa para el cálculo del pathfinding según se necesite. Las diferentes celdas del mapa se acomodan en un array unidimensional, donde la forma de acceder a una posición (x,y) se obtiene mediante la fórmula:

`(y * nMapWidth + x)`

El cliente posee un grid encargado de dividir el mapa en celdas de un tamaño predefinido y convertir las coordenadas del mundo tridimensional a una posición 2D (x,y) y enviar estas coordenadas junto con la información de si es o no un obstáculo al servidor. Con esta información el server se encarga de crear un nuevo mapa e inicializar todos son nodos con valores negativos o nulos salvo la posición y el estado de obstáculo que recibe del cliente. Una vez creados e inicializados todos los nodos necesarios para el mapa (que corresponden a un total 14400 nodos) se procede a realizar sus interconexiones, en esta implementación se trabaja con la posibilidad de movimiento tanto diagonal como horizontal y vertical, por lo tanto cada nodo contará con ocho miembros en su lista de vecinos, la lista utilizada es de diseño propio. Se menciona además que previo al proceso de inserción de nuevos nodos en la lista de vecinos se valida primeramente en caso de que el nodo evaluado se encuentre en algún extremo del mapa por lo tanto la cantidad de vecinos sea menor a ocho.

Para la conversión de posición bidimensional a unidimensional se utiliza la misma fórmula indicada anteriormente en este mismo apartado. Se inicializa además los nodos inicial y final pertenecientes al mapa para evitar que estos sean `nullptr`

# Pathfinding A*




# Algoritmos genéticos

# Bresenham

# Backtracking

# Cliente

# Servidor

