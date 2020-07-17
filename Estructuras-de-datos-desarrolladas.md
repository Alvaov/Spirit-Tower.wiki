# Lista doblemente enlazada

### C++

Consiste en una lista doblemente enlazada de tipo T genérica. Compuesta por nodos de mismo tipo T genérico. Consiste en una estructura capaz de almacenar nodos y sus referencias al nodo siguiente y al nodo anterior, posee además una referencia a su nodo inical y final. Su implementación consiste en una lista de punteros concretamente, sea el tipo que sea gracias a la implementación genérica que se programó. Gracias a sus referencias permite recorrer la lista ya sea del inicio al final o viceversa, dispone de un contador de nodos que cumple su función como indicador del tamaño de cada lista que permite recorrerla de inicio a fin según se necesite y evitando que se sobrepase su tamaño. 

Permite la eliminación de un nodo al recibir su referencia (puntero) y realiza las validaciones en caso de que el nodo esté al final, al principio o en medio con el propósito de mantener la integridad de la lista enlazada. Además de disminuir la cantidad de nodos lo que permite  conservar un tamaño actualizado. 

Brinda dos métodos de inserción, uno que permite elegir en qué posición se desea agregar y el otro que simplemente agrega al final. Su método de eliminar consiste en recibir la posición que se desea eliminar y crear un nodo temporal con la posición recibida para posteriormente enviar ese nodo a la función interna de esta estructura encargada de eleminar elementos.

El método que permite obtener los datos recibe la posición y valida que sea una posición válida, caso contrario retorna nullptr, si es válido crea un nodo temporal donde revisa la lista hasta encontrar dicha posición y retorna los datos de ese nodo. Dicha estructura permite también funciones como swap, reescribir valores, imprimir los valores que contiene, verificar si una posición es el final de la lista y eliminarla por completo, método que realiza eliminando el nodo y la información uno a uno para evitar que ocurran errores de memory leaks.

### C#



# node

Estructura de datos perteneciente a la lista enlazada, sobre el cual está construida. Contiene toda la información necesaria para un correcto funcionamiento de la lista. Concretamente posee una referencia a un nodo siguiente y un nodo anterior dando así la cualidad de doblemente enlazada. Como principal elemento posee un atributo denomidado data de tipo genérico T en C++ y tipo Object en C# que permite la instanciación de listas que contengan cualquier tipo u objeto válido para sus respectivos lenguajes, de esta forma se alcanza la implementación de una lista versátil capaz de solventar cualquier problema que requiera de esta estructura de datos.

Esta estructura se encuentra presente tanto en C# como en C++ donde cumplen su misma función, con la diferencia que la lista de C++ utiliza punteros para todos su atributos y por razones de diseño del lenguaje la de C# utiliza objetos directamente, además que en C# los nodos poseen métodos que operan como una interface donde se permite una comunicación directa con estos mientras que en C++ carecen de métodos y solo pueden ser accesados únicamente por la lista ya que todos los métodos que los involucran son de encapsulamiento privado.

# Node

Estructura de datos creada en C# para ser utilizada de lado del cliente con la cual se logra dividir el mapa que ve el jugador en un grid de dos dimensiones que posteriormente se envía al servidor para que este contenga un espejo del mapa del jugador. Esta estructura de datos es utilizada por el script del grid. Contiene los atributos con la información que se requiere del lado del cliente, concretamente estos son un booleado de si es un obstáculo o no, su posición en el mundo tridimensional y su posición X y Y en un grid bidimensional. Posee un constructor que le permite asignar todos estos atributos apenas se cree el objeto y así poder cumplir correctamente con su función y permite así obtenerla información necesaria referente al grid en el cliente.

# node_map

Estructura de datos creada con el propósito de ser el elemento base para la representación del mapa por parte del servidor. Contiene atributos que permiten conocer la información necesaria para correcta operancia del servidor de cada nodo. Dicha información corresponde a conocer si es un obstáculo, si ya fue visitado, un costo local y un costo global (atributos utilizados en el cálculo de rutas), su posición en el mapa con las coordenadas de los ejes X y Y únicamente, siendo Y en 2D el reflejo del eje Z en el mundo 3D del cliente, posee una lista implementada por nosotros de vecinos. Posee un puntero del mismo tipo denominado parent que permite guardar el nodo desde el cual debe venir y que se utiliza para así poder guardar la ruta final al conseguir todos los parent del nodo requerido de forma iterativa.