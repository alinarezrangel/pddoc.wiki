PDDoc es un documentador de código en [PseudoD](http://pseudod.sourceforge.net/), que genera una pagina web HTML5 en base a los comentarios obtenidos de un programa.

Actualmente, uno de los mayores usos de pddoc es generar la [Pagina Oficial de PseudoD](http://pseudod.sourceforge.net/), siendo esta totalmente generada con pddoc.

Su sintaxis es muy sencilla, al igual que su uso.

Algunos ejemplos de código en PseudoD que utiliza PDDoc son:

```
[DOCUMENTA
@brief Es la rutina principal.
Esta es la invocada al ejecutar el programa.
@arg argc Numero de argumentos
@arg argv Puntero Inteligente a la lista de argumentos(consecutivos en memoria)
@dev Verdadero si todo esta bien y falso de lo contrario.
@errors Active
DOCUMENTA]
funcion Programa
...
finfun
```
