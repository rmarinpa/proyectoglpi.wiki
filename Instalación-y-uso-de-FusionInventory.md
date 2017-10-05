FusionInventory, se utiliza para gestionar la información de la computadora, insertándola en GLPI, como un activo. 

fusioninventory-agent_windows funciona anexo con fusioninventory (plugin de glpi). Para su correcta instalación debes otorgarle permisos de administrador, pulsando botón derecho sobre el programa. Seleccionamos el lenguaje preferido y daremos siguiente. Nos saldrá el mensaje de bienvenida, daremos siguiente. Aceptas los acuerdos de licencias y presionas siguiente. Tipo de instalación por defecto y siguente. Dejamos el directorio de instalación por defecto y siguiente. Nos dirigimos al campo de Destinos Remotos.

    Ésta parte es importante, debes ingresar la siguiente URL en el campo de texto.
    http://*tu_direcciónip*/plugins/fusioninventory/
    
    Si no conoces tu dirección ip, debes ir al simbolo del sistema y poner el comando ipconfig, tu ip será 
    la que aparece al lado de Dirección IPV4.
    
    *Para abrir el simbolo del sistema, debes ir al botón de busqueda y escribir cmd, saltará una pantalla negra.*
    
    Un ejemplo sería:
    
    http://198.0.0.1/plugins/fusioninventory/
    
    *Nota* 
    *Copiar y pegar el enlace, porque más adelante se utilizará para la configuración del programa al GLPI.
    *
Pulsas siguiente.

Luego de eso, dejar por defecto todo, ponemos siguiente a toda las pantallas hasta llegar a Options Diverses. Dejamos en check, las primeras dos opciones solamente y pulsamos siguiente.

Siguiente hasta que inicie la instalación y finalizamos .

Para la configuración del cliente, debemos dirigirnos en GLPI a la fila Administración y luego en Entidades.

Nos aparecerá nuestra Entidad de SU (Super usuario)

Pinchamos en nuestra única entidad y pinchamos dónde dice FusionInventory

En servicio URL debemos pegar la URL que anteriormente copiamos y guardamos cambios.

Para inventariar, un equipo debemos ir al navegador de nuestro computador cliente e insertar la URL

http://*tu_direcciónip*:62354/

Ejemplo:

http://198.0.0.1:6235/
Nos mostrará la página de FusionInventory y pulsamos Force an Inventory. Si nos salta OK, el computador, estará inventariado. Eso podemos verlo en el GLPI, situandonos en inventario y seleccionando la pestaña de computadoras.