**Cálculos aritméticos**

- expr
Permite ejecutar operaciones aritméticas en un proceso.
		expr op1 op2 op3 ...

- \+ suma, - resta, % resto, / división, * multiplicación
	expr $1 + $2 + $3
		var="expr $1 + ... " --->>> var=`expr $1 + $2 ... `

**Utilización en estructuras de control**

- exit (salida del bucle)
	exit 0 - proceso sin error; exit 1 - proceso con error

- break/continue
	break -> sale del bucle.
	continue -> vuelta al inicio del bucle 'loop'

- false/true
	Permite realizar bucles infinitos.
	while true (do while .t.)

 **FUNCIONES**
```
- Las funciones serán definidas al inicio del programa.
	
 nombre_función()
  {
   instrucción
   }

-> serán llamadas por el nombre_función, 
   dentro del control del programa-script (sin paréntesis)


```

```
  tput cup (fila) (columna) - situar la visualización de "echo"
 (x=`pwd`  - guarda en la variable x el valor de pwd)
 (expr=` ... ` - realiza la operación aritmética) 
```