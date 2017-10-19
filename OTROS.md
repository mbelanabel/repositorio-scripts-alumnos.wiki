**Cálculos aritméticos**

- expr
Permite ejecutar operaciones aritméticas en un proceso.
		expr op1 op2 op3 ...

- \+ suma, - resta, % resto, / división, * multiplicación
	expr $1 + $2 + $3
		var="expr $1 + ... " --->>> var=`expr $1 + $2 ... `