# Lista doblemente enlazada

### C++

Consiste en una lista doblemente enlazada de tipo T genérica. Compuesta por nodos de mismo tipo T genérico. Consiste en una estructura capaz de almacenar nodos y sus referencias al nodo siguiente y al nodo anterior, posee además una referencia a su nodo inical y final. Su implementación consiste en una lista de punteros concretamente, sea el tipo que sea gracias a la implementación genérica que se programó. Gracias a sus referencias permite recorrer la lista ya sea del inicio al final o viceversa, dispone de un contador de nodos que cumple su función como indicador del tamaño de cada lista que permite recorrerla de inicio a fin según se necesite y evitando que se sobrepase su tamaño. 

Permite la eliminación de un nodo al recibir su referencia (puntero) y realiza las validaciones en caso de que el nodo esté al final, al principio o en medio con el propósito de mantener la integridad de la lista enlazada. Además de disminuir la cantidad de nodos lo que permite  conservar un tamaño actualizado. 

Brinda dos métodos de inserción, uno que permite elegir en qué posición se desea agregar y el otro que simplemente agrega al final. Su método de eliminar consiste en recibir la posición que se desea eliminar y crear un nodo temporal con la posición recibida para posteriormente enviar ese nodo a la función interna de esta estructura encargada de eleminar elementos.

El método que permite obtener los datos recibe la posición y valida que sea una posición válida, caso contrario retorna nullptr, si es válido crea un nodo temporal donde revisa la lista hasta encontrar dicha posición y retorna los datos de ese nodo. Dicha estructura permite también funciones como swap, reescribir valores, imprimir los valores que contiene, verificar si una posición es el final de la lista y eliminarla por completo, método que realiza eliminando el nodo y la información uno a uno para evitar que ocurran errores de memory leaks
### C#

# node

Estructura de datos perteneciente a la lista enlazada

### C++

### C#

# node_map