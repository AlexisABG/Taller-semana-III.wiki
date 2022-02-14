VARIABLES CRUDAS DE LA BASE DE DATOS Ask a Manager Salary Survey


![](https://i.postimg.cc/tRcFqSnT/Variables-raw.jpg)


VARIABLES DESPUÉS DE MODELACIÓN

![](https://i.postimg.cc/Mp7BYzPM/Variables-procesadas.jpg)


METODOLOGÍA

A continuación, se describirá el paso a paso para poder replicar los resultados:

El proceso se realizó utilizando Power BI.

1.	Primero se procede a cargar la información dentro de power BI correspondiente a la base Ask A Manager Salary Survey 2021 (Responses)
2.	Después de esto se procede a realizar una copia de esta tabla
3.	Después de esto se procede a convertir a mayúsculas los valores de la variable Country de la tabla copiada
4.	Una vez hecho esto se eliminan todos los valores duplicados y mediante DAX studio se exportan esta tabla a csv, esto servirá para realizar un diccionario que contenga el dato actual y el valor deseado en otra columna
5.	Se procede a asignar en la columna equivalente el nombre corregido del país de forma manual
6.	Luego de esto se carga este diccionario a porwer BI.
7.	Una vez cargado el diccionario se procede a realizar un join entre el diccionario y la base original sobre la columna country transformada a mayúsculas, como resultado se trae la columna corregida de país almacenándose como Country OK, de esta forma se realiza la limpieza. Este método permite mayor facilidad al momento de escalar el ejercicio ya que ofrece la posibilidad mediante la interfaz gráfica de la hoja de calculo agregar las filas adicionales que fueran necesarias para actualizar el proceso.
8.	De la misma forma se realiza un procedimiento similar para la columna currency y currency other, se transforman a mayúsculas y se crean diccionarios posteriormente se realiza el join para traer la columna con el nombre corregido.
9.	Una vez se tiene esto mediante lenguaje M se crea un condicional para multiplicar por la tasa de cambio correspondiente a currency en el caso que esta sea diferente al valor Other y por el valor de la tasa correspondiente a currency – other en caso que la variable currency sea igual a other. A continuación un ejemplo 

`if [Currency]="USD" then [Annual salary]*3935.15 else if [Currency]="GBP" then [Annual salary]*5324.14 else if [Currency]="AUD/NZD" then [Annual salary]*2820.56 else if [Currency]="CAD" then [Annual salary]*3102.24 else if [Currency]="CHF" then [Annual salary]*4257.43 else if [Currency]="EUR" then [Annual salary]*4493.35 else if [Currency]="HKD" then [Annual salary]*504.97 else if [Currency]="JPY" then [Annual salary]*34.06 else if [Currency]="SEK" then [Annual salary]*431.20 else if [Currency]="ZAR" then [Annual salary]*258.19 else if [Currency]="OTHER" and [#"Currency - other"]="ARS" then [Annual salary]*37.14 else if…` 
el valor resultante se almacena en una nueva variable llamada Salario en COP

10.	Una vez calculados los salarios anuales se procede a calcular las compensaciones en pesos de la misma manera que en el punto anterior, solo que esta vez tomamos la columna Other monetary comp, se almacena el resultado en una nueva variable llamada Compensations.
11.	Por último, se suman las columnas creadas Salario en COP y Compensations para obtener el salario total en pesos.
12.	Se proceden a crear los objetos visuales solicitados o deseados conforme a la necesidad del problema.

Notas: El valor tomado para la TRM corresponde al día 08/02/2022

