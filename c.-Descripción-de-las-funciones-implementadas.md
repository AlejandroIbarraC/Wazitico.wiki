# Funciones Implementadas
***
### a. Grafo estático
<ul>
<li><b>Creación del grafo</b>
<p align="justify">El grafo se implemento una <i>lista de listas</i> conteniendo puntos la cual se predefinirá al iniciar la aplicación y se ejecutarán el resto de funciones sobre dicha lista, para su creación se asigno una variable tipo lista.</p></li>

> El grafo se encuentra en el archivo <code>arcadiaBay-graph.rkt</code> y está definido como una variable a la que se puede acceder desde otros módulos.

<li><b>Conexiones entre puntos</b>
<p align="justify"> Las conexiones entre los puntos del grafo se verá inalteradas una vez se definan, esto con el fin de posteriormente calcular las distancias por medio del peso entre nodos. Cabe aclarar la posibilidad de conexiones tanto unilaterales como bilaterales.Dichas conexiones se definirán por medio de sublistas, simulando las estructura de un árbol y sus nodos. </p></li></ul>

***
### b. Grafo dinámico
<p align="justify">Las funciones desarrolladas para el grafo dinámico son: </p>

<ul>
<li> <b>Graph Maker </b><code>(graph-maker node)</code>  <p align="justify">Esta función se encarga de agregar nuevos nodos al grafo. Inicialmente dichos nodos serán puntos en el espacio o mapa sin ningún tipo de conexión entre sí, representados como <code>( nodo ())</code>. Después de recibir el argumento la función aplicará la primitiva "set" a la variable mutable que contiene el grafo, esto activará dos casos: En caso de que el grafo este vacío creará una lista con el argumento dado como primer elemento, de otra forma añadirá el nodo a los elementos ya existentes. </p></li></ul>

``` Racket
> (define(graph-maker node)
     (cond ((null? custom-graph)
              (set! custom-graph (list (list node '()))))
           (else
             (set! custom-graph (list* (list node '()) custom-graph)))))

```
<ul>
<li> <b>Connect</b> <code>( connect node1 node2 weight bidirectional)</code>  <p align="justify"> Esta función realiza las conexiones entre puntos, esta toma como argumentos dos nodos, Nodo 1 y Nodo 2, el peso entre ellos y un booleano que determina si la conexión será en una o dos direcciones.
Esta función maneja dos casos y accederá a uno u otro dependiendo del valor de verdad que se le otorgue al booleano "bidireccional".<br> 
Al igual que en las demás funciones, conexiones altera la variable que contiene al grafo e inserta los puntos asociados en una lista de listas, esto con la finalidad de representar sus conexiones a modo de árbol.</p></li>

<li> <b>Add neighbor</b> <code>( add-neighbor node1 node2 weight graph)</code>  <p align="justify"> Esta función se encarga de agregar el nuevo nodo a los vecinos de un nodo dado. Lo hace llamando la actual lista de vecinos de ese nodo y aplicando un <code>cons</code> del nuevo nodo con la lista antigua, retornando la lista actualizada.</p></li></ul>

``` Racket
> (define (add-neighbor node1 node2 weight graph)
        (cons (list node2 weight) (node? node1 graph)))
```
<ul>
<li> <b>Remove node</b> <code>( remove-node node graph)</code>  <p align="justify"> Esta función se encarga de eliminar un nodo de un grafo dado, buscando en la cabeza de la lista una coincidencia con el nodo a borrar, si no lo hace llama recursivamente a la función pasando el resto de la lista, así hasta que haya una coincidencia y retorne el grafo sin dicho nodo. Esta función es necesaria cada vez que se agregan conexiones.</p></li></ul>

``` Racket
> (define (remove-node node graph)
      (cond ((null? graph)
              '())
            ((equal? node (caar graph))
              (cdr graph))
            (else (cons (car graph)
                  (remove-node node (cdr graph))))))
```
***
### c. Rutas




***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1566335637/CE3104/Captura_de_pantalla_de_2019-08-20_15-12-11_ktj3kj.png" height = 100/>