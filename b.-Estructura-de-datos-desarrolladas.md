##  Estructuración de los datos usados en el problema
***

<p align="justify">Para el planteamiento del problema se consideró útil modelar los datos y estructurarlos de forma que pudieran ser manejables de forma lógica, debido a esto se decidió expresar los grafos por medio de <b>listas</b>, que a su vez contenía otras sub-listas y puntos almacenados, los cuales representaban los lugares y sus conexiones en el mapa.</p>

<p align="justify">Esta estructura de datos se supuso como la más optima debido al paradigma en el cual se desarrollo la susodicha aplicación, ya que en el lenguaje funcional se trata de modelar y estructuras cúmulos de datos complejos únicamente por medio de <b>listas</b>, esto con el fin de facilitar su manejo lógico</p>

<p align="justify">Dicha estructura se puede visualizar de la siguiente manera:</p>

<ul>
<li> <b>Destinos</b><br>
<p align="justify">Se manejan como los nodos asociados a sus respectivas listas, pueden ser añadidos o eliminados tanto en el grafo estático como en el dinámico.<br>
<b>Ejemplo:</b> Un nodo se representa como: <code> (nombre ( (vec1 peso1) (vec2 peso2) ... (vecN pesoN) ) ) </code></p></li>

<li><b>Conexiones</b><br>
<p align="justify">Las conexiones se visualizan de forma estructurada como una sub-lista la cual contiene un punto y otra lista con los puntos conectados a este primer punto.<br>
<b>Ejemplo:</b> El nodo 'a se conecta con el nodo 'b de forma bidireccional, y entre ambos hay una distancia de valor 2:<br> <code> ( (a ((b 2))) (b ((a 2))) ) </code></p></li>

<li><b>Grafo o mapa</b><br>
<p align="justify">La lista principal que contiene todas las otras sub-listas con sus respectivos nodos, se modela en la interfaz por medio de un mapa.<br>
<b>Ejemplo:</b> Un mapa con cuatro ciudades podría verse así:<br>
<code> ( ("NYC" (("WA" 2) ("NO" 3)))
 ("WA" (("NYC" 3) ("SF" 5))) 
("SF" (("WA" 5) ("NO" 1))) 
("NO" (("NYC" 3) ("SF" 6))) ) </code>
</p></li>
</ul>

***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1565472855/CE3104/Captura_de_pantalla_de_2019-08-10_15-28-06_emgk4c.png" height = 100/>