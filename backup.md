# Seguridad y Backup

Bien, estamos en una parte bastante importante. Siempre está la pregunta de qué hacer en caso de error, pues Koha tiene sus propios comandos para asegurar que todo vaya bien. En este caso
no entraremos en las interfaces, todo se realizará desde línea de comandos. Ahora, seguramente haya una duda, "¿Debo saberme estos comandos de memoria?" No, ni por asomo, lo ideal sería preparar
un script que se lance en ciertos momentos, como por ejemplo a cada hora; pero eso lo dejaremos como algo opcional, puesto que esto es un entorno de prueba, no vamos a necesitar
tener que asegurarnos de que no cae nada al servicio de todo el mundo... porque solo accedemos nosotros, así que presentaré los comandos y lo que hacen.

Todo comienza con:

```bash
koha-dump roundabound
```

Comando esencial, al lanzarlo crea dos archivos diferentes en la ruta "**/var/spool/koha/roundabound/**" con dos extensiones distintas al igual que sus funcionalidades:
- El primer archivo es un "**.sql.gz**" que contendrá toda la información de la base de datos.
- El segundo corresponde a la extensión "**.tar.gz**" y contiene la información restante, configuración y otros datos de la instancia.

Y además puede ir incluido de diferentes opciones, **--exclude-indexes** mantiene fuera los índices de Zebra (el buscador) de la copia, **--exclude-logs** no incluye los logs o **--uploaded_files** que mantiene los archivos subidos
y se puede consultar más por medio de **--help**; no puedes indicar el nombre que va a tener el archivo, para ello deberás cambiarlo manualmente una vez esté terminado. 
***Nota: Todas las opciones van previo al nombre de la biblioteca de nuestra instancia, la única excepción es el comando de ayuda.***


```bash
koha-run-backups
```

Funciona casi como el comando anterior, su mayor diferencia es que este funciona con cada una de las instancias que tengamos, no distingue entre unas y otras; también realiza lo mismo, dos tipos de archivo diferentes
en la misma ruta por defecto, o no, porque para eso tiene sus propias opciones de comando:
- **--output ruta-de-destino**: Te permite guardar el backup en cualquier ruta a elección; la ruta de destino debe existir.
- **--days**: Permite indicarle cada cuanto tiempo deberá hacer automáticamente un backup en días.
- Ambos comandos son no excluyentes del otro, se pueden combinar para que guarde en un lugar concreto cada cierto tiempo.

```bash
koha-restore /ruta/biblioteca-fecha.sql.gz /ruta/biblioteca-fecha.tar.gz
```

¿Has terminado de realizar las copias? Bien, el comando superior te permitirá recuperar las instancias que se hayan visto dañadas, **koha-restore** es nuestra herramienta para poner todo en orden. Aunque has de andar con
ojo, el uso de ese comando restaura a como tuvieras la instancia al momento de crearse, si realizaste algún cambio posterior a la creación de estos archivos y restauras, todo cambio posterior se perderá.
También es posible realizar un backup de la base de datos de forma exclusiva, si el problema es único a esta; sin embargo no veremos esa parte aquí, puesto que Koha ya nos otorga la manera de tener todo con un par de comandosno muy complejos.

Algunas pruebas serán realizadas en el siguiente apartado, las pruebas de funcionamiento.

[Administración y Gestión de Usuarios](usuarios.md)|[Inicio](README.md)|[Pruebas de Funcionamiento](funciona.md)
