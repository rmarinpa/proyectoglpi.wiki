***
Para poder realizar una migración de la ticketera antigua a GLPI, debemos tener en cuenta la estructura de la base de datos de ambas. Tener en cuenta que no son los mismos datos, así que se debe moldear acorde a GLPI.

Debemos entrar con las credenciales del hosting, y entrar al PhpMyAdmin de la ticketera antigua, para extraer la data de los tickets.

![](https://i.imgur.com/TUZyad1.jpg)

Nos mostrará toda las bases de datos existentes, en el hosting.

Seleccionamos la base de datos de la ticketera antigua.

Ahora, nos dirigimos a las tablas de generación de tickets.

Ingresar en la tabla y exportar en formato CSV MS Office, con formato de exportación personalizado. Nos dirigimos al apartado de "Opciones específicas al formato" y le hacemos un check a "Poner los nombres de campo en la primera fila.

![](https://i.imgur.com/4Emr5nw.jpg)

Se exportará toda la data en formato CSV, 

> Los archivos CSV (del inglés comma-separated values) son un tipo de documento en formato abierto sencillo para representar datos en forma de tabla, en las que las columnas se separan por comas (o punto y coma en donde la coma es el separador decimal: Argentina, España, Brasil...) y las filas por saltos de línea.*

Al abrir el archivo, tendrás que tener en cuenta las ID. Son muy importantes en el proceso de migración ya que, será el puente entre la ticketera antigua y nueva. 

Para poder hacer la migración, debemos comprarar los datos e insertarlas en las columnas correspondientes. 

Un ejemplo sería, la columna "description" de la ticketera antigua con "content" de GLPI ambos cumplen con la función de almacenar la descripción del tickets.

>  Puedes crear un ticket, en GLPI como prueba, para comprobar dónde van los campos.

Al preparar toda las columnas con la data correspondiente, procederemos a subir el archivo CSV a una pagina convertidor de lenguaje SQL.

La pagina que usé fue:

http://www.convertcsv.com/csv-to-sql.htm

Al momento de guardar el Excel con la data ya moldeada, la procederemos a subir, dando en el botón de seleccionar archivo.

![](https://image.ibb.co/fSyTLb/csvconvert.jpg)

>  En la caja de texto, mostrará la base de datos, con sus columnas y filas correspondientes.

Ahora, procederemos a configurar el nombre de la tabla, en este caso sería la tabla "glpi_tickets", en la caja de texto llamada "Schema table". Además, destildaremos la casilla de create table, ya que, existe la tabla en GLPI.

![](https://i.imgur.com/8kESTNg.jpg)

Procederemos a crear el script, con el botón de CSV to SQL insert.

![](https://i.imgur.com/ruTawV4.jpg)

Procedemos a copiar el script creado e insertarlo en las intrucciones SQL de la tabla glpi_tickets.

![](https://i.imgur.com/1mh0OG1.jpg)



***