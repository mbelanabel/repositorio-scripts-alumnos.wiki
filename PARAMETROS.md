- $1 ... $9 ------> shift (para ir cambiando el parametro)
- $0 nombre de fichero
- $* suma de todos los valores
- $# número de parametros (no tiene en cuenta $0)
- $? valor de ejecución de un comando: 0 - ejecución ok; 1 – error; 2 - error de dispositivo
- $@ la lista de todos los parametros pasados (for {VAR} in $@)

- $$ - contiene el PID
- $! - contiente el PPID (??)

**utilización** echo $1 ...