El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1 o 2, mañana o tarde), curso académico, nombre del proyecto (deliberaciones, almacenamiento,...) e ID de ópera. Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_
* Todas las figuras deben tener una leyenda y deben ser referenciadas y explicadas en el cuerpo del texto del documento
* Evitar repetir la misma información en varios sitios. En un informe técnico se debe intentar contar las cosas en un solo sitio salvo el resumen, introducción y conclusiones en donde es frecuente repetir información y, en caso de tener que repetir algo para aclarar la lectura del texto se debe poner una referencia al sitio principal donde se dan detalles del asunto en cuestión. Ejemplo: Como se explica en la Sección X, el entorno de desarrollo que se usa en el proyecto es ZZZZ.

* Debe quedar clara, en cada bloque, la diferencia entre:
  * el **proceso abstracto** de gestión definido
  * la **herramienta** que da soporte e implementa  dicho proceso y cómo se usa dicha herramienta
  * la posible descripción de la **instalación** de dicha herramienta si es que fuera relevante y necesario. En muchos casos podría ser más práctico poner un vídeo y poner un enlace al mismo describiendo estos pasos.
  * **evidencias** de que ha seguido el proceso descrito con las herramientas descritas en su propio proyecto 
  * lecciones aprendidas si las hubiera. En este apartado se pueden poner reflexiones y lecciones aprendidas. Se hizo algo de una forma y se ha visto que, tal vez, hubiera sido mejor hacerlo de otro modo, por ejemplo. 

En el proceso abstracto se define la norma de uso del proceso sin especificar nada concreto con respecto a una herramienta determinada (e.g. Git). En la parte de cómo dar soporte a ese proceso con una herramienta determinada se especifican detalles de cómo dar soporte al proceso abstracto con la herramienta. Por último, en las evidencias se deben enlazar a partes del repositorio de su proyecto donde se pueda ver que ha seguido los procesos y herramientas descritos. Recuerde que **Las herramientas son medios que dan soporte a un proceso, no son el proceso**.

