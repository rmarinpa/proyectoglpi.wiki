Para realizar la carga masiva de datos, debemos bajar la estructura de la tabla, para poder moldear la data. 

Para esto, debemos irnos a la Base de Datos y dirigirnos a la tabla, en este caso, utilizaremos la tabla 'glpi_computers'.

Procederemos a bajar la data, en formato "CSV to MS Office" 

![](https://i.imgur.com/bmaeXsg.jpg)

Abrimos el archivo Excel.

> Nota: En caso de que la data aparezca todo en una sola columna, debemos dirigirnos al apartado de Datos > Texto en columna. Seleccionar el apartado de "Delimitados" y damos siguiente. Luego, seleccionamos los separadores por caracteres, en este caso, por ser formato CSV, se delimita por comas, seleccionamos la coma y damos finalizado.

![](https://i.imgur.com/YJ8BwPS.jpg)

La primera fila, corresponde a los nombres de la columna de la Base de Datos.  Y la segunda fila, corresponde a los datos insertados en esas columnas.

> Nota: El ID puede quedar en blanco, ya que, automáticamente MYSQL, sigue la siguiente secuencia de id que sigue. 

Una vez, moldeada la data, procederemos subirla a la tabla correspondiente. 

La pagina usada para convertir formato CSV a SQL es: 
http://www.convertcsv.com/csv-to-sql.htm

Seleccionamos nuestro archivo CSV y procederemos a subirlo.

![](https://i.imgur.com/GXUIO8P.jpg)

En este apartado, debemos insertar el nombre de nuestra tabla en el apartado de "Schema table" . En este caso, será  "glpi_computers"

![](https://i.imgur.com/DbKREz7.jpg)

Generamos el script con la sentencia Insert.

![](https://i.imgur.com/Qfu8gLx.jpg)

Copiamos el script generado. Exceptuando la creación de la tabla de Base de Datos.

Insertamos el script en la base de datos

![](https://i.imgur.com/sJTh30g.jpg)

Las plantillas de tipos de objetos se encuentran acá: 

https://drive.google.com/open?id=1zT3O8jI-oEBr0w55SkyPua7jqEm7tuul