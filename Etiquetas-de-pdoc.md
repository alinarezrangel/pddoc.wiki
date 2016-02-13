En un comentario de pddoc, la información se clasifica por etiquetas. Una etiqueta indica que un determinado texto o argumento posee un significado adicional. Actualmente pddoc soporta las siguientes etiquetas:

* `@brief ...`: El resto de la linea, es tratada como una descripción breve.
* `@arg arg ...`: La primera palabra de la linea es tratada como un argumento y el resto de la linea como su descripción. Se puede usar para documentar argumentos para funciones.
* `@dev ...`: El resto de la linea es tratada como la descripción del valor de retorno de la función.
* `@file ...`: Al igual que `@section`, inserta un titulo o una nueva sección que no es generada en base al código. No se agrega al indice.
* `@section ...`: Igual que `@file`.
* `@pbreak`: Inserta un salto de linea obligatorio.
* `@addindex ...`: Agrega el resto de la linea al código HTML del indice.
* `@mark ...`: Marca el punto actual para poder accederlo con un anclaje.
* `@nocbreak`: No agrega `<br/>` al final de las lineas.
* `@errors type`: Fija la seguridad del código a `type`. Este puede ser: `Active` para un código siempre seguro, `Inactive` para un código que puede lanzar errores, `Volatil` para un código inestable y por ultimo `Optional` para un código que bajo condiciones externas, puede lanzar un error.
* `@list`: Inicia una lista sin orden.
* `@listel ...`: El resto de la linea es tratada como un elemento para una lista sin orden.
* `@listend`: Termina una lista sin orden.
* `@cbreak`: Agrega `<br/>` al final de las lineas.
* `@nsection mark title...`: Crea una nueva sección no generada en base a código, de anclaje `mark` y titulo `title`.

Solo los comentarios que esten entre `[DOCUMENTA` y `DOCUMENTA]` serán paseados.