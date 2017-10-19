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