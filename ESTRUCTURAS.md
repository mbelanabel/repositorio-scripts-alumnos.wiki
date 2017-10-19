**Estructuras de control**

##CONDICIONALES##
```
- CONDICIÓN "if"

if  condición 
  then
    órdenes
  [else 
    órdenes]
fi

if   condición
   then
     órdenes
        if condición 2
          then
            órdenes
 
    ....
 IMPORTANTE !! cerrar cada IF
``` 
##SELECCIÓN##
```
 Selección "CASE"

 case variable in
    opción1)
      ....
      ;;
    opción2)
      ....
      ;;
    *) // opcional
      ....
      ;;
 esac
```

```
 Selección "SELECT"
   --- SE INCLUIRÁ EL PROMPT CON PS3="...."
   OPCIONES="Si No" 
    select opt in $OPCIONES 
     do 
      if [[ $opt = "Si" ]] 
       then 
         ....
       elif [[ $opt = "No" ]]     --- se podría analizar y sustituir por un <else> (la otra opción es "No")
        then 
         ....
      fi 
     done
``` 
##BUCLES##
``` 
  FOR, WHILE y UNTIL
*for**
for variable [in lista]
do
 ordenes
done

**while**
while condición
 do
  órdenes
 done

**until**
until condición
 do
  órdenes
 done
```

