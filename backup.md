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
- El primer archivo es un "**sql.gz**" que contendrá toda la información de la base de datos.
- 
