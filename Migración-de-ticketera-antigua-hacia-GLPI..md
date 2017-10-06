Para poder realizar una migración de la ticketera antigua a GLPI, debemos tener en cuenta la estructura de la base de datos de ambas. Tener en cuenta que no son los mismos datos, así que se debe moldear acorde de GLPI.

Debemos entrar con las credenciales del hosting, y entrar al PhpMyAdmin.

https://imgur.com/TUZyad1

Nos mostrará toda las bases de datos existentes, en el hosting.



Seleccionamos la base de datos de la ticketera antigua.


Ahora, nos dirigimos a las tablas de generación de tickets.

Ingresar en la tabla y exportar en formato CSV MS Office, con formato de exportación personalizado, nos dirigimos al apartado de "Opciones específicas al formato" y le hacemos un check a "Poner los nombres de campo en la primera fila".

Se exportará toda la data en formato CSV, 

*Nota: Los archivos CSV (del inglés comma-separated values) son un tipo de documento en formato abierto sencillo para representar datos en forma de tabla, en las que las columnas se separan por comas (o punto y coma en donde la coma es el separador decimal: Argentina, España, Brasil...) y las filas por saltos de línea.*

Al abrir el archivo, tendrás que tener en cuenta las ID. Son muy importantes en el proceso de migración ya que, será el puente entre la ticketera antigua y nueva. 

Para poder hacer la migración, debemos comprarar los datos e insertarlas en las columnas correspondientes. 

Un ejemplo sería, la columna "description" de la ticketera antigua con "content" de GLPI ambos cumplen con la función de almacenar la descripción del tickets.

Al preparar toda las columnas con la data correspondiente, procederemos a subir el archivo CSV a una pagina convertidor de lenguaje SQL.





