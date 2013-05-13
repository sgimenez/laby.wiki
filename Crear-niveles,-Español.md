lo primero que hay que hacer es diseñar el mapa, ya diseñado nuestro mapa, habrá que escribirlo en el computador.
nuestro nivel se diseñará en tu editor de textos preferido. para definir el mapa se deberá escribir "map:" y usar los caracteres 
o    para indicar un muro
w    para indicar una telaraña
.    para indicar una casilla vacía
r    para indicar una roca
R    para indicar una posible roca
→ ↑ ← ↓    para indicar donde y en que dirección aparecerá la hormiga

todos estos caracteres deberán ir separados por un espacio.
veamos un ejemplo.
el texto:


map:
o o o o o o o o o o o o o o o o o o o o o

o → r . W . r . W . r . W . r . W . r . o

o o o o o o o o o o o o o o o o o o o . o

o x . w w w w w w w w . . w w w w w w . o

o o o o o o o o o o o o o o o o o o o o o

title:
text Algorithms
en_US.UTF-8 Algorithms
es_ES.UTF-8 Algoritmos
fr_FR.UTF-8 Algorithmes
 
comment:
text Just algorithms.
en_US.UTF-8 Just algorithms.
es_ES.UTF-8 Son solo algoritmos.
fr_FR.UTF-8 Petits algorithmes.


mostrará el mapa![mapa](http://images.4chan.org/g/src/1368464768159.png)
ahora solo basta añadir titulo y un comentario a tu mapa
el titulo se define escribiendo
tittle:
text[dos tabuladores][titulo en ingles]

ahora escribir las traducciónes
[dodigo de idioma][tabulador][traducción]