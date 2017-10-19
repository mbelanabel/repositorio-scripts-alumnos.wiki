##LÍNEA DE ÓRDENES##

**METACARACTERES**
-  "?", UN CARÁCTER , a? - a1, a2, ...
-  "\*", UNO O VARIOS CARÁCTERES, a* - todo lo que empieze por a
- "[ ]", SUSTITUCIÓN, a[1-5] a1, a... a5

**AGRUPAMIENTO**
- ord1;ord2;ord3           - ejecución sucesiva
- (ord1;ord2;ord3)         - en conjunto
- (ord1;ord2;ord3)>archivo - redirigido a un archivo 
- ord1&&ord2               - ejecuta ord2 si ord1 ha tenido éxito
- ord1||ord2               - ejecuta ord2 si ord1 no ha tenido éxito
- ord1|ord2                - se ejecutan las órdenes encauzadas enviandosé información de una otra

Segundo plano en ejecución: utilizar "&"

**CARACTERES ESPECIALES**
- " \\   " .....inhibe la interpretación del siguiente carácter
- " ' '  " .....no se interpreta lo incluido entrecomillado
- " \""  " .....no se interpretan los caracteres incluidos, salvo $,\\,",' 
- " ` `  " ....ejecuta la órden incluida

  