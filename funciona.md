# Pruebas de Funcionamiento

Bien, hemos llegado a un punto crucial, comprobar que todo funciona y no se desmorona; como ya sabemos tenemos dos webs que funcionan: OPAC e Interfaz Administrativa, y hay pruebas a realizar en ambas partes,
además, para realizar algunas de estas he añadido catálogo de libros.

Lo ideal a comprobar es lo siguiente:
- Acceso del usuario a su cuenta en la OPAC
- Búsqueda de libros por título
- Préstamos desde la interfaz administrativa
- Backups y Restauración de datos

## Acceso del Usuario
Vamos de una a nuestra OPAC, recordatorio de que se encuentra en **roundabound.biblioteca.es**, nos recibirá la interfaz principal, a nosotros nos interesa un pedacito ubicado en el centro y a la derecha, la caja de Login.
Como hicimos antes, hemos añadido un usuario; bajo los criterios de las contraseñas que habíamos ajustado, en nuestro caso era 8 caracteres como mínimo, una mayúscula, una minúscula y números. El usuario, esta vez,
corresponde al número de la tarjeta, nuestra contraseña en este entorno de prueba es la siguiente:
- Una letra mayúscula correspondiente al tipo de lector: A (Adulto), M (menor)
- El número de su carné de identidad (8 dígitos numéricos obligatorios)
- La letra correspondiente a su documento, en minúscula.

![](/img/LogScreen.PNG)

Suponiendo que está todo correcto, y más nos vale que lo esté, el usuario podrá acceder a la OPAC sin problemas; tendremos un resumen de quien es el usuario, arriba del todo el nombre con su respectiva bienvenida;
desde ahí podremos hacer log-out si lo deseamos. Una nota a aclarar, no es necesario tener la sesión iniciada para poder buscar libros; pero ese es el siguiente punto, por ahora, saber que la interfaz nada más iniciar
sesión se ve como en la imagen siguiente es más que suficiente.

![](/img/user.PNG)

## Busqueda de Libros por Título
Antes no teníamos nada dentro del catálogo, pero personalmente he añadido libros no existentes al catálogo (no voy a indagar en esta parte, se realiza desde la interfaz administrativa). La búsqueda se realiza
desde la OPAC, no es necesario estar con la sesión iniciada, como ya expresé; funciona por medio de coincidencias de texto, cuanto más coincida mejor.

![](/img/Search.PNG)

Los libros existen y aparecen cuando hay coincidencia, busca en todos los campos, tanto en título como en otros campos; si quisiéramos que fuera exclusivamente por algo específico, como una segunda parte, podemos
aplicar un filtro de búsqueda (como el título o autor) y tendremos el resultado más cercano a lo que buscamos.

## Préstamos desde la interfaz administrativa

Como toda biblioteca, permite el préstamo de libros, nosotros ahora tenemos usuarios y tenemos libros, los préstamos pueden ocurrir. Dentro de la interfaz administrativa tendremos un apartado llamado "**Circulación**" que nos presenta varias opciones, aquella que nos interesa ahora mismo es referente al prestar, el cual como lo tenemos en inglés sería la opción de "**Check out**"; ahí nos pedirá el número de tarjeta del usuario, aparecerá automáticamente la primera coincidencia, luego nos pedirá el código de barras de los libros a prestar, aquí no aparecerá la primera coincidencia, debemos escribir el código a mano, por lo general, la forma de catalogar un libro puede variar entre bibliotecas. Cuando todo esté terminado, el préstamo aparecerá automáticamente en la pestaña de "**Checkouts**" (habrá que pulsar un botón que te los muestra, pero está hecho) y podremos verlo en el resultado de la imagen de abajo.

![](/img/Prestamo.PNG)
*Como nota adicional, para las devoluciones no hace falta incluir el número de la tarjeta del usuario, con introducir el código del libro que hayamos indicado, la devolución se habrá hecho correctamente.*

## Backups y Restauración de Datos
Este punto va a ir en conjunto porque forma parte de la misma prueba; vamos a realizar el backup en el momento actual, luego añadiremos un par de registros y volveremos a la versión previa. Como recordatorio, realizar el backup guarda el estado actual de la instancia, si añadimos algo al volver a lo guardado previamente entonces perderemos algunos datos; esto en verdad no es malo en algunas circunstancias, digamos que introducimos algún dato que no corresponde a lo que se sabe de varios usuarios o libros, en lugar de borrar uno por uno, volvemos atrás con el backup y nos soluciona de problemas. Recurrimos de nuevo a los comandos de backup, sólo tenemos una instancia, pero aunque podríamos usar aquel que lo hace con cada una, nosotros nos quedaremos con *Koha-dump* y *koha-restore* en esta ocasión.

![](/img/dump.PNG)

Ojo, vamos a aclarar un tema respecto al backup. Aunque lo hayamos creado, en estas condiciones no es posible realizar un restore. ¿Por qué? Porque todo existe, lanzar el comando en este momento no hará nada, en la línea de comandos aparecerán un montón de líneas marcadas como "error" porque restore no puede trabajar automáticamente sobre las bases funcionando, para ello deberíamos de borrar lo que tenemos y entonces lanzar el restore, primero copiaríamos los dos archivos a una ubicación diferente (o guardarlos directamente en otra con el comando *koha-run-backups*) y entonces usar *koha-remove roundabound* para eliminarla, entonces restore sí funcionará; si no te fías de que el comando no funcione, prueba primero con un clon de la máquina virtual tras realizar las copias de seguridad, luego ejecútalo; si se ha hecho bien, entonces podrás restaurarlo todo y comprobar que está como lo habíamos dejado previamente.

[Seguridad y Backup](backup.md)|[Inicio](README.md)|[Conclusiones y Mejoras Posibles](conclusiones.md)
