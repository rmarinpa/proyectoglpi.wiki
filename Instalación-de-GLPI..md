Instalación de GLPI en un área local para uso de laboratorio.

-Instalar xampp-win32-5.6.31-0-VC11-installer en la ruta C:/xampp Permitir acceso de Apache a la red, saltará un mensaje. Debemos dirigirnos a xampp-control y habilitar Apache y MySQL con el botón Start.

-Para entrar al panel de administración de MySQL pondremos la siguiente ruta en nuestro navegador: http://localhost/phpmyadmin Si todo sale bien, nos abrirá el panel de MySQL.

-Copiar la carpeta de GLPI en la siguiente ruta: C:\xampp\htdocs

-Luego de eso, debemos irnos al navegador y entrar a la siguiente ruta: http://localhost/glpi Nos saldrá un panel de instalación de GLPI, aceptamos las condiciones. Luego de eso, nos preguntará dónde deseamos alojar nuestra base de datos, en el caso de que no tengamos una, crearemos una, asignando un nombre en el campo de texto. Nos mostrará nuestras credenciales iniciales y podremos ingresar ya a GLPI. Nota User: glpi pass: glpi

-Para instalar los plugins debes pegar las carpetas a la siguiente ruta: C:\xampp\htdocs\glpi\plugins. Ingresamos a glpi con nuestras credenciales. Nos situamos en la fila de Configuración e ingresaremos a complementos. Nos mostrará todo los plugins que tengamos. Para habilitarlos, debemos instalarlos y luego activar. Tenemos todo listo para usar GLPI.