## Algoritmos usados en el desarrollo del proyecto
Para el proyecto se desarrollaron varios algoritmos los cuales tuvieron como finalidad la funcionalidad del proyecto como un todo, la mayoría de ellos fueron algoritmos de lógica, tanto para la creación como para el manejo del grafo.
Los algoritmos usados fueron los siguientes:

### 1. Algoritmo usado para la creación del grafo dinámico
Este algoritmo es una simple adición que muta la variable global o dinámica cada vez que el usuario desee añadir o eliminar un elemento nodo o destino

### 2. Algoritmo DFS o búsqueda a profundidad
Se decidió hacer uso de este algoritmo debido a que los grafos se pueden modelar como arboles.
El principio funcional de DFS, es realizar una búsqueda ordenada sobre todos los nodos, sin embargo dicha búsqueda no es uniforme, esto se debe a que en este algoritmo se plantea la búsqueda desde la raíz del árbol y va pasando por los hijos de cada uno de sus hijos hasta llegar al final(esto quiere decir realiza búsquedas de manera vertical y en caso de no encontrar nada sube y sigue así hasta terminar todo el árbol)

### 3. Algoritmo BFS o búsqueda por anchura
Este algoritmo al igual que el DFS se usa para recorrer estructuras modeladas como árboles
El principio funcional de la búsqueda por anchura sería la contra-parte del algoritmo visto previamente, en este caso se modela la búsqueda nodo a nodo, pero de manera horizontal, es decir, toma la búsqueda por capas desde el nodo más a la izquierda o derecha y en caso de no encontrar nada baja al siguiente nivel