##  Estructuración de los datos usados en el problema
Para el planteamiento del problema se consideró útil modelar los datos y estructurarlos de forma que pudieran ser manejables tanto de forma lógica como de forma práctica por el usuario, debido a esto se decidió expresar los grafos por medio de listas, que a su vez contenía otras sub-listas y puntos almacenados, los cuales representaban los lugares y sus conexiones en el mapa.

Esta estructura de datos se supuso como la más optima debido al paradigma en el cual se desarrollo la susodicha aplicación, ya que en el lenguaje funcional se trata de modelar y estructuras cúmulos de datos complejos únicamente por medio de listas, esto con el fin de facilitar su manejo lógico

Dicha estructura se puede visualizar de la siguiente manera
### Destinos
Se manejan como los nodos asociados a sus respectivas listas, pueden ser añadidos o eliminados tanto en el grafo estático como en el dinámico
### Conexiones
Las conexiones se visualizan de forma estructurada como una sub-lista la cual contiene un punto y otra lista con los puntos conectados a este primer punto
### Grafo o mapa
La lista principal que contiene todas las otras sub-listas con sus respectivos nodos, se modela en la interfaz por medio de un mapa