# Grafo estático
## Creación del grafo
El grafo será una lista de listas conteniendo puntos la cual se predefinirá al iniciar la aplicación y se ejecutarán el resto de funciones sobre dicha lista, para su creación se asigno una variable tipo lista
## Conexiones entre puntos
Las conexiones entre los puntos del grafo se verá inalteradas una vez se definan, esto con el fin de posteriormente calcular las distancias por medio del peso entre nodos. Cabe aclarar la posibilidad de conexiones tanto unilaterales como bilaterales.Dichas conexiones se definirán por medio de sublistas, simulando las estructura de un árbol y sus nodos
## Calculo de distancias(ESTEBAN)

# Grafo dinámico
## Creación del grafo
El grafo será una variable mutable de tipo lista, esto con el fin de que el usuario la pueda alterar y añadir nodos en tiempo real. Inicialmente dichos nodos serán puntos en el espacio o mapa sin ningún tipo de conexión entre sí.
La creación del grafo se realizará por medio de la función "crear-Grafo" la cual toma como argumento un nodo, el cual puede ser un int o string que se inferirá posteriormente, después de recibir el argumento la función aplicará la primitiva "set" a la variable mutable que contiene el grafo, esto activará dos casos: En caso de que el grafo este vacío creará una lista con el argumento dado como primer elemento, de otra forma añadirá el nodo a los elementos ya existentes
## Conexiones entre puntos
Las conexiones entre puntos se realizarán por medio de la función "conexiones", dicha función toma como argumentos dos puntos, N1 y N2, el peso entre ellos y un booleano que determina si la conexión será en una o dos direcciones.
Esta función maneja dos casos y accederá a uno u otro dependiendo del valor de verdad que se le otorgue al booleano "bidireccional"
Al igual que en las demás funciones, conexiones altera la variable que contiene al grafo e inserta los puntos asociados en una lista de listas, esto con la finalidad de representar sus conexiones a modo de árbol
## Calculo de distancias(ESTEBAN)

***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1565472855/CE3104/Captura_de_pantalla_de_2019-08-10_15-28-06_emgk4c.png" height = 100/>