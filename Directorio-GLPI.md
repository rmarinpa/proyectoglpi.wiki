La estructura de GLPI una vez instalada está compuesta por una seria de directorios en
donde de manera organizada se encuentran los ficheros php que permiten generar las
vistas que observa el usuario desde el navegador web, clases del modelo orientado a
objetos, ficheros de rótulos dependiendo del lenguaje o idioma configurado para utilizar
la aplicación, librerías externas que permiten funciones complementarias fabricadas por
terceros, plugins que permiten mejorar y actualizar el software y un contenedor de
documentos que genera la aplicación como soporte de documentos anexos a las
incidencias que se registran a través del sistema.

![](https://i.imgur.com/1HFnB7c.jpg)

front/: En este directorio se encuentran los ficheros php que se encargan de
generar dinámicamente el despliegue de formularios y vistas de GLPI.

![](https://i.imgur.com/0d2I77Q.jpg)

lib/: En este directorio se almacenan las librerías externas, desarrolladas por
terceras partes, pero requeridas por glpi para su operación.

![](https://i.imgur.com/AvJf0ln.jpg)

inc/: En este directorio se almacenan todas las clases que componen las
entidades que definen la aplicación.

![](https://i.imgur.com/1ffMeyy.jpg)

locales/: En este directorio se almacena el conjunto de archivos que contienen
las cadenas, títulos o rótulos que observa el usuario en la aplicación. Cada archivo en
este directorio contiene la traducción de los mensajes dependiendo de un idioma en
particular (glpi incluye soporte para 32 idiomas).

![](https://i.imgur.com/ap8qntu.jpg)

plugins/: En este directorio se almacenan los plugins que se descargan del
repositorio del proyecto y se instalan en la herramienta. Una vez descargado el plugin
necesario, el usuario copia su contenido en este directorio para que desde glpi en el
apartado denominado Plugins pueda realizarse la instalación del mismo.