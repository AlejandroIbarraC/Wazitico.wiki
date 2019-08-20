# Problemas Encontrados
***
### a. Problemas a la hora de modificar la variable dinámica
<p align="justify">Durante el desarrollo de la parte dinámica del mapa se encontró un inconveniente a la hora de manejar la variable que contendría al grafo, esto sucedió debido a que a la hora de llamarla en cualquiera de las funciones implementadas la variable no presentaba cambios posteriores.</p>
<ul>
<li> <b>Motivos</b>
<p align="justify">Posteriormente se descubrió que la razón por lo que sucedía esto era debido a que la función ya recibía un argumento, el cual se creía que era la lista que se estaba usando, pero esto era solo un argumento que se modificaba de manera local.</p></li>

<li> <b>Solución</b>
<p align="justify">Como se mencionó anteriormente el problema era causado debido a darle un argumento a la función que se suponía debía modificar la variable dinámica, así que la manera de solucionarlo fue eliminar dicho argumento e interactuar de manera directa con el cuerpo de la función.</p></li>
</ul>

> ### Referencia
> racket, D. (2019). Defining a global variable inside a function in racket. [online] Stack Overflow. Available at: https://stackoverflow.com/questions/33132824/defining-a-global-variable-inside-a-function-in-racket [Accessed 20 Aug. 2019].
***

### b. Problemas con interfaz gráfica
<p align="justify">Durante el desarrollo de la interfaz de interacción con el usuario de encontraron diversos problemas los cuales será generalizados en este apartado por motivos de agilizar su lectura y comprensión.
La gran mayoría fueron problemas con tamaños de ventanas, botones y demás, entre otros inconvenientes menores.</p>

<ul>
<li> <b>Motivos</b>
<p align="justify">La mayoría de los incordios se suscitaban debido a la poca familiaridad por parte del equipo de trabajo con el lenguaje "Racket", así como sus herramientas para desarrollo de interfaces gráficas.</p></li>

<li> <b>Solución</b>
<p align="justify">El método que se usó para solucionar todos los problemas encontrados con la GUI fue el de investigar e implementar con prueba y error lo aprendido paso a paso hasta finalmente obtener mayor dominio del lenguaje.</p> </li>
</ul>

> ### Referencias
> * Docs.racket-lang.org. (2019). The Racket Graphical Interface Toolkit. [online] Available at: https://docs.racket-lang.org/gui/ [Accessed 20 Aug. 2019].
> * Groups.google.com. (2019). Google Groups. [online] Available at: https://groups.google.com/forum/#!topic/racket-users/pJzgbKRBN8U [Accessed 20 Aug. 2019].
***

### c. Problemas con desarrollo de algoritmos lógicos
<p align="justify">El mayor problema de este apartado fue el intento de implementar el algoritmo de "Dijkstra" como el principal método para el calculo de rutas por medio del peso entre sus nodos; sin embargo se decidió tomó la decisión por parte de todo el grupo desistir de esta idea y darle otro enfoque.</p>

<ul>
<li> <b>Motivos</b>
<p align="justify">Después de mucho análisis se llegó a la conclusión de que el algoritmo de "Dijkstra" tiene un fuerte enfoque a lenguajes orientados a objetos, esto debido que se basa principalmente en el manejo de variables y una abstracción con el fin de modelarlo en un lenguaje con paradigma funcional como "Racket" se consideró poco eficiente.</p>


<li> <b>Solución</b>
<p align="justify">Como principal solución a dicho problema se decidió cambiar el algoritmo principal e implementar DFS y BFS, esto debido a que se consideró optimo y ,a su vez, la diferencia de eficiencia a la hora de modelarlo en el proyecto era prácticamente nula.</p></li>
</ul>

> ### Referencias
> * CodinGame. (2019). Coding Games and Programming Challenges to Code Better. [online] Available at: https://www.codingame.com/playgrounds/7656/los-caminos-mas-cortos-con-el-algoritmo-de-dijkstra/el-algoritmo-de-dijkstra [Accessed 20 Aug. 2019].
> * GeeksforGeeks. (2019). BFS vs DFS for Binary Tree - GeeksforGeeks. [online] Available at: https://www.geeksforgeeks.org/bfs-vs-dfs-binary-tree/ [Accessed 20 Aug. 2019].

***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1566335637/CE3104/Captura_de_pantalla_de_2019-08-20_15-12-11_ktj3kj.png" height = 100/>