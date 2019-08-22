## 9 De agosto de 2019.
El día de hoy desde plena mañana planeamos una reunión para empezar la planificación del proyecto en cuestión. La reunión estaba programada para las 5 p.m del día presente; sin embargo, por motivos de lluvia y choque de horarios en cursos y actividades lectivas decidimos reunirnos de manera no presencial por medio de una llamada en la plataforma "Discord" a las 8:12 p.m.
Durante la reunión se hizo la división principal de tareas por medio de un Excel en línea, en dicha hoja de cálculo se acordaron las tareas a realizar por cada miembro así como las horas que se deberán, teóricamente, invertir en cada una.
La reunión termino con el acuerdo por parte de todos nosotros, los miembros del grupo, acordando empezar al día siguiente con las investigaciones iniciales.
Se termina la llamada a las 10:54 p.m del presente día

## 10 de agosto del 2019
El día de hoy se crea el grupo de WhatsApp "Por la teja en lenguajes" el cual tendrá como fin la comunicación por parte de todos los miembros de manera ágil y rápida.
En principio cada miembro del grupo empezó con su tarea inicial asignada
**Jesús**: Inicia investigación sobre variables mutables y su modificación, investiga sobre algoritmos de búsqueda de rutas y las funciones que serán necesarias
**Alejandro**:Inicia investigación sobre el manejo de la GUI en Racket y su interfaz en general
**Esteban**:Apoya a Alejandro con la GUI, además empieza a crear grafos de prueba para futuras pruebas

## 11 y 12 de agosto del 2019
No hubieron aportes relevantes para el proyecto debido a 

## 13 de agosto del 2019
El día de hoy se realizó el primer commit por parte de Esteban, el cuál contenía el primer prototipo de gráfico estático y el cuál se utilizará para pruebas posteriores y la prueba de todos los métodos en general.
El hecho más importante ocurrido hoy fue el descubrimiento, debido a una consulta con el profesor Marcos Rivera, acerca de que se debía implementar una versión dinámica del grafo, el cuál deberá ser capaz de actualizarse en tiempo real.
Los avances de hoy por parte de cada miembro fueron:
**Alejandro**:Empieza a montar la primera ventana únicamente con dos botones, le pide ayuda a Esteban con el scaling de una imagen, discute con el grupo el dibujo de las rutas
**Esteban**: Pide hacer parte de la documentación general del código, ayuda a Alejandro después de terminar un quiz virtual de física, hace el primer commit con el grafo de prueba, investiga sobre parte lógica para apoyar a Jesús en su trabajo
**Jesús**: Sigue la investigación de "Dijsktra", implementa internamente la función de vecinos y la función que verifica la existencia de una ruta

## 14 de agosto de 2019
El día de hoy Esteban amanece enfermo por lo cuál no asiste al TEC, lo cual imposibilita una reunión presencial, debido a esto la mayoría de ideas se discuten por medio del grupo "Por la teja en lenguajes". Se empieza a implementar la variable global que contendría al grafo capaz de ser mutable por medio de los métodos.
Los avances de hoy por parte de cada miembro fueron:
**Alejandro**: Discute por medio del grupo posibles diseños de mapas de fondo para implementarlos, avanza fructuosamente en gran parte de la interfaz después de programar 5 horas continuas y revisar la página de Gui de Racket(La cual esta referenciada en la documentación respectiva).
Indicia a Jesús la necesidad de tres métodos específicos para ajustar el grafo dinámico a la interfaz. Dichos métodos son "Crear grafo", el cual es capaz de añadir nodos y eliminarlos para representar el grafo, "Conexiones", el cual es capaz de conectar dos nodos y marcar el peso entre ellos, así como la posibilidad de de decidir la direccionalidad de las rutas, y "Rutas", el cual busca la ruta mas corta y la devuelve, así como las rutas alternas ordenadas de mayor a menor según el peso de sus nodos
**Esteban**: Implementa la función lógica para obtener los pesos entre nodos con el fin de ayudar a Jesús con la lógica de rutas, implementa una función que retorna el peso de una ruta completa, aconseja a Jesús sobre el uso de BFS Y DFS como algoritmos principales para el cálculo de rutas, esto después de muchas pruebas por su parte
**Jesús**: Empieza a implementar el "set!" como primitiva para ajustar la variable mutable y ajusta la lógica previa para ser capaz de implementarse sobre el nuevo grafo dinámico, empieza la implementación de las funciones indicadas por Alejandro.
En este punto empieza a dudar sobre la idea de implementar Dijkstra e investiga sobre otros algoritmos de búsqueda para las rutas, los cuales concluye con Esteban que serían BFS Y DFS

## 15 de agosto de 2019
Este fue el día con mayor cantidad de aportes por parte todos los miembros, además de la mayor reunión colaborativa ya que los 3 miembros nos ayudamos mutuamente en nuestras diferentes áreas con el fin de mantener una división sana del trabajo
Los avances de hoy por parte de cada miembro fueron:
**Esteban**: Ayuda a Jesús con la lógica y Alejandro con partes de la interfaz, agrega los algoritmos de BFS y DFS que implementó
**Alejandro**: Termina la penúltima versión de la interfaz, ayuda a Esteban con la implementación de la lógica de rutas
**Jesús**: Añade los algoritmos solicitados por Alejandro con el fin de complementarlo con los hechos para rutas por parte de Esteban, ayuda a Alejandro con un algoritmo para dibujar flechas bonitas en la interfaz

## 16 de agosto de 2019
Para este punto el proyecto estaba en su punto final, debido a que todas las tareas estaban listas y funcionando de la manera esperada, debido a esto se decide empezar por la la creación de la documentación pertinente.
Además de esto la interfaz se completó de forma definitiva y entre todos los miembros se procedió a unir la parte lógica con la de interfaz.
Los avances de hoy por parte de cada miembro fueron:
**Jesús**: Empieza la documentación en la wiki de GitHub usando formato MarkDown
**Esteban**: Empieza el manual de usuario
**Alejandro**: Sube la versión final de la interfaz, le termina retoques estéticos a todos los mapas usando Photoshop

## 17 de agosto de 2019
El día de hoy se encontraron errores después de conectar la lógica con la interfaz, por lo cual se procedió a corregirlos.
El día de hoy el proyecto estaba listo y funcional en su epítome
Los avances de hoy por parte de cada miembro fueron:
**Esteban**: Arregla el algoritmo para la conexión de rutas y lo mejora considerablemente, se soluciona el error, el cuál consistía en un problema al llamar a la variable global
**Jesús**: Corrige un problema en la actualización de la variable global al insertarse en los métodos, el problema era causado por un mal uso del "set!", el error se soluciona de forma exitosa
**Alejandro**: Reconecta las funciones corregidas por Jesús y Esteban con la interfaz de forma exitosa

## 20 de agosto de 2019
Se añade el manual de usuario por parte de usuario, hasta este punto todos los miembros estuvieron trabajando en la documentación del proyecto.
Se termina la documentación y el manual de usuario
**Alejandro**: Termina de comentar las especificaciones sobre la interfaz
**Esteban**: Le da los toques finales al manual de usuario y pide la opinión de los otros miembros del grupo
**Jesús**: Termina de explicar los algoritmos y las estructuras de datos usadas en el proyecto
**Todos**: Redactan sobre los errores, recomendaciones y conclusiones

## 21 de agosto de 2019
Se da la revisión final al proyecto y se formatea toda la documentación pertinente
Se termina la bitácora de forma colectiva