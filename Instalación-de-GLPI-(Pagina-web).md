> La aplicación está totalmente escrita en PHP y requiere de un servidor Apache con soporte
para PHP4 como mínimo, aunque se recomienda PHP5, así como una base de datos de MySQL
4.1.2.

Requisitos
* Apache.
* PHP 4 o superior
* MySQL 4.1.2 o superior 

Instalación

Descargar el fichero con GLPI desde este link:

http://glpi-project.org

Debemos dirigirnos a subdominio, en el servidor. 

![](https://i.imgur.com/asE0b8O.jpg)

Creamos el subdominio 

![](https://i.imgur.com/gCcC1sR.jpg)

Luego, nos dirigimos al directorio raíz del subdominio. 

![](https://i.imgur.com/COngNer.jpg)

Descomprimir el fichero descargado en la carpeta raíz del directorio virtual de nuestro servidor
WEB, se nos creara una carpeta llamada glpi. Si queremos, la podemos renombrar.

![](https://i.imgur.com/SJbzpGF.jpg)

Si queremos acceder a la instalación mediante un navegador WEB, debemos ingresar el nombre del subdominio designado.

EJ: inventariocl.degasa.cl

Aquí se nos mostrará la pantalla de instalación, en la que se nos solicita el idioma que
queremos usar en nuestro sistema. 

![](https://i.imgur.com/YJnqdlc.jpg)

En el siguiente paso se nos mostrara la licencia de uso, y si estamos de acuerdo, marcamos la
opción: He leído y ACEPTO los términos de la licencia enunciados arriba, y pulsamos en
el botón Continuar. 

![](https://i.imgur.com/pgR6qRp.jpg)

Aquí empieza propiamente la instalación, si es una actualización a un sistema GLPI que ya
tengamos instalado, pulsaremos en el botón Actualización, pero en caso de querer hacer una
nueva instalación, pulsaremos en el botón Instalación. 

![](https://i.imgur.com/qM9x3HK.jpg)

En la siguiente ventana se nos solicitaran los
datos necesarios para conectarse al servidor de MySQL, en este caso, como está en el servidor, pondríamos localhost, también nos pide un usuario con privilegios
administrativos para conectarse al servidor MySQL con todos los permisos, así como su
contraseña. Usa vez introducidos los datos solicitados, pulsamos en el botón Continuar. 

![](https://i.imgur.com/dZYliku.jpg)

En este caso, se nos mostrará una ventana con la conexión a las bases de datos ya existente en el PhpMyAdmin.
Como estamos realizando una instalación limpia del sistema, crearemos una nueva base de datos llamada "BaseDeDatos", pulsamos siguiente.

![](https://i.imgur.com/CSggdxN.jpg)

La base de datos ha sido creada e inicializada para GLPI, pulsamos continuar.

![](https://i.imgur.com/fzNREdD.jpg)

Ha acabado la instalación de GLPI correctamente. Nos muestra una pantalla, con las credenciales iniciales para poder ingresar.

![](https://i.imgur.com/Cp9bV3l.jpg)