# Administración y Gestión de Usuarios

Bien, vamos por partes; durante la instalación ya hemos creado un usuario esencial para el funcionamiento de Koha, el administrador. Este usuario será el principal encargado de realizar las 
tareas administrativas de nuestra biblioteca; la interfaz de creación es sencilla, debemos añadir personalmente sus datos, a que biblioteca pertenece y además una contraseña que debe cumplir
con los requisitos (al menos 1 mayúscula, un número y longitud de al menos 8 caracteres). 

![](/img/Admin.PNG)

Para continuar, deberemos terminar de realizar la instalación de Koha, este paso se realiza en medio de la instalación, cuando termina todo el proceso, el programa te redirecciona automáticamente
a la interfaz administrativa con una ventana de Login. En este cuadro es donde introducimos las credenciales de nuestro usuario administrador, recuerda que la contraseña debía tener
ciertos parámetros a la hora de adjudicarla; al introducirla correctamente al fin tendremos acceso a la interfaz administrativa (y al OPAC).

![](/img/Log.PNG)

![](/img/AdministratorPage.PNG)

Pero ahora mismo, como hemos pasado rápido desde la instalación hasta este punto, los usuarios que creemos siempre serán administradores y no queremos eso, por obvios motivos,
cualquier persona podría hacer cambios sin preguntar o cosas peores, para eso debemos añadir nuevas etiquetas de usuarios.
Desde la interfaz, podemos entrar en la administración y buscar una sección llamada "**Patrons and Circulation**", en su interior tendremos acceso a las categorías de ususario,
se nos presenta en su interior una tabla con los usuarios creados; ahora mismo sólo veremos la categoría de Admin, del tipo "**Staff**" y este tipo es lo que debemos tener
cuidado a la hora de crear nuevas categorías de usuario; cuando tienen este tipo, los usuarios pueden acceder a la interfaz administrativa y cambiar lo que les plazca;
el aspecto base tras nuestra instalación, es la siguiente:

![](/img/Category1.PNG)