* Pensar en todo momento que el documento debería ser comprensible por otros compañeros vuestros que no hayan hecho el 
trabajo. En muchos los casos esto no suele ser así y el documento suele dar por asumidos muchos conocimientos y  no pone referencias a dónde buscar más información.

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
[González Fernández, Alfonso](https://github.com/alfgonfer) | HH | 7 | YY | 2 | 4 | Implementación de algoritmo de recuento borda y una prueba 
[Solís García, Javier](https://github.com/javsolgar) | HH | 22 | 386 | 11 | 6 | Ley de d'Hont, algoritmo substracción e implementación de pruebas automáticas de Selenium en Travis
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

### Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

El algoritmo de mayoría relativa consiste en un tipo de votación que escoge al ganador con la mayoría de votos, existiendo dos tipos: bipolar y múltiple. En el caso de bipolar únicamente nos encontramos con dos opciones, pudiendo votar a favor, en contra o abstenerse, saliendo ganador la opción con más de la mitad de los votos. Para el caso de múltiple, contamos con numerosas opciones y sus votos correspondientes, si una de estas opciones cuentan con más de la mitad de los votos, sale ganadora, pero si ninguna lo logra entraremos en un bucle que consiste en la eliminación de la opción menos votada, descontar sus votos del total y comprobamos nuevamente, esto continuará hasta que una de las opciones cuente con más de la mayoría de los votos.

Hablando sobre la implementación del algoritmo de mayoría relativa, lo podemos encontrar en la función de relativa(), siguiendo la explicación previa respecto al funcionamiento del algoritmo, este recibe las opciones de la votación con sus nombres, identificadores y votos correspondientes, se le añade un nuevo parámetro 'postproc' a cero y aprovechamos ese instante para recabar el número total de votos. Una vez tenemos la lista, mientras que queden dos o más opciones, iremos comprobando que porcentaje de los votos tiene cada opción, si supera más de la mitad de los votos, se cambia su valor de 'postpoc' a uno, indicando la opción ganadora, pero si ninguna supera ese margen, obtenemos la opción menos votada, la eliminamos de la lista y descontamos sus votos del total. Al final, la función nos devolverá dos opciones, la ganadora y la que sería la segunda opción más votada.

El algoritmo de mayoría absoluta es un tipo de votación en la que para que haya un ganador, éste necesita obtener más del cincuenta porciento de los votos. Como en el algoritmo de mayoría relativa puede ser tanto bipolar como múltiple. Sea como sea la votación, si alguno de los participantes no ha conseguido un porcentaje mayor al cincuenta porciento se considerara que la votación no ha sido satisfactoria y haría falta repetirla si se quieren conseguir un ganador.

En cuanto a la implementación del algoritmo de de mayoría absoluta, que se encuentra en la función absoluta(). El algoritmo recibe las opciones de la votación con sus nombres, identificadores y votos correspondientes, se le añade un nuevo parámetro 'postproc' a cero para indicar que ninguno es el ganador. Ya obtenido los datos si estos tienen más de dos opciones se buscara si alguno de ello ha obtenido más del cincuenta porciento y se le asignara al parámetro 'postproc' a uno, por lo cual es el ganador, si no lo hubiera sería necesario repetirla votación como se menciono hasta obtener un ganador. Por otro lado si sólo existe una opción, a esta se le asignara un uno a su parámetro 'postproc'.

El algoritmo de d'Hont es un método del promedio mayor, usado para asignar escaños y que es común mente usado en sistemas de representación proporcional, por ejemplo, en listas electorales. En este método se irá dividiendo de forma iterativa, mediante sucesivos divisores, los votos totales obtenidos por cada una de las opciones participantes, de forma que en cada iteración se le asignará el escaño a la opción con mayor cociente. Para conocer más de la ley de d'Hont pinche: [aquí](https://es.wikipedia.org/wiki/Sistema_D%27Hondt).

En cuanto a la implementación del algoritmo de d'Hont se encuentra en la función dhont(). El algoritmo recibe como parámetros: "type", el cual identifica el tipo de algoritmo a seguir en la votación, en este caso deberá de ser "DHONT"; "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo repartirá los escaños según los pasos definidos en el algoritmo de [d'Hont](https://es.wikipedia.org/wiki/Sistema_D%27Hondt), y una vez obtenidos los resultados, el algoritmo responderá con un una lista de diccionarios, en la que vendrán las opciones por el número de escaños obtenidos. El diccionario de cada opción contendrá su nombre, su número, el número de votos y el número de escaños obtenidos, que estará definido en la variable 'postproc'.



Cambios que se han desarrollado para el proyecto:

1. Aplicar paridad a los resultados.

2. Aplicar la ley d’Hondt.

3. Aplicar el algoritmo de mayoría relativa.

4. Aplicar el algoritmo de recuento borda.

5. Aplicar el algoritmo de mayoría absoluta.

6. Soportar diferentes tipos de votación: el módulo de postprocesado dispone de las opciones de votación según la ley D’Hondt (con o sin paridad), algoritmo de mayoría relativa, absoluta y de recuento borda.

### Visión global del proceso de desarrollo
Para comprender como ha sido el proceso de desarrollo seguido durante le ejecución del proyecto, se expondrá como ejemplo la implementación del incremento de la ley de d’Hont. Esta nueva funcionalidad consiste en permitir la realización, según el proceso descrito por la ley de d’Hont, de votaciones. Este método está diseñado para ser eficaz a la hora de garantizar la proporcionalidad entre los votos y el número de asientos, o escaños recibidos, en unas elecciones. Para conocer más de la ley de d’Hont pinche aquí: [d'Hont](https://es.wikipedia.org/wiki/Sistema_D%27Hondt).

Como cualquier nueva funcionalidad que se decide añadir al proyecto, se definen las tareas a realizar, las cuales serán: el desarrollo de la nueva funcionalidad en sí misma, y la realización de las múltiples pruebas, que se encargarán de detectar el correcto funcionamiento de la nueva funcionalidad.

Para poder organizar estas tareas, se ha utilizado la herramienta de “issues” proporcionada por GitHub, y a su vez, estas han sido organizadas en el tablero de la sección “projects” asignada a cada equipo. A cada “issue” se le ha asignado una etiqueta que muestra cual es su objetivo: “bug”, “enhancement” o “test”. Una vez creada la “issue”, se le asigna a los miembros del equipo encargados de la misma. Para conocer más sobre la gestión de las “issues” seguida por los miembros del proyecto, pulse aquí: [Gestión de incidencias](https://github.com/decide-part-andarax/decide/wiki/Documento-del-proyecto-(Decide-Part-Andarax-Post-Procesado)#gesti%C3%B3n-de-incidencias-1500-palabras-aproximadamente)

En este caso, para el desarrollo del incremento de la ley de d’Hont, se crearon las "issues": [Aplicar la ley de d’Hont](https://github.com/decide-part-andarax/decide/issues/2) y [Test ley d’Hont](https://github.com/decide-part-andarax/decide/issues/5), las cuales fueron asignadas a los miembros del equipo: Francisco Javier [Francisco Javier](https://github.com/fragonlug) y [Javier](https://github.com/javsolgar).

Una vez asignadas las tareas, se pasó al proceso de programación. Para ello se creó una nueva rama, desde la rama “develop”, en la que poder desarrollar la nueva funcionalidad y se movió la “issue” de “Aplicar la ley de d’Hont” a la columna de “in progress”. Tras esto, se clonó la nueva rama y se comenzó el proceso de programación, el cual se realizó sobre el IDE elegido de cada uno de los miembros asignados.

En cuanto al desarrollo de la ley de d’Hont, tanto Francisco Javier, como Javier, comenzaron estudiando el funcionamiento de la Ley de d’Hont. Tras comprender su funcionamiento y escribieron entre los dos el algoritmo en pseudocódigo, para asegurarse que comprendían correctamente cual es el funcionamiento de esta Ley. Tras esto, los dos programaron de forma paralela, pero ayudándose mutuamente, de forma que ambos iban solucionando los posibles inconvenientes encontrados durante la programación. Una vez que uno de los dos consiguió una versión completa del código, y libre de bugs, se hizo “commit” y “push” sobre el repositorio, y se comprobó que se pasaban todas las pruebas de Travis hechas hasta el momento. En cuando se consiguió un “commit” funcional, y que pasaba todas las pruebas de Travis, se marcó como finalizada la “issue” con título: “Aplicar la ley de d’Hont”. 

A continuación, se inició el desarrollado de la prueba de la funcionalidad, por lo que se desplazó la “issue” de “test de la ley de d’Hont” a la columna de “in progress”. Seguidamente, los dos participantes de la “issue”, que continúan siendo Francisco Javier, y Javier, debatieron sobre cuales serían las pruebas necesarias, para poder comprobar el correcto funcionamiento del algoritmo desarrollado previamente.

Una vez se decidieron las pruebas a realizar, se siguió un procedimiento parecido anterior, en el cual, tras repartirse las pruebas, cada miembro empezó a desarrollarlas, y tras comprobar el correcto funcionamiento de estas, se hizo “commit” y “push” sobre el repositorio. Cuando se terminó esto, y se comprobó que la rama sobre la que se estaba desarrollando pasaba las todas las pruebas de Travis, se marcó como finalizada la “issue” en cuestión.

Para finalizar, una vez que se tuvo la certeza de que la funcionalidad estaba correctamente desarrollada e integrada con el resto del proyecto, y tomando como referencia las pruebas de Travis, se realizó una “pull request” sobre la rama “develop”. Cuando se comprobó que la “pull request” también cumplía correctamente las pruebas de Travis, y que no se encontraba ningún problema serio respecto al análisis de Codacy, se completó la petición de “pull request”. Al terminar todo este procedimiento, se puede decir que el desarrollo de la funcionalidad en cuestión ha sido finalizado.

En concreto, todo el proceso descrito en esta sección, fue elaborado sobre la rama [/decide/postproc-dhont](https://github.com/decide-part-andarax/decide/tree/postproc-dhont).

En el caso de las "issues" desarrolladas de manera individual, se sigue un proceso similar, solo que se eliminan las interacciones con posibles compañeros de desarrollo, pues el responsable de la misma es una única persona.


### Entorno de desarrollo

A continuación, se pasará ha comentar el entorno empleado para el desarrollo, tanto las versiones como los pasos seguidos para definirlos.

Cuatro de los miembros hemos utilizado una máquina virtual con el sistema Ubuntu 20.4 Server desplegada en VirtualBox y un cliente SSH llamado PuTTY, con una carpeta compartida entre el sistema anfitrión y la maquina virtual. En cuanto al otro miembro, éste cuenta con una partición con el sistema Ubuntu 20.04.

Primero se explicará lo necesario para preparar el entorno de desarrollo en una máquina virtual.

**Preparación del entorno**

En primer lugar se necesita instalar una versión actualizada del programa VirtualBox, aquí se proporciona un enlace donde obtenerlo: https://www.virtualbox.org/wiki/Downloads 

También se necesitará disponer de una imagen del sistema operativo antes mencionado, Ubuntu 20.04 Server, a continuación un el enlace donde se puede obtener: https://ubuntu.com/download/server

Una vez instalada y desplegada la máquina se pasará a instalar un cliente SSH, en este caso se utilizará PuTTY el cual se podrá obtener aquí: https://www.putty.org/. Ya instalado el programa antes de arrancarlo debemos configurar una apertura entre la máquina virtual y la anfitriona, para ello abriremos la configuración de puertos de la máquina virtual y colocaremos lo siguiente:

_Para el SSH se indica el puerto 22 en la máquina y el 2223 en el anfitrión._
_Para el despliegue de la aplicación decide se empleará el puerto 8000 en ambos sistemas._

A parte de estas configuraciones en la máquina virtual se deberá configurar en PuTTY lo siguiente:

_Host: localhost_
_Port: 2223_

Ya conectado se nos pedirá el usuario y contraseña de nuestro sistema, una vez aceptada está listo para utilizarse. 














## Gestión de incidencias (1.500 palabras aproximadamente)
En este apartado desarrollaremos los procesos que se deben seguir a la hora de gestionar las incidencias que surjan durante el desarrollo del proyecto, diferenciando entre internas y externas. En el primer caso, el problema que surja debe estar originado en nuestro módulo, mientras que en el segundo caso, el problema debe de tener origen en algún módulo externo al nuestro, causando problemas en el nuestro.

### Gestión de incidencias internas
A continuación se expondrá el proceso que se debe seguir para lograr resolver los problemas encontrados durante el desarrollo de nuestro módulo:

1. Para poder crear la incidencia de este tipo, el problema debe de estar originado en nuestro módulo, sin afectar al resto del proyecto.
2. A continuación nos dirigiremos al apartado 'Issues' del repositorio en GitHub, generando aquí la issue sobre nuestro problema, avisando por los canales de comunicación al equipo.
3. El contenido de la issue debe de seguir esta estructura: resumen del problema, cómo replicar dicho problema y finalmente indicar la posible fuente del problema. Además se les debe asignar esta issue a quienes estuvieron desarrollando la característica problemática, junto a la label 'bug'.
4. Cuando las personas logren resolver el problema, deben dirigirse a la issue en cuestión e indicar los cambios realizados para resolver el problema, quienes han estado involucrados en la solución y los commits que reflejan estos cambios. Además, se avisará al resto del equipo a través de los canales de comunicación definidos.
5. Finalmente se cierra la issue una vez resuelto el problema. 

Dicho proceso lo podemos ver reflejado en la siguiente [incidencia ](https://github.com/decide-part-andarax/decide/issues/32). En esta issue podemos observar que se ha encontrado un fallo del algoritmo de mayoría relativa durante la ejecución de los tests, indicando como replicar el problema y la posible fuente del problema. Se añade la label 'bug' y se les asigna a las personas involucradas en el desarrollo del algoritmo, posteriormente se añade el comentario indicando como se ha solucionado el problema y los commits donde se refleja la solución.

### Gestión de incidencias externas
A continuación se expondrá el proceso que se debe seguir para lograr resolver los problemas encontrados durante el desarrollo de nuestro módulo, pero que dicho problema está relacionado con módulos externos al nuestro:

1. Para poder crear la incidencia de este tipo, el problema debe de estar relacionado con nuestro módulo pero estando originado en un módulo externo.
2. A continuación nos dirigiremos al apartado 'Issues' del repositorio en GitHub, generando aquí la issue sobre nuestro problema, avisando por los canales de comunicación al conjunto de equipos.
3. El contenido de la issue debe de seguir esta estructura: resumen del problema, cómo replicar dicho problema y finalmente indicar la posible fuente del problema. Además se les debe asignar esta issue a quienes estuvieron desarrollando la característica problemática, junto a la label 'bug'. En caso de desconocer el origen directo del problema, se le asignará a los coordinadores del módulo problemático para que gestionen el problema.
4. Cuando las personas logren resolver el problema, deben dirigirse a la issue en cuestión e indicar los cambios realizados para resolver el problema, quienes han estado involucrados en la solución y los commits que reflejan estos cambios. Además, se avisará al resto del equipo a través de los canales de comunicación definidos.
5. Finalmente se cierra la issue una vez resuelto el problema. 

En nuestro caso no ha surgido ningún problema de este tipo con lo que lamentablemente no podemos ofrecer un caso de la aplicación de este proceso. 

## Gestión del código fuente (1.500 palabras aproximadamente)
### Herramientas utilizadas
Hemos usado [Github](https://github.com/) para alojar el proyecto, usando [Git](https://git-scm.com/) como sistema de control de versiones. Para la edición del texto, hemos usado distintos entornos, como [Visual Studio Code](https://code.visualstudio.com/) o [PyCharm](https://www.jetbrains.com/es-es/pycharm/).

### Organización del repositorio
Para llevar a cabo la gestión del código se decidió en su día organizarlo de la siguiente manera:

A parte de la rama master, hay otra rama principal, develop, que es compartida por todos los subgrupos del repositorio decide-part-andarax. Solo se trabajará sobre ésta si se ha consultado previamente con TODOS los miembros del repositorio y éstos dan su aprobación, y será para llevar a cabo acciones relacionada con la configuración de otras herramientas, como Travis.

Dentro del repositorio hay tres proyectos dintintos con sus respectivas issues para cada uno de los subgrupos. Éstos son gestionados por los miembros de cada subgrupo, que deben otorgarle a cada issue un título, una descripción (si procede) la persona o personas encargadas de llevarla a cabo y una etiqueta para saber por qué se ha creado. Aquí la vista de los tres [projects](https://github.com/decide-part-andarax/decide/projects) y de una [issue](https://github.com/decide-part-andarax/decide/issues/3).

Para llevar a cabo las funcionalidades sobre el proyecto, se sacarán las ramas de la rama develop, adoptando la siguiente nomenclatura que fue consensuada en su momento: nombreMódulo-nombreIncremento, donde nombreMódulo es el nombre del módulo (voting, authentication, postproc) y nombreIncremento serán una o dos palabras que reflejen el incremento que se va a llevar a cabo en esa rama. A excepción de esto, si dos módulos tienen que integrarse y quieren realizar pruebas, crearán una rama cuyo nombre será nombreMódulo1-nombreMódulo2. Ejemplo de [rama normal](https://github.com/decide-part-andarax/decide/tree/postproc-borda) y de [rama de integración](https://github.com/decide-part-andarax/decide/tree/voting-postproc).

A la hora de hacer merge de las ramas creadas con develop, primero se deberán ejecutar todos los tests en local y comprobar que corren de manera satisfactoria, sin ocasionar nuevos errores. Si esto ocurre, podrá crear una pull request, en la que se deberá dar información de lo realizado en esa rama mediante un título y una breve descripción más explicativa. Aquí un ejemplo de una [pull request](https://github.com/decide-part-andarax/decide/pull/14).

Esta manera de organización ha sido llevada a cabo por todos los subgrupos de decide-part-andarax, por tanto, para nuestro subgrupo se aplica de la misma forma. La única diferencia con otros módulos ha sido que nosotros, decide-part-andarax-postprocesado ha realizado los tests sobre la misma rama de la funcionalidad, a diferencia de otros compañeros que han creado ramas para realizar los tests. Esto quiere decir que nosotros, antes de subir las implementaciones a la rama develop, ya estábamos probando que nuestros tests se ejecutasen bien en conjunto con los demás y asegurándonos de que la funcionalidad siguiera el comportamiento esperado. De esta manera nos evitábamos crear ramas adicionales y hacer el repositorio más simple.

### Commits
Sobre los commits, se dejó un poco de libertad personal en cuanto a cuándo hacer commit, pero se estableció una nomenclatura en cuanto a la información que debía contener, acordando que debían tener un título en el que se reflejase lo realizado en ese commit. Esto incluye también commits en los que se hayan tenido que corregir errores o hacer pequeñas adiciones a las funcionalidades. Al contrario que para el merge, no era necesario tener toda la funcionalidad perfectamente implementada para hacer los distintos commits, y tampoco había que dar una descripción detallada de lo realizado.

[Commit normal](https://github.com/decide-part-andarax/decide/commit/ca07c6c34dc3b6705c04e5bbc0255a5a986bc3f5)

[Commit corrigiendo errores](https://github.com/decide-part-andarax/decide/commit/1f64c06b6ad975151496cff307b33688a0a16683)

[Commit añadiendo tests](https://github.com/decide-part-andarax/decide/commit/630ae63db5e5d0554a4def24b6ec88d04da97f45)

### Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto. 

### Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega