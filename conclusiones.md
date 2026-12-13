# Conclusiones y Mejoras Posibles

Koha ha resultado ser un proyecto curioso en el que trabajar, porque refleja bastante la realidad de como funciona una biblioteca, con una interfaz web para los administradores y los usuarios donde cada uno puede realizar lo que desee hacer; aunque no sea el programa utilizado por defecto en las bibliotecas del mundo frente a otros, si ha demostrado tener capacidades de poder ser manejada por un grupo pequeño, tiene las herramientas necesarias para que cualquiera pueda entenderlo con una explicación rápida. Pero... no es perfecto, tiene muchos fallos que podrían mejorarse, en ciertos aspectos es confuso, como los puntos que voy a explicar ahora.

## Instalación Confusa

Este es un fallo más concreto de la documentación en sí; la confusión entra cuando te das cuenta que esta cree que vas a usar HTTPS en tu instalación, que en sí no es un problema, es la salida a internet, pero... como este se asegura de que es una conexión segura en sí, eliminando la necesidad de tener que introducir el nombre de dominio en el archivo de hosts. Pero por supuesto, porque obvia que haces esto, no explica el motivo de que en caso de realizarlo en un entorno de pruebas sin HTTPS, no puedas acceder de una a la página y en su lugar tengas un mensaje de error en el navegador, no es muy grave, se puede averiguar que es lo que necesitas hacer, pero debería de contemplarse esa posibilidad.

## Catalogación Extensa

Es un punto extraño a mencionar, pero la introducción de datos para nuevos objetos, en la lista hay un montón de etiquetas a rellenar, pero hay unos 4 campos que son obligatorios a rellenar; te dice que son obligatorios una vez has terminado de introducir los datos e intentar añadirlo a la colección. Una vez ocurre ya puedes más o menos hacer click en dichos campos se autorrellenan. Algunos de los campos no es que no sean rellenables, es que son completamente innecesarios; cuando acabas con la inserción aparece un formulario rellenable adicional, este es mucho más completo, debería de ser la página principal de inserción de libros, porque si los demás campos son obligatorios y se rellenan automáticamente... ¿Entonces porqué no crear una interfaz más sencilla en lugar de crear una interfaz con 9 pestañas diferentes?

## Documentación verdaderamente traducida

Vale, no es en sí del programa, pero... es que si en la selección incluyen documentación en varios idiomas, pero al entrar... pues no cambia, sigue en inglés, a veces los términos que utilizan, incluso con un traductor, pueden llegar a ser bastante confusos. Es una crítica más que nada a la documentación oficial.

## Ausencia de Listado de Libros en la Interfaz Administrativa

En esta interfaz puedo buscar directamente usuarios, tienen su propia sección y aparecen ordenados de forma automática alfabéticamente, sin embargo, los libros no. ¿Cómo se accede al listado de los libros? Pues hay que hacer tres pasos, primero irse al apartado de catalogación y luego, desde ahí hacer una búsqueda con parte del título de el libro que buscamos. ¿Por qué no tienen su propio acceso rápido? Pues se me escapa, pero sería mucho más sencillo buscarlos, si necesitas encontrar alguno por una letra específica; o en caso de que haya muchas coincidencias, ya no necesitarías tener que entrar en el submenú de un submenú.

Salvo por estas pequeñas incongruencias, Koha es bastante completo y funciona bastante bien; accesible para muchos en lugar de aquellos que son software propietario; una alternativa de código abierto era bienvenida y demuestra que aunque no es la más utilizada, sí tiene las herramientas necesarias para ser considerada como competente frente a los otros gestores de bibliotecas. Koha tiene su espacio, su comunidad y siguen trabajando en el proyecto a día de hoy, porque durante la realización de este proyecto, salió la siguiente versión (26.05.06) en Noviembre de este año, pero esa versión es para que la descubra otra persona.

[Pruebas de Funcionamiento](funciona,md)|[Inicio](README.md)|[Bibliografía](documentacion.md)
