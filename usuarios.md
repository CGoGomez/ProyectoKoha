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

Aunque seguramente haya la pregunta de "*¿No se puede configurar por medio de archivos de configuración?*" y yo digo: Sí pero no. Si bien no hay nada que evite que se configure desde los archivos
en verdad se recomienda más hacerlo desde la interfaz web por motivos de seguridad y coherencia; además, desde los archivos de configuración por lo general, son referentes a la configuración
general. Por eso es recomendable hacerlo desde la interfaz administrativa, un conjunto de motivos de seguridad, integridad, persistencia y mantenimiento.
Añadir una nueva categoría de usuario es sencillo, sólo hay que añadir una etiqueta, con su propia designación; luego tendremos la pestaña de usuarios donde podremos añadir a uno nuevo.

![](/img/Pre-patron.PNG)

![](/img/add.PNG)

La interfaz de agregación de usuario es sencilla, fácil de comprender, varios campos a rellenar; el campo importante es la contraseña, que usa el formato predeterminado (8 caracteres, una mayúscula, una minúscula
y un número), lo mismo que con la contraseña de administrador. Luego tras completar la información adecuada se añadirá el usuario. Pero no te asustes si no lo ves, tiene una explicación, ordena
automáticamente por orden alfabético; nosotros podemos buscar por cualquiera de los campos que hayamos rellenado y saldrá en los resultados. Si no indicamos nada y buscamos, entonces tendremos el listado
de los usuarios, en este caso tenemos 2: El administrador y un usuario de la categoría adulto.

![](/img/usuarios.PNG)

Ahora quedaría comprobar que los usuarios pueden acceder y consultar los libros de la biblioteca, pero como no tenemos libros actualmente en su interior, pues podemos aplazar esta prueba hasta el
apartado de **Pruebas de Funcionamiento** que seguirá luego. Por ahora, nos conformamos con saber que podemos añadir las categorías necesarias; con recordar que a los usuarios normales no debemos
otorgarles el rol de "Staff" entonces estará todo en orden. Para el próximo paso, tenemos los backups, este será un paso importante.

[Koha: Puesta a Punto](puesta.md)|[Inicio](README.md)|[Seguridad y Backups](backup.md)
