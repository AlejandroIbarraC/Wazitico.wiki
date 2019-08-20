# Problemas a la hora de modificar la variable dinámica
Durante el desarrollo de la parte dinámica del mapa se encontró un inconveniente a la hora de manejar la variable que contendría al grafo, esto sucedió debido a que a la hora de llamarla en cualquiera de las funciones implementadas la variable no presentaba cambios posteriores
## Motivos
Posteriormente se descubrió que la razón por lo que sucedía esto era debido a que la función ya recibía un argumento, el cual se creía que era la lista que se estaba usando, pero esto era solo un argumento que se modificaba de manera local
## Solución
Como se mencionó anteriormente el problema era causado debido a darle un argumento a la función que se suponía debía modificar la variable dinámica, así que la manera de solucionarlo fue eliminar dicho argumento e interactuar de manera directa con el cuerpo de la función
## Referencia
racket, D. (2019). Defining a global variable inside a function in racket. [online] Stack Overflow. Available at: https://stackoverflow.com/questions/33132824/defining-a-global-variable-inside-a-function-in-racket [Accessed 20 Aug. 2019].

# Problemas con interfaz gráfica
