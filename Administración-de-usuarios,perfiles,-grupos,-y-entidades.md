
### 1. Usuarios

Para acceder a los usuarios, debemos dirigirnos a Administración > Usuarios.

![](https://i.imgur.com/EhzOQhT.jpg)

Para crear un nuevo usuario, debemos pinchar en el botón "+"

![](https://i.imgur.com/2skvgjs.jpg)

Este es el formulario de los usuarios.

![](https://i.imgur.com/AVdCjCN.jpg)


> Nota: El perfil, determina la limitación de permisos que puede tener un usuarios, en este caso, crearemos un usuario de tecnico mantención. Los permisos no serán los mismos, que un usuario con perfil de Tienda o Super Administrador.

> Si es el caso, los usuarios pueden ser recursivos. Esto significa, que los usuarios podrán ser utilizado en todo el árbol de la entidad.

>Importante: Dado el item anterior de la inserción masiva de datos. Los usuarios no pueden gestionarse masivamente, ya que, la base de datos cuenta con una encriptación especial para GLPI y sus usuarios. 


### 2.- Perfiles.

Para acceder a la administración de perfiles, debemos dirigirnos a Administración > Perfiles

![](https://i.imgur.com/yNwkOFL.jpg)

Para crear un nuevo perfil, debemos pinchar en el botón "+".

![](https://i.imgur.com/IydaBXV.jpg)

Nos mostrará la primera parte del formulario para la creación del perfil.

![](https://i.imgur.com/jL3IrVI.jpg)

> Nota: La interfaz simplificada es una interfaz más restrictiva. Está pensada en usuarios de autorización menos, con menos permisos en la tienda. Por ejemplo una tienda, ya que, solo debe tener acceso a sus activos e incidentes. La interfaz estandar, es la interfaz con todo los modulos que puede tener la aplicación.

Acá veremos como se comporta los usuarios con el perfil que acabamos de crear.

En la pestaña de "Activos" veremos todo los permisos que le podemos otorgar, en esta sección. 

![](https://i.imgur.com/kjEJQLA.jpg)

En la pestaña de "Asistencia". Podemos otorgarle los permisos para la modificación, eliminación o inserción de un ticket.

![](https://i.imgur.com/TPzPes4.jpg)

En el apartado de asociación, debemos seleccionar los activos que queremos que el perfil tenga acceso y poder así, crear incidencias dentro del activo.

![](https://i.imgur.com/3tJ5wml.jpg)

### 3.- Grupos 

Para acceder a la administración de grupos, debemos dirigirnos a Administración > Grupos.

![](https://i.imgur.com/B6rsAF7.jpg)

Presionamos en "+" para ingresar un nuevo grupo.

![](https://i.imgur.com/MO6pWBF.jpg)

Este es el formulario de creación de grupos.

![](https://i.imgur.com/WxgwHWu.jpg)

### 4.- Entidades.

Para acceder a las entidades, vamos a Administración > Entidades

> Las entidades son grupos de seguridad, a los que el usuario o puede acceder si no pertenezca a el, además las entidades están configuradas en forma de árbol, empezando por la entidad raíz que es la única que se tiene por defecto.

![](https://i.imgur.com/HvtWoxA.jpg) 

Para agregar una entidad, debemos dirigirnos al botón "+".

![](https://i.imgur.com/0a860A9.jpg)

Aquí creamos la nueva entidad y le diremos si está al mismo nivel o debajo de otra entidad, en el caso de la primera entidad que creemos 

![](https://i.imgur.com/xn6KW3p.jpg)

Para entender un poco más, sobre las entidades, está este gráfico. Donde muestra las entidades de Mantención y Tecnología al mismo nivel entre ellas, mientras que las tiendas cuelgan de ellas. Como vemos, ésto es un árbol jerárquico.

En éste árbol jerárquico, los usuarios que pertenecen a una entidad, no puede acceder a la otra a menos que la entidad esté por debajo a la entidad que pertenece y tenga acceso recursivo.

> Nota: DegasaCL Pertenece a la raíz de las entidades hijas.


