# Índice
1. [Resumen ejecutivo](#resumen-ejecutivo)
    * [Indicadores del proyecto](#indicadores-del-proyecto)
    * [Integración con otros equipos](#integración-con-otros-equipos)
2. [Descripción del sistema](#descripción-del-sistema)
3. [Visión global del proceso de desarrollo](#visión-global-del-proceso-de-desarrollo)
4. [Entorno de desarrollo](#entorno-de-desarrollo)
5. [Gestión de incidencias](#gestión-de-incidencias)
6. [Gestión del código fuente](#gestión-del-código-fuente)
7. [Gestión de la construcción e integración continua](#gestión-de-la-construcción-e-integración-continua)
8. [Gestión de liberaciones, despliegue y entregas](#gestión-de-liberaciones-despliegue-y-entregas)
9. [Ejercicio de propuesta de cambio](#ejercicio-de-propuesta-de-cambio)
10. [Conclusiones y trabajo futuro](#conclusiones-y-trabajo-futuro)

***

# Resumen ejecutivo 

Este proyecto ha sido llevado a cabo con el fin de poner en práctica los conceptos teóricos vistos en la asignatura relativos a la gestión de un proyecto. Además, se han aplicado los conocimientos adquiridos en prácticas mediante incrementos en el código.

El equipo de trabajo del módulo de votaciones decidió antes de la puesta en marcha del proyecto los incrementos de la aplicación que se llevarían a cabo en los siguientes _milestones_. Las modificaciones se han hecho sobre el proyecto existente de [Wadobo](https://github.com/wadobo/decide), una plataforma de voto electrónico educativa.

> El primero de ellos es la opción de crear votaciones de Sí/No.

> El segundo es añadir preferencia a una votación, es decir, definir una ordenación para las opciones de la pregunta. El incremento consistió en implementar la funcionalidad para crear votaciones con ordenación de las posibles opciones.
> Esta funcionalidad consiste en crear votaciones en las que las respuestas tengan un campo adicional de tipo numérico que puede ser introducido para establecer un orden de preferencia entre las distintas opciones que se le da a la pregunta.
>
> Cabe mencionar que este incremento se encuentra implementado en el módulo de votaciones, por lo que solamente es gestionado y administrado desde el panel de administración de Django, y para que este incremento se vea reflejado en todas las áreas de la aplicación el resto de módulos tendrían que trabajar para implementarla. Sin embargo, tras haber mantenido comunicaciones entre los grupos de votaciones y postprocesado, finalmente, llegamos a la conclusión que podía integrarse dicha funcionalidad con el algoritmo de postprocesado de Borda, por lo que los encargados de desarrollar cada una de esas funcionalidades en sus respectivos grupos ( @edubotdom y @alfgonfer ) han realizado una integración entre dichas funcionalidades, por lo cual sigue siendo necesario que otros módulos, en especial cabina, realizase este incremento para ser apreciado por el usuario final de la aplicación, pero constituye otro avance para la aplicación.
>
> Además de implementar la definición en el modelo, este incremento ha supuesto modificar las pruebas relativas al módulo de votaciones.

> Con una nueva integración entre nuestro módulo y el de postprocesado, se añadió un elemento al modelo de Voting para poder especificar el tipo de recuento que se hará en postprocesado. Esto supone una mejora en cuanto a la personalización de las votaciones.

>El tercer incremento ha sido añadir una URL configurable/personalizable a una votación. Esto se ha realizado añadiendo un campo a la hora de crear o actualizar una votación. Para acceder a la URL personalizada se tendrá que acceder desde booth/url/link, siendo "link" el campo a rellenado. 
>
>En adición, este incremento ha supuesto modificar las pruebas relativas al módulo de votaciones.

>Por último, se ha almacenado y comprimido el resultado de los votos en un archivo .tar; en dicho comprimido encontramos una carpeta llamada "voting" que contiene los resultados de cada votación por separado en un fichero .txt. Se podrá comprobar que se ha seguido una estructura clara y concisa para la visualización de los votos. Este comprimido se creará en el directorio "/voting".

Con estos incrementos funcionales se pretende agregar valor, además de funcionalidades adicionales para la creación de votaciones, ya que se agregan varios elementos nuevos a las votaciones y su configuración para que las votaciones sean más personalizables y den una mayor información a los usuarios y al administrador.

El desarrollo viene acompañado de pruebas para verificar el correcto funcionamiento de la nueva funcionalidad. Así mismo, el proyecto está integrado con [Travis CI](https://travis-ci.com/github/decide-part-andarax-3/decide) y [Codacy](https://app.codacy.com/gh/decide-part-andarax-3/decide/dashboard) para automatizar la ejecución de pruebas de la aplicación y mejorar la calidad del código respectivamente.

Para disponer de un código  conciso y con una probabilidad de errores baja, se ha utilizado la metodología _Pair Programming_, de forma que, en grupos formados por dos personas del equipo, hemos desarrollado el código. Se ha trabajado a través de sesiones mediante la herramienta Live Share de Visual Studio Code con el objetivo de poder compartir el código, y compartiendo pantalla para visualizar al mismo tiempo los resultados en el entorno ejecutado. Por lo tanto, se considera que la carga de trabajo ha sido la misma para cada miembro de la pareja (independientemente de quién haya hecho cada commit). De esta forma, el código escrito queda supervisado y estructurado por una segunda opinión. Las parejas formadas por el módulo de votaciones son las que siguen:
* Daniel Arellano Martínez y José Manuel Sánchez Ruiz
* Eduardo Miguel Botía Domingo y Juan Noguerol Tirado
* Alejandro Sánchez Saavedra y Javier Vázquez Zambrano

## Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |
[Arellano Martínez, Daniel] | 67 | [15][commits danaremar] | 327 | 13 | [11][issues danaremar] | Creación de preguntas de tipo si/no y control de la duplicidad de opciones en las preguntas
[Botía Domingo, Eduardo Miguel] | 73 | [27][commits edubotdom]| 663 | 10 | [12][issues edubotdom] | Posibilidad para crear votaciones ordenadas y su integración con postprocesado
[Noguerol Tirado, Juan] | 71 | [15][commits juanogtir] | 392 | 8 | [8][issues juanogtir] | Supervisar la creación de votaciones ordenadas, añadir tipo de postprocesado y validaciones
[Sánchez Ruiz, José Manuel] | 67 | [14][commits jossanrui5]| 405 | 10 | [10][issues jossanrui5] | Creación de preguntas de tipo si/no y control de la duplicidad de opciones en las preguntas
[Sánchez Saavedra, Alejandro] | 65 | [16][commits alesansaa]| 235 | 7 | [10][issues alesansaa] |  URL personalizable y almacenamiento y compresión de votos
[Vázquez Zambrano, Javier] | 68 | [19][commits javvazzam]| 353 | 8 | [13][issues javvazzam] | URL personalizable y almacenamiento y compresión de votos
**TOTAL** | 411  | 106 | 2375 | 56 | [64][issues equipo] |

[Arellano Martínez, Daniel]:https://github.com/danaremar
[Botía Domingo, Eduardo Miguel]:https://github.com/edubotdom
[Noguerol Tirado, Juan]:https://github.com/juanogtir
[Sánchez Ruiz, José Manuel]:https://github.com/jossanrui5
[Sánchez Saavedra, Alejandro]:https://github.com/alesansaa
[Vázquez Zambrano, Javier]:https://github.com/javvazzam

[commits danaremar]:https://github.com/decide-part-andarax-2/decide/commits/develop?author=danaremar
[commits edubotdom]:https://github.com/decide-part-andarax-2/decide/commits/develop?author=edubotdom
[commits juanogtir]:https://github.com/decide-part-andarax-2/decide/commits/develop?author=juanogtir
[commits jossanrui5]:https://github.com/decide-part-andarax-2/decide/commits/develop?author=jossanrui5
[commits alesansaa]:https://github.com/decide-part-andarax-2/decide/commits/develop?author=alesansaa
[commits javvazzam]:https://github.com/decide-part-andarax-2/decide/commits/develop?author=javvazzam

[issues danaremar]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Adanaremar
[issues edubotdom]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Aedubotdom
[issues juanogtir]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Ajuanogtir
[issues jossanrui5]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Ajossanrui5
[issues alesansaa]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Aalesansaa
[issues javvazzam]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Ajavvazzam
[issues equipo]:https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+project%3Adecide-part-andarax-2%2Fdecide%2F4+

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros*
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto
### Evidencias de LoC
![danaremar](https://i.ibb.co/PwzyRw2/danaremar.png)![edubotdom](https://i.ibb.co/CtD8Nn2/edubotdom.png)
![juanogtir](https://i.ibb.co/5Mj5fjg/juanogtir.png)![jossanrui5](https://i.ibb.co/x6nF8HB/jossanrui5.png)
![alesansaa](https://i.ibb.co/SXj33CP/alesansaa.png)![javvazzam](https://i.ibb.co/gDbK0t4/javvazzam.png)

*Las líneas de código que se muestran representan las que se han producido en los commits que ha realizado dicho usuario, no las que ha producido realmente. Por tanto, difieren de la realidad, ya que durante el peer-programming ambos miembros de cada pareja han generado líneas de código que, en función de quién haya realizado el commit, se le han asignado a un miembro o a otro. Esto quiere decir que es posible que, con la medida arriba presentada, parezca que **algún miembro no haya llegado al mínimo de líneas de código escritas, aunque en verdad no es así**. Ésto ocurre con el miembro Alejandro Sánchez Saavedra, que aunque no aparezcan reflejadas, ha superado el mínimo de horas de trabajo y líneas de código, trabajando con su compañero Javier Vázquez Zambrano.

## Integración con otros equipos
En el módulo de votaciones nos hemos integrado con los siguientes módulos:
* [Decide-Part-Andarax-Autenticación](https://github.com/decide-part-andarax-2/decide/wiki/Portada-(Decide-Part-Andarax-Autenticación))
* [Decide-Part-Andarax-Postprocesado](https://github.com/decide-part-andarax-2/decide/wiki/Portada-(Decide-Part-Andarax-Post-Procesado))

Esta integración resulta en la compartición de un repositorio común, usando técnicas de gestión del código fuente que se explicarán más adelante. Esta integración fue previamente acordada para trabajar en conjunto y tener relación con los módulos más relacionados con el nuestro de votación. Debido a las nulas posibilidades de reuniones presenciales, se han llevado a cabo conferencias entre varios miembros de cada módulo para llegar a los acuerdos necesarios para la integración, como las tecnologías a usar para la comunicación y la forma de gestionar el repositorio común.

De igual forma, se han realizado colaboraciones entre los equipos de desarrollo para realizar integraciones de funcionalidades que pudiesen aportar valor a la aplicación, ya que por separado tenían un sentido, pero integrándolas cobran aún más y las hacen más útiles. Un ejemplo, es la integración que se ha producido entre nuestro equipo y el de postprocesado, para realizar la integración de la funcionalidad de ordenar votaciones con el postprocesado de Borda. De forma paralela, también se han coordinado los equipos de votación y postprocesado para decidir definir previamente el tipo de recuento que usará una votación.
___
# Descripción del sistema

El sistema _Decide Part Andarax_ se basa en una aplicación de votaciones, donde unos usuarios proponen unas preguntas al público y otros usuarios las responden aportando su propia opinión. Las votaciones pueden abrirse y cerrarse cuando el propietario lo desee y posteriormente se puede hacer un recuento de los resultados.

El funcionamiento del sistema se basa en el uso de módulos o aplicaciones interrelacionadas entre sí. Dichos módulos están desarrollados en el _framework_ de Django. La aplicación se ha diseñado principalmente en lenguaje de programación Python. También se usa JavaScript en el procesado de vistas, y HTML como lenguaje de marcado.

Los diferentes módulos que componen la aplicación son los siguientes:
* Autenticación: Permite el registro de nuevos usuarios, así como el acceso a la aplicación y a las votaciones.
* Base: Este módulo contiene información básica del modelo de la base de datos como las claves y las autenticaciones de votación.	
* Cabina: Con esta aplicación se pueden realizar los votos en la aplicación, accediendo a las votaciones mediante un enlace.
* Censo: Los censos permiten determinar qué usuarios pueden votar en determinadas votaciones y quienes no.
* Gateway: Un módulo que ofrece un servicio de API de la aplicación de Decide.
* Mixnet: Aplicación que ofrece servicios de encriptado y desencriptado de votos, para mantener los votantes en el anonimato.
* Post-procesado: Permite realizar un recuento de los votos para obtener los resultados finales de una votación.
* Almacenamiento: Aquí se mantienen guardados todos los votos de la aplicación.
* Visualización: Este módulo ofrece una representación de los votos en una tabla, para saber la opción ganadora.
* Votación: Contiene la información relativa a las votaciones y a las preguntas que se realizan en ellas.

Cada módulo de los descritos anteriormente se encuentra en una carpeta diferente del proyecto, que es como se suelen desarrollar las aplicaciones en Django.

El funcionamiento de Decide se centra principalmente en el módulo de votación, que permite crearlas, modificarlas y recolectar los resultados, con la ayuda de los demás módulos. Mediante una cuenta de administrador se pueden consultar todos los elementos existentes en la base de datos (preguntas, autenticaciones, usuarios, votaciones, censos, etc.), así como crearlos, editarlos y eliminarlos. Un administrador puede dar permisos a otros usuarios para realizar dichas acciones.

La relación entre los distintos componentes del sistema se puede describir explicando el ciclo de creación de una votación. Este proceso, que constituye uno de los servicios principales de Decide, se describe a continuación.

Cuando un usuario se ha registrado, y tiene los permisos suficientes, puede crear una autenticación. Las autenticaciones sirven para alojar la votación en una URL proporcionada por el usuario.

Una vez obtenida una autenticación, se debe crear una pregunta. Las preguntas son los elementos que se muestran en las votaciones y que deben responder los demás usuarios. Posee una cuestión en la que opinar, y tres o más opciones a elegir. Con estos dos elementos, es posible crear una votación, que no es más que un contenedor de la pregunta para que el usuario decida cuándo hacerla disponible para los votantes. Esto hace posible que una misma pregunta pueda ser reutilizada en diferentes votaciones.

Cuando la votación ha sido iniciada, se puede acceder a ella desde la cabina. Consiste en una URL que contiene el ID de la votación, por lo que debe proporcionarla el creador de la misma. No obstante, no todos los votantes pueden dar su opinión en una pregunta. Deben existir censos, que relacionan una votación con un usuario, de forma que tiene permisos para votar. Esto debe establecerlo el creador de la votación.

Si se considera que ya han votado suficientes personas, o que ha transcurrido el tiempo suficiente, el usuario que creó la votación puede cerrarla para que no puedan responder más votantes. Sólo cuando se ha cerrado la votación se puede hacer un recuento de los resultados.

El recuento de los resultados, una vez procesados, se pueden comprobar en el visualizador. Al igual que la cabina, se necesita el ID para acceder a los resultados. En esta vista se muestra el total de votos de cada opción disponible en la pregunta seleccionada.

Como resumen del funcionamiento de los distintos módulos:

* El módulo de autenticación es necesario para que los usuarios accedan al sistema, creen votaciones y voten.
* Las votaciones precisan de una pregunta, incluida en el módulo de votaciones, y una autenticación. Por tanto, el proceso de creación requiere el módulo base.
* Para establecer quién puede o no votar, se necesita el módulo de censos, y así determinar los votantes objetivo.
* Las votaciones, una vez abiertas, hacen uso del módulo de cabina para recibir las respuestas de los votantes.
* Para el recuento de resultados, el sistema hace uso de la aplicación de post-procesado. Después, se guarda la información de los mismos en el sistema con el módulo de almacenamiento.
* Finalmente, para la representación de los resultados, se usa el módulo de visualización de votos.

El equipo de proyecto ha desarrollado funcionalidades adicionales a la aplicación, que se han integrado una vez diseñadas las pruebas correspondientes. Dichos cambios son:

* **Creaciones de preguntas Sí/No**: Se ha implementado un sistema simple de votaciones con dos respuestas, una afirmativa y otra negativa, para preguntas que requieran menos de tres opciones. Para ello, debe marcar la checkbox correspondiente en el formulario de creación de una pregunta. De esta forma, el usuario no tiene que ocuparse de diseñar las respuestas.
* **Orden de preferencia en una votación**: Se han implementado un tipo de votación que permite ordenar las respuestas de una pregunta por orden de preferencia. No obstante, esta implementación se ha diseñado en el módulo de votaciones, por lo que sólo es accesible desde el panel de administración. Para votar con este sistema el equipo encargado del módulo de cabina debe implementar dicho cambio.
* **URL de votación personalizable**: A la hora de crear una votación, se puede especificar una cadena de texto que se utilizará para acceder a la votación mediante la URL, en lugar de usar el ID. Dicho enlace es "/booth/url/{link}", donde _link_ es la cadena de texto introducida.
* **Almacenado y compresión de resultado de los votos**: Cuando una votación se cierra y se realiza un recuento de los votos, se genera automáticamente un archivo de texto con los resultados, comprimido en un fichero con extensión _.tar_. Si se hace un recuento de varias votaciones simultáneamente, el archivo de texto de cada votación se incluirá en el fichero. Se encuentra en el directorio del módulo de votaciones, en una carpeta llamada _results_.

Estos cambios se han realizado en el módulo de votaciones, del cual se encarga este equipo de proyecto. Para consultar las modificaciones realizadas en otros módulos, consulte el apartado [Integración con otros equipos](#integración-con-otros-equipos) de esta sección.
___
# Visión global del proceso de desarrollo

Con el fin de explicar de manera clara y concisa el proceso de desarrollo, se usará como ejemplo la implementación del incremento correspondiente a las preguntas de tipo si/no, perteneciente al módulo de voting del proyecto.

En primer lugar, se expondrá en que consiste el incremento de ejemplo. Se pretende implementar la posibilidad de hacer preguntas cuyas opciones de respuesta sean si y no. Estas preguntas deben crearse de forma sencilla por el admin, haciendo click sobre una checkbox. Sobre este tipo de preguntas no se pueden añadir más opciones (a parte de si y no).

Una vez descrito el incremento que se quiere realizar, procedemos a describir el procedimiento que se llevará a cabo.

Primero, se definen la tarea o tareas necesarias en el tablero del proyecto correspondiente, en la plataforma de GitHub. Dado que en este caso los tres equipos que participan comparten el repositorio de GitHub, se tienen tres tableros de proyectos diferentes (cada uno correspondiente a un equipo). En el caso de nuestro ejemplo, se estimó que era necesaria una sola tarea para la implementación del incremento. Esta tarea se asignó a dos miembros del grupo que trabajarían en pareja: Daniel Arellano Martínez y José Manuel Sánchez Ruiz.

A continuación, los encargados del incremento crean una rama desde develop donde realizar las tareas necesarias. Esta rama debe tener un nombre descriptivo. Dicho nombre debe empezar por el nombre del módulo al que pertenece el incremento seguido de una o dos palabras claves que describan de forma suficientemente clara en que consiste el incremento. En nuestro ejemplo, se creo una rama con el nombre del módulo de voting y las palabras yes-no como palabras clave descriptivas. El nombre completo de la rama fue el siguiente: voting-yes-no.

Los miembros encargados del incremento realizarán las tareas necesarias. Los miembros se pueden organizar de la manera que estimen oportuna. Si hay más de un miembro asignado en una tarea, estos pueden trabajar en pareja. El código que se vaya desarrollando deberá ser introducido en la rama correspondiente mediante commits. En el ejemplo presentado, los miembros Daniel Arellano Martínez y José Manuel Sánchez Ruiz trabajaron de forma conjunta en pareja. Para realizar el incremento, ambos investigaron las distintas posibilidades y se informaron de como hacerlo. Compartieron lo que sabían en todo momento y completaron el desarrollo de manera conjunta.

El código desarrollado debe de ser probado mediate test. Como se explica en el apartado de ‘gestión del código fuente’, los test pueden hacerse en la misma rama en la que se hizo el desarrollo o en una rama a parte, eso será decisión de los encargados de ese incremento. En el ejemplo del incremento de las preguntas de tipo si/no, se estimó oportuno realizar las pruebas en la misma rama que el desarrollo. Estas pruebas intentan cubrir el código desarrollado y numerosos casos de uso que pueden darse. Se probó, por ejemplo, que el checkbox mediante el cuál se creaban las preguntas de si/no funcionaba correctamente, que al deseleccionar el checkbox se eliminasen las opciones de si y no, que no se pudiesen añadir más opciones a las preguntas marcadas como tipo si/no, etc.

Una vez se realizan las pruebas y habiendo mergeado el código en la rama develop, se da por finalizado el desarrollo de ese incremento y sus pruebas.

Una vez todos los incrementos determinados se hayan completado y se encuentren en la rama develop, los distintos grupos que participan deberán comprobar el correcto funcionamiento de todo el código que hay en la rama develop. Si este comportamiento es correcto, se hará merge a la rama master y se podrá poner esa versión del proyecto desarrollado en producción.

___
# Entorno de desarrollo
Para desarrollar los incrementos funcionales, así como las pruebas y prácticas, hemos usado distintos entornos de desarrollo para los cuales es necesario una configuración previa a su puesta en marcha.

El equipo de desarrollo ha usado las siguientes plataformas y tecnologías:
* SO: [Ubuntu 20.04](https://www.ubuntu.com/download/desktop)
* Lenguaje de Programación: [Python 3.8](https://www.python.org/downloads/)
* IDE: [Visual Studio Code](https://code.visualstudio.com/)
* Framework: [Django 2.0](https://docs.djangoproject.com/en/2.0/)

Para Visual Studio Code se necesitarán extensiones para depurar, interpretar y autocompletar código de python, de forma que sirva como ayuda para los desarrollos posteriores.
En los siguientes apartados, se explicarán los pasos a realizar para configurar cada entorno de forma correcta.

### Entorno de Decide
Para comenzar a usar el entorno, es necesario la creación de un entorno virtual en python para aislar las dependencias dentro de nuestro proyecto y así evitar errores.

* Crear un espacio virtual: `python3 -m venv <myenvname>`
* Cambiar a un espacio virtual: `source <myenvname>/bin/activate`
* Desactivar un entorno virtual: `deactivate`
Es necesario instalar postgres y git, junto con su configuración:
`sudo apt install postgresql postgresql-contrib`
`apt-get install git`
`git config --global user.name "user_name"`
`git config --global user.email email@domain.com`

Para la descarga del proyecto desde el repositorio de GitHub, debemos ejecutar el comando `git clone https://github.com/decide-part-andarax-2/decide.git`. Se recomienda crear el entorno virtual en la misma ruta donde se clone el repositorio.

Abriendo una terminal, y cambiando al entorno virtual, vamos a proceder a instalar los requisitos con `pip install -r requirements.txt` dentro de la carpeta del proyecto Decide.
Lo siguiente será configurar el usuario y base de datos que se usará en Decide. 
```bash
sudo su - postgres #Acceder al bash de postgres
psql -c "CREATE USER decide WITH PASSWORD 'decide'" #Creación del usuario
psql -c "ALTER USER decide CREATEDB" #Otorgamos permisos al usuario
psql -c "DROP DATABASE IF EXISTS decidedb" #Eliminamos la base de datos si existiese
psql -c "CREATE DATABASE decidedb OWNER decide" #Creamos la base de datos y la asignamos al usuario
```
En la carpeta decide, tendremos que crear una copia del archivo local_settings.example.py existente llamado local_settings.py con la siguiente información:
```python
ALLOWED_HOSTS = ["*"]

# Modules in use, commented modules that you won't use
MODULES = [ 'authentication', 'base', 'booth', 'census', 'mixnet', 'postproc', 'store', 'visualizer','voting’,]

BASEURL = 'http://localhost:8000'

APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
}

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decidedb',
        'USER': 'decide',
        'PASSWORD': 'decide',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# number of bits for the key, all auths should use the same number of bits
KEYBITS = 256
```
Entramos en la carpeta del proyecto (cd decide) y realizamos la primera migración para preparar la base de
datos que utilizaremos:
```bash
./manage.py migrate
./manage.py createsuperuser #usuario: decide, email: , password: decide2020
./manage.py runserver #Ejecutamos la aplicación
```
### Entorno de pruebas
Para poder ver la covertura de pruebas tendremos que instalar el paquete `coverage`. Posteriormente, `selenium` será necesario junto a los paquetes de `chromium` para las pruebas de vistas. Para las pruebas de estrés necesitaremos `locust`
```bash
# Dependencia para las pruebas de cobertura
pip install coverage

# Dependencias para las pruebas de vistas
sudo apt install chromium-browser chromium-chromedriver
pip install selenium

# Dependencias para las pruebas de carga
pip install locust
```

### Entorno de Contenedores
Para usar Podman o Docker, necesitamos instalarlos previamente:
* Podman: 
```bash
echo "deb https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/xUbuntu_20.04/ /" | sudo tee /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list
curl -L https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/xUbuntu_20.04/Release.key | sudo apt-key add -

sudo apt-get update
sudo apt-get -y upgrade 
sudo apt-get -y install podman

#Probamos si funciona correctamente con:
podman run hello-world
```
* Docker:
```bash
#Desinstalamos versiones antiguas:
sudo apt-get remove docker docker-engine docker.io containerd runc

#Instalamos dependencias
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

# Instalamos llave de cifrado
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Añadimos el repositorio
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

# Instalamos docker
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io

# Instalamos docker-compose
sudo apt-get install docker-compose

# Añadimos nuestro usuario al grupo docker
sudo usermod -aG docker $USER
# Tenemos que salir de la sesión y volver a entrar para que los cambios tomen efecto

# Probamos que fundiona con:
docker run hello-world
```
Para desplegar decide, ejecutaremos el comando `docker compose-up` en el directorio [docker](https://github.com/decide-part-andarax-2/decide/tree/master/docker), donde se encuentra el Dockerfile necesario para construir el contenedor.

### Entorno de máquinas virtuales
Para ejecutar la aplicación en una máquina virtual, en la carpeta [vagrant](https://github.com/decide-part-andarax-2/decide/tree/master/vagrant) tenemos el archivo VagrantFile que creará dicha máquina.
Primero instalamos vagrant:
```bash
sudo apt update
sudo apt install virtualbox vagrant ansible

#Para probar que funciona
vagrant init ubuntu/trusty32
vagrant up
vagrant ssh -c 'hostnamectl'  
```
Ejercutando `vagrant up` en el directorio donde se encuentra el archivo VagrantFile será suficiente para desplegar la aplicación.
___
# Gestión de incidencias
En este apartado se describirá el proceso de gestión de incidencias. Desarrollaremos, por un lado, cómo se han gestionado las incidencias internas, propias del equipo, y por otro, cómo se han gestionado y el protocolo seguido para la gestión de incidencias externas, tanto las recibidas como las reportadas a otros subsistemas.

### Gestión de incidencias internas:

Para que se trate de una incidencia interna, esta debe afectar solo y exclusivamente al módulo de votaciones dentro del proyecto de decide. El proceso seguido para cualquier incidencia interna se describe a continuación:

En el proyecto se creará una incidencia cuando un miembro se encuentre dispuesto a trabajar sobre un objetivo en concreto sobre el proyecto. Esta incidencia deberá ser creada dentro del proyecto de nuestro módulo con el estado “To Do”, con un título que se corresponda con el motivo de la incidencia. Una vez creada, será asignada a los responsables de esa incidencia y, por último, en el campo “Labels” se indicará el tipo de incidencia u objetivo que se quiere conseguir. A continuación, se muestra una tabla con los diferentes motivos que se puede crear una incidencia:

Tipo | Descripción |
------------- | ------------- | 
Enhancement | Son creadas con intención de realizar una implementación que suponga una mejora en la aplicación o un incremento en la misma. |
Test | Se centran en la realización de diferentes pruebas que cubran alguna implementación realizada o partes de la aplicación que aún no han sido probadas. |
Documentation | Enfocadas a la elaboración de la documentación del proyecto. |
Invalid | Este tipo de incidencias serán creadas cuando se encuentre algún tipo de característica en nuestro sistema que, por ejemplo, razones de seguridad, deben ser eliminadas o modificadas para que la versión final de la aplicación sea la esperada. El motivo de su creación será considerado como un error que debe ser solucionado |
Bug | Estas serán creadas cuando surja algún tipo de error en alguno de los módulos de los subsistemas realizados durante el ciclo de desarrollo del sistema. |
Deployment | Tienen como objetivo, trabajar sobre el despliegue de la aplicación. |
Research | Creadas con el objetivo de realizar una investigación sobre algún elemento que está potencialmente relacionado con el proyecto.

En el caso de tratarse de alguna incapacidad del sistema para realizar una función, algo que provoca un fallo o bug, o algún error sobre el proyecto, se tendrá que describir en la propia incidencia:

   - Error encontrado y traza del error
   - Pasos seguidos para encontrar el error
   - Motivo del error, y que se busca para dar el problema como solucionado

Cuando los miembros del equipo se encuentren trabajando en dicha incidencia, se pasará al estado “In Progress”, y una vez se finalice, al estado “Done”, y sin más dilación se cerrará la incidencia. Cuando se trate de alguna incapacidad del sistema para realizar una función, algo que provoca un fallo o bug, o algún error sobre el proyecto, antes de pasarla a “Done” y cerrarla, se deberá responder a la incidencia con la siguiente estructura, indicando además si hay algún commit involucrado:

   - Diagnóstico del problema
   - Cambios realizados para solucionar el problema
   - Una muestra de que el problema ha dejado de persistir si se considera oportuno.

Asimismo, la persona que creó la incidencia verificará que se ha resuelto correctamente. Una vez hecho esto, dejará el estado de la issue a Done y la cerrará.

A continuación, mostramos varios ejemplos de este tipo de incidencias:

Nombre | Descripción | Tipo |
------------- | ------------- | ------------- | 
[Generación de ficheros residuales](https://github.com/decide-part-andarax-3/decide/issues/86)| Cada vez que se realizaba un recuento de votos se almacena un archivo .tar dentro del módulo de votings. Además este archivo no estaba añadido a gitignore para no subirlo al repositorio. | Invalid |
[Documentación: Conclusiones y mejoras propuestas](https://github.com/decide-part-andarax-3/decide/issues/133)| Realización de un apartado en el documento de nuestro proyecto. | Documentation |
[Pruebas para verificar la no duplicidad del orden de opciones](https://github.com/decide-part-andarax-3/decide/issues/91)| Pruebas de modelo para verificar que no es posible insertar opciones ordenadas por el mismo número, es decir, que no puede repetirse este valor en diferentes opciones. | Test |
[Implementación almacenamiento de fichero con los resultados de las votaciones](https://github.com/decide-part-andarax-3/decide/issues/66)| Guardar en un fichero comprimido los resultados de las votaciones al hacer un recuento (tally). | Enhancement |

### Gestión de incidencias externas

El proceso seguido para las incidencias externas será compartido por los módulos con los cuales nos integramos (módulo de autenticación y postprocesado), y es similar a la gestión de incidencias internas, pero con algunos cambios que se describen a continuación:

1. La asignación de estas incidencias será realizada dependiendo del impacto de esta:
> 1.1. En caso de que se trate de un error que afecte a toda la organización e impida el desarrollo del proyecto, esta incidencia será asignada a los diferentes coordinadores de cada uno de los grupos que conforman decide-part-andarax.

> 1.2. En caso de que se trate de algún tipo de problema de algún módulo en concreto, la incidencia será asignada al coordinador de ese módulo.
La forma de resolución será igual a la desarrollada para las internas del equipo.

Algunas de las incidencias relacionada con nuestro módulo son las siguientes:

Nombre | Descripción | Tipo |
------------- | ------------- | ------------- | 
[Fallo al contabilizar los votos](https://github.com/decide-part-andarax-3/decide/issues/67)| Este problema supuso una pausa en el desarrollo de los incrementos de cada uno de los equipos, dado que al quedarnos sin créditos en Travis, no podíamos continuar con la integración continua seguida, la cual era necesaria para comprobar el correcto funcionamiento de todo el proyecto. Para poder solucionar esto se tuvo que migrar toda la organización para que no perder todo el progreso realizado por los diferentes equipos de trabajo. | Bug |
[Fallo en Travis CI](https://github.com/decide-part-andarax-2/decide/issues/69)| Todos los proyectos fueron afectados por este problema, ya que, al quedarnos sin créditos en Travis, no era posible seguir con la integración continua, la cual era necesaria para comprobar el correcto funcionamiento de todo el proyecto. Para poder solucionar esto se tuvo que migrar toda la organización para perder todo el progreso realizado por los diferentes equipos de trabajo. | Bug |
[Añadir tipo de recuento a Voting](https://github.com/decide-part-andarax-3/decide/issues/109)| Definir el tipo de recuento que seguirá el postprocesado en la creación de una votación. | Enhancement|

___
# Gestión del código fuente

Para llevar a cabo una correcta gestión del código fuente del proyecto desarrollado, se han aplicado una serie de directrices definidas entre todos los miembros del grupo. Estas se han aplicado con el fin de hacer que la gestión del código sea sencilla y permita controlar el desarrollo de los distintos miembros del grupo con facilidad.

En primer lugar, destacamos que varias decisiones se han tomado de forma conjunta entre Decide Part Andarax Autenticación, Decide Part Andarax Post Procesado y este grupo (Decide Part Andarax Votaciones). Debido a que trabajamos de forma conjunta entre tres grupos (lo que se traduce en un trabajo en el que participan 18 personas), hemos pensado que la forma más sencilla de integrar el código de todos los grupos era usando un mismo repositorio para los tres. La plataforma elegida para alojar el repositorio ha sido GitHub, ya que todos los participantes la habían usado anteriormente y se adaptaba a nuestras necesidades. Usamos Git como sistema de control de versiones.

En el repositorio existe una rama master y una rama develop comunes para todos los grupos. La rama develop solo será usada para subir cambios realizados que estén completos, una vez que los encargados de estos cambios comprueben su correcto funcionamiento. Los pull request a esta rama pueden hacerse una vez terminado el desarrollo e implementada la funcionalidad o, si ningún miembro a parte de los encargados de dicha funcionalidad necesita ese código, se puede hacer pull request una vez esté también terminadas las pruebas correspondientes. Aquí tenemos algunos ejemplos de pull requests a la rama develop, en los que se muestran los dos casos mencionados anteriormente:

[Pull requests de funcionalidad](https://github.com/decide-part-andarax-2/decide/pull/15)

[Pull requests con pruebas](https://github.com/decide-part-andarax-2/decide/pull/78)

De forma excepcional y siempre que sea con el fin de corregir algún error, se pueden hacer commit directamente a develop, como el que presentamos a continuación:

[Commit de corrección de errores](https://github.com/decide-part-andarax-2/decide/commit/2e1bc99cbc9c64a8f61c6795173bdc9e9c4eae63)

La rama master solo podrá ser usado por un coordinador de alguno de los grupos, siempre y cuando se consulte con anterioridad al resto de grupos. Se deberá informar de qué se quiere introducir en la rama master y con que fin. Se hará solo cuando sea necesario y deberá ser aprobado por todos los grupos.

Para desarrollar el código necesario, se crearán distintas ramas desde develop, una por cada incremento que se vaya a realizar  (los encargados de más de un incremento pueden realizarlos en la misma rama). Estas ramas pueden usarse para realizar las pruebas de los incrementos desarrollados o, por el contrario, se puede crear una nueva rama si se estima necesario.

Las ramas deben tener un nombre descriptivo, que incluya el nombre del módulo al que pertenecen y el incremento que se va a realizar, resumido en una o dos palabras clave.

Aquí tenemos ejemplos de algunas ramas:

[Rama de URL configurable, módulo de voting]( https://github.com/decide-part-andarax-2/decide/tree/voting-url)

[Rama de preguntas con opciones de orden, módulo de voting]( https://github.com/decide-part-andarax-2/decide/tree/voting-ordering)

[Rama de test de preguntas con opciones de orden, módulo de voting]( https://github.com/decide-part-andarax-2/decide/tree/voting-ordering_tests)

A las ramas creadas para el desarrollo de código, se hará commit siempre que los encargados de dicha rama estimen necesario, manteniendo cierta constancia en estos. Es decir, cada vez que se termine la implementación de un cambio en el código y se compruebe su correcto funcionamiento, este deberá ser subido a la rama correspondiente.

___
# Gestión de la construcción e integración continua

### Introducción y propósito
Desde el comienzo del ciclo de vida del proyecto, tuvimos la intención de implementar un procedimiento de construcción e integración continua con el fin de establecer un proceso que evitase los errores y conflictos que pudiesen surgir al realizar la integración en un proceso de desarrollo que involucre a 18 desarrolladores pertenecientes a 3 grupos de trabajo distintos, en un único repositorio de código común a todos ellos. 
Las razones que nos llevaron a tomar esta decisión, y los objetivos que nos marcamos al trabajar esta estrategia, fue:
* Automatizar el proceso de despliegue
* Simular el comportamiento de la aplicación mediante pruebas al correrlo sobre el entorno sobre el que se ejecutará el proyecto
* Automatizar el proceso de construcción para que a cada incremento desarrollado por cada individuo, se realicen todas las pruebas pertinentes y ver que no se han cometido errores o conflictivos, para controlar el estado del proyecto en todo momento.
* Realizar revisiones de estilo y formas del código fuente para mantener una estética limpia del código y reducir su complejidad.

### Herramientas
Las herramientas que hemos empleado a lo largo de todo el ciclo de vida del proyecto para elaborar las prácticas que hemos diseñado para implementar Integración Continua, han sido herramientas la mayoría especializadas para facilitar la labor en estos casos, pero cuidadosamente configuradas para poder extraer su máximo rendimiento. En nuestro caso, seleccionamos las más destacadas:
* __Travis CI__: Herramienta que utilizaremos para crear entornos a medida sobre los que ejecutar todas las pruebas diseñadas por el equipo de desarrollo y que será ejecutado automáticamente por cada _commit_ empleado a cualquier rama del proyecto, así como las peticiones de _merge_ entre ramas para comprobar si la integración entre ellas no genera errores o conflictos. El objetivo para esta herramienta es comprobar el funcionamiento de la aplicación y sus pruebas tras realizar cada aportación, desplegándola.
Podemos acceder a la documentación, y más información acerca de la herramienta desde el siguiente [enlace](https://docs.travis-ci.com/), con una completa guía acerca de su uso.
* __Codacy__: Herramienta especializada en controlar atributos para controlar la complejidad, legibilidad, importaciones sin utilizar, así como otros estándares de codificación para determinar la calidad del código. Será ejecutada automáticamente cuando se realicen operaciones de integración sobre la rama principal _master_ y la rama de desarrollo, _develop_. Su empleo resulta del intento por mantener unas buenas prácticas y reducir la complejidad del código desarrollado, fundamental para equipos tan grandes de trabajo como el que contamos.
Podemos acceder a la documentación, y más información acerca de la herramienta desde el siguiente [enlace](https://docs.codacy.com)
* __GitHub__ : Se trata del servidor de control de versiones sobre el que trabajaremos, y que, gracias al mismo, determinadas operaciones desencadenarán los procesos de integración continua que han sido implantados.
Podemos acceder a la documentación, y más información acerca de la herramienta desde el siguiente [enlace](https://docs.github.com/es)
* __Heroku__ : Se trata de un servidor de despliegue de aplicaciones, que hemos seleccionado por su flexibilidad. Lo incluimos en este proceso, porque en el proceso de construcción automatizado por Travis CI, en las ramas destinadas al despliegue, hemos realizado su integración para que, al realizar cambios en dichas ramas, el proceso de despliegue sea automatizado, por lo que consideramos que pertenece a esta mecánica.
Podemos acceder a la documentación, y más información acerca de la herramienta desde el siguiente [enlace](https://devcenter.heroku.com/categories/reference)

### Componentes que participan en el proceso
Diseñamos un proceso de integración continua con una arquitectura concreta, en el que intervienen varios componentes:
* __Entorno de desarrollo de cada individuo__ _Máquina virtual, WLS, Linux_
* __Servidor de control de versiones__ _GitHub_
* __Servidor de Integración Continua 1__ _Construcción – Travis CI_
* __Servidor de Integración Continua 2__ _Estilo – Codacy_
* __Servidor de despliegue__ _Heroku_
* __Ficheros de configuración o scripts de construcción__ – Serán determinantes para configurar de forma adecuada los entornos de construcción automatizados, para adecuarlos al entorno que deseamos probar.
* __Informe de calidad de código__ – Liberado por Codacy. Incluye las sugerencias y cambios que deben realizarse para estar de acuerdo con los estándares preconfigurados. Además, ofrece un panel de visualización con información con varios indicadores acerca de la calidad del código.
* __Informe resultado de ejecución de pruebas y entorno del proyecto__ – Liberado por Travis CI. Incluye la traza completa desde el arranque del servidor hasta el resultado de las pruebas, si han llegado a realizarse, así como el resultado del despliegue automatizado, si aplica.

### Procedimiento empleado
Con todas estas herramientas, el procedimiento diseñado cautelosamente y acordado por todos los grupos participantes en este proyecto, es:
1. El individuo realiza una operación de _commit_ sobre el repositorio de código, con el fin de incluir sus aportaciones al código almacenado en el repositorio.
2. El servidor de integración continua, Travis CI, tras haber procesado el fichero de configuración diseñado para preparar el entorno sobre el que se ejecutará, compilará de forma remota la aplicación, la iniciará, y correrá todas las pruebas. Tras ello, generará un informe que será remitido a los miembros del equipo de trabajo. Además, realizará el despliegue automatizado, si procede por la rama que se está tratando.
3. El servidor de integración continua de análisis de código, Codacy, realizará un análisis de la calidad del código, y generará un informe favorable o desfavorable al respecto.

### Respuesta a informes
Los miembros del equipo de desarrollo deberán atender al informe resultado de estos análisis, con el fin de dar respuesta a los mismos, y solucionar los problemas o conflictos que puedan ocasionar informes desfavorables, tanto a nivel de pruebas, como realizar las modificaciones relativas a estilos que sean oportunas. Tras realizar cambios, volverá a iniciarse el proceso de Integración Continua tras realizar un _commit_, por lo que retroalimentará la dinámica de trabajo del miembro del equipo de desarrollo.

### Factores de calidad destacados
Cuando analizamos términos relativos a la calidad del software que desarrollamos, desde nuestro equipo de trabajo hemos tenido en cuenta ciertas métricas y el resultado del análisis de los procesos de integración continua reflejados en informes que nos devuelven las herramientas que hemos utilizado. En particular, hemos tenido en cuenta algunos datos que nos ha aportado la aplicación Codacy. Los que destacamos, son:
* __Issues__. Se trata de una estadística que refleja la evolución del proyecto a lo largo de su ciclo de vida de desarrollo, y que se nos presenta en diferentes categorías, que presentamos a continuación, según el área sobre el que tienen impacto, y según su gravedad y tipología.
* Incidencias por categorías
		* Seguridad: Exponen vulnerabilidades por problemas de seguridad, o dependencias inseguras.
		* Malas prácticas: Exponen en el código malas prácticas que pueden inducir a errores.
		* Compatibilidad: Puede provocar problemas en otras versiones del o en casos de implementar aplicaciones multiplataforma, como es el caso.
		* Código no en uso: Código que no se utiliza en ningún momento y que no es útil.
		* Rendimiento: Código ineficiente que resta eficiencia a la ejecución.

 * Incidencias por gravedad
		* Informativa: No suelen revestir gravedad, pero se incentiva solucionarlas, como los errores de estilo de código.
		* Peligro: pueden revestir gravedad, y normalmente hacen referencia a infracciones de estándares de calidad o convenciones que pueden derivar en problemas más serios. Deben solucionarse, aunque su criticidad no es la más alta.
		* Error: Los más graves, pueden inducir a errores de todo tipo y que pueden causar tendencia a fallos, deficiencias de seguridad y compatibilidad. Deben solucionarse con urgencia y sin excepción.
Este factor, ha sido tenido ampliamente en cuenta por los miembros del equipo durante el periodo de desarrollo, y ha constituido el factor al que más relevancia se ha aportado por su importancia. La mayor parte de los miembros del equipo, han intentado no crear ninguna incidencia superior a la que se encontró previamente a trabajar en el área que le corresponda, asignándole urgencia mayor a los análisis con deficiencias graves que a los informativos, aunque por una cuestión de legibilidad y estilos, también se ha buscado perfeccionar la calidad y estilos del código.
* __Complejidad__. Se trata de una estadística que refleja la evolución del proyecto a lo largo de su ciclo de vida con respecto a la complejidad ciclomática. Este término hace referencia a establecer una medida para la complejidad lógica de un programa. Es ampliamente aceptada por su independencia con respecto al lenguaje de programación, y se basa en el conjunto de posibles caminos independientes que puede tener un programa informático en su ejecución.
En concreto, la herramienta Codacy, ofrece un extenso informe tras realizar su análisis, que puede ser consultado fichero por fichero, en el que se puede acceder a un registro con la complejidad calculada por cada uno de ellos, pudiendo definirse un valor por defecto sobre el que comparar para obtener su desviación, además de obtener un registro histórico con la evolución según han ido sucediéndose los cambios.
En nuestro grupo de trabajo, la complejidad ha sido utilizada como medida para averiguar si las soluciones o métodos desarrollados como solución a los problemas o propósitos que nos hemos propuesto por cada individuo cumplen con los estándares que se han propuesto, o si por lo contrario, podría mejorarse su desempeño analizando los métodos o partes del código fuente más conflictivas para implementar una modificación si fuese necesaria para reducir su complejidad.
* __Duplicación__. Se trata de una estadística que refleja la evolución del proyecto a lo largo de su ciclo de vida con respecto a la repetición de líneas de código en diferentes ficheros que podrían reaprovecharse, con el fin de simplificar los ficheros y de reducir la carga de trabajo cuando se deba realizar una modificación en el desarrollo o mantenimiento, para no modificarla en cada uno de los lugares en los que se encuentra esas líneas. 
En nuestro caso, la herramienta de análisis de calidad del código, Codacy, se ha encargado de buscar en todo el código fuente casos en los que se hayan producido estas duplicidades, y crea un informe por fichero en el que se puede localizar cada uno de esos casos para solventarlos, si aplica. Por otra parte, muestra una gráfica en el estado de este parámetro a lo largo del ciclo de vida del proyecto. 
Esa ha sido la prioridad por parte del equipo de desarrollo, que lo ha considerado como un factor con impacto reducido con respecto a otros con mayor relevancia, pero de cierta importancia, hemos tenido en cuenta sus indicaciones a la hora de reaprovechar código y no duplicarlo, por todas las ventajas que puede acarrear.
* __Cobertura de código__. Se trata de una estadística que refleja la evolución del proyecto a lo largo del ciclo de vida del proyecto con respecto a las líneas que han sido recorridas al ejecutar las pruebas embebidas en el sistema. Resulta de un parámetro de gran importancia para nosotros, ya que como desarrolladores pretendemos cubrir la mayor parte de casos posibles que puedan sucederse dentro del ámbito de la aplicación, para evitar posibles futuros errores, y monitorizar si puede derivarse una nueva excepción o errores debidos a la integración con nuevas funcionalidades o modificaciones de las mismas.
En nuestro caso, la herramienta de análisis de calidad del código, Codacy, se ha encargado de registrar en todo el código fuente las líneas que han sido recorridas durante la ejecución de las pruebas, y crea un informe por fichero en el que se puede localizar aquellas partes que no han sido probadas, con el fin de implementar pruebas para ellos, si aplica. Por otra parte, muestra una gráfica en el estado de este parámetro a lo largo del ciclo de vida del proyecto.
Este factor ha sido crucial para los miembros del equipo de desarrollo, ya que pretendemos implementar pruebas que abarquen la mayor parte de casos posibles en cada uno de los métodos de la aplicación, y han sido estudiados los análisis aportados por la herramienta Codacy como soporte para tenerlo en cuenta. Junto con las incidencias, ha sido el parámetro más tenido en cuenta durante el desarrollo para estudiar el estado del proyecto en todo momento.
* __Resultado del conjunto de pruebas realizadas por el servidor de integración y construcción continua__.En este caso, atendemos a un conjunto de factores aportados por el servidor que realiza la integración y construcción continua, que pueden indicarnos algunos aspectos que deben ser tenidos en cuenta por parte del equipo de desarrollo. 
Pese a no estar incluidos en un reporte de calidad que pueda ofrecer la herramienta que realiza esta labor, Travis CI, en su panel de administrador con los resultados por cada una de las ramas del proyecto, puede ofrecernos el resultado de realizar las pruebas en el entorno preconfigurado. 
A simple vista, que el resultado de las pruebas sea satisfactorio, o no, es un gran indicador para conocer si estas han sido mal diseñadas, el entorno diseñado no se encuentra preparado para ejecutarlas, o si en el caso más relevante, se ha producido un error de programación o de integración que debe hacer saltar las alarmas al equipo de desarrollo para darle solución al mismo, ya que pruebas que no pasen, puede ser indicativo de una incidencia interna que pueda lastrar o imposibilitar la experiencia de un usuario sobre el sistema. 
Por otra parte, podemos apreciar otro aspecto como es el número de pruebas, aunque este se encuentre condicionado al contexto, ya que preferimos un número más reducido, que abarque más, que un número exageradamente alto que no abarque la mayor parte de la aplicación y deje casos sin estudiar, y aumente el tiempo de ejecución de las pruebas.
Acerca de este punto, consideramos su importancia ya que indubitablemente muestra como el volumen de las pruebas aumenta la complejidad para ejecutar las pruebas haciéndolas contraproducentes o ineficientes para el contexto que se quiera trazar. La longitud de la ejecución debe ser indicativo de varios aspectos de la aplicación que debemos tener en cuenta.


___
# Gestión de liberaciones, despliegue y entregas

## LIBERACIONES Y ENTREGAS
Usando el modelo de un desarrollo continuo tal y como se ha explicado anteriormente, se va a definir la liberación como una versión completamente funcional del código, la cuál va a hacerse pública. Estas liberaciones se realizarán con una anterioridad de hasta 2 días como máximo antes de las entregas a realizar.
Para realizar versionado, debemos de tener en cuenta que la rama “develop” es la que se va a ir desarrollando el código de manera constante a lo largo del proceso de desarrollo, y justo cuando vaya a producirse la liberación, esta rama se juntará con la rama “master”, y se creará una nueva release asociada. 

Para ello, deberemos de dirigirnos a la zona de “Releases” y generar una nueva release pulsando sobre “Create a new release”.

![](https://i.postimg.cc/9z5ZFVVX/decide-inicio-edit-release.png)

Después se indicará la versión sobre el tag y la branch será “master” en todo momento, ya que así viene definido en muchos estándares impuestos de facto sobre software libre. Deberá de añadirse un título a la versión, así como una descripción que lo acompañe con las características de dicha versión.

![](https://i.postimg.cc/T2Z4WD31/decide-creacion-release.png)

Por cada entregable se irá aumentando una versión, empezando con la versión v1.0.0 y sumando progresivamente al primer número un número entero con respecto a la versión liberada anteriormente. Las versiones v0.X.X y vX.X.X (siendo la X cualquier número entero, superior a 0), se consideran versiones de prueba o versiones alpha para validar el correcto funcionamiento de la aplicación, así como la puesta a punto de esta misma. Además, podrá añadirse una descripción adicional que por ejemplo muestre el entregable al que pertenece siendo su versionado v.X.X.X-MX (siendo la X cualquier número entero, superior a 0).

Una vez se ha realizado la liberación, esta deberá de ser accesible para su uso de forma gratuita ante el público, siempre y cuando no incumpla la licencia que se ha propuesto. Esto además generará una entrega con el código comprimido en los formatos .zip y .gz, asociado junto a la versión correspondiente.

![](https://i.postimg.cc/wxtrvVHn/decide-fin-release.png)

Tras una serie de decisiones con nuestro equipo de ingerieros/desarrolladores software, hemos optado por elegir una licencia AGPLv3 de tipo GNU. Esta decisión ha sido tomada por los factores principalmente:
* Es licencia de uso público, que permite incorporar una licencia sin necesidad de abonar una cantidad para usar registrar/usar una licencia propietaria.
* Otorga la libertad de usar, estudiar, compartir (copiar) y modificar el software por parte de terceros, independientemente de su uso. Esto permite que tenga un posible mayor éxito con respecto alguna alternativa de software propietario.
Por otra parte, dado que actualmente somos estudiantes y estamos bajo la jurisdicción de la Universidad de Sevilla, en caso de percibir beneficios, la mitad de estos deberían de aportarse ante esta entidad, haciendo que nosotros no seamos beneficiarios directos de dichas ganancias. Por lo que vemos necesario aportar alguna cosa que beneficie a la sociedad en conjunto sin esperar beneficio ninguno, por lo que nos decantamos por su uso libre.
* Uso de copyleft, permitiendo que el desarrollo del software nunca se quede estancado y no progrese a lo largo del tiempo, obligando a aquellas entidades y/o personas que lo quieran distribuir a contribuir con dicha aplicación sobre gestión de encuestas. Además, se garantiza el reconocimiento perpetuo de los fundadores de dicha aplicación, siendo nuestro equipo de desarrolladores junto con el equipo que creó la base de decide como los autores de dicho producto.
* Uso de licencia heredada de la base de decide, permitiendo que no haga falta solicitar cambiar de licencia a los autores de dicha base de licencia AGPLv3. Además, esta licencia es similar a la licencia GPL (por no decir la que más se usa en el mundo del software libre), pero con un ligero cambio en una cláusula que obliga a distribuir el software si este se ejecuta para ofrecer servicios a través de una red.
* Exime a los desarrolladores de garantías y de responsabilidad.


## DESPLIEGUES
En cuanto al despliegue, se realizará de 3 formas distintas en función del uso que se vaya a usar:

### ENTORNO VIRTUAL DE PYTHON
Se usará principalmente para visualizar el funcionamiento del sistema web a desarrollar de manera que los desarrolladores puedan observar sus cambios sin necesidad de que esté subido en el cloud. Como prerrequisito es necesario que esté instalados los complementos/programas indicados en el “requirements.txt” y tener configurada la base de datos, así como el respectivo “local_settings.py” perfectamente configurado como se ha explicado previamente.
Para desplegarlo de manera local es necesario que se sigan los siguientes pasos:
1. Inicializar el entorno virtual de Python, una vez nos encontramos sobre la raíz (si no se encuentra en raíz usaremos “cd $” o “cd” para regresar a la raíz):
```bash
source python3EnvDec/bin/activate
```

2. Moverse a la ruta donde se ubica manage.py dentro del proyecto:
```bash
cd ./ruta/
```

3. Comprobar si hay nuevas migraciones:
```bash
python ./manage.py migrate
```

4. Migrar los nuevos cambios sobre la base de datos:
```bash
python ./manage.py makemigrations
```

5. Arrancar el servidor/desplegarlo finalmente:
```bash
python ./manage.py runserver 0:8000
```

### DOCKER
Su uso es similar con respecto al despliegue en local, con la diferencia que este podría ser exportado en un futuro ante servicios cloud como los que ofrecen Amazon Web Services o Google Cloud Platform como alternativa a Heroku.
Para realizar el despligue basta simplemente con situarnos sobre la ruta base de decide y usar los siguientes comandos:
```bash
# moverse a la carpeta de docker
cd docker

# crea la imagen de docker y la lanza
docker-compose up -d

# para el contenedor
docker-compose down

# crear un administrador
docker exec -ti decide_web python ./manage.py createsuperuser

# permite acceder a la consola de django
docker exec -ti decide_web python ./manage.py shell
```

### HEROKU
Se usará integración continua sobre Heroku y Travis para realizar despliegues en la nube, haciéndose de manera automática sobre la rama master. Para ello, se modificará el fichero de .travis.yml añadiéndole el siguiente código:

```
deploy:
  provider: heroku
  app: decide-part-andarax
  strategy: git
  api_key:
    secure: yVVuB1raxq+byYvYRCC8N0panwBjuohIk8HKP2sMRIuJpDiLE8W1PgqZMRgktesoTHEfE57qb8m1DjqH3CQ33mQ6uVXuzIZjjCoSXnGWXNjfaqnztGEdxH0Ml49L99GtxZ2hHK5z2+d9xsbuHqJ7H0ZJ/jLDaArfWmNbS/uIjZ7dMvKaWsYcVr8i/3MziXLyM3N5gs9Qqt+4KNsRFrYiOejxgpvEdOmbVkTrtgI7I91fCrCO1vCsSh06l0PLa5wGrT6hMeV69SiwEin3Jm5+GsGGyIzq2jDi8nq5F/+3pw3dggxdPWqr5R+YbPyTi9cFvv+4x74M4gujpWYMU2dnvy9OY8uI/t02CwWJhmKAxldEWjvHtCv1kdPoppaI5McpiwmqSJ96nEiyy2SZhEjY849bvCv6jgzY30nDrYiOnoNbKph/a3PJdp5LPGrZHu4taLUMCDhrdMCiTF4r1V/2FRNeAInU+3Gm6e8OIbRY4/04L+NjKBQDnLCS4eoJeXlfBqemqwPUNwOE6EhsHQ+pC0P3XASHYtiEpuBwDw2NqhynNE7FBO5O7BHr4UdzvrRdH5BTBkeJVv3QUsODKGlX5iWgzeWCBT7I0Hygj7ia2gESG+Iz+5flTGS03nWTTxywHADe7QY4Y2cMNO73lmO8gYaV4WYNr1QER+dQOz/nJGo=
  on:
    branch: master
```

___
# Ejercicio de propuesta de cambio
Dado que hemos integrado la funcionalidad de crear preguntas de tipo SI/NO y crear opciones ordenadas, sería conveniente que no se pueden añadir opciones ordenadas si la pregunta es de tipo SI/NO. Para ello, es necesario realizar un cambio sobre el menú de administración de Django de nuestra aplicación. Para ello vamos a llevar a cabo los siguientes pasos:
1. Crear 3 incidencias en GitHub Projects y asignarlas a los correspondientes miembros que vayan a desempeñarla. Habrá una incidencia que se corresponderá a la parte de desarrollo que se podrá llamar “Desarrollo de propuesta de cambio”, otra en la que se realicen los test pertinentes a la nueva funcionalidad llamada “Tests de propuesta de cambio” y por último una que sea la relacionada con el despligue llamada “Despliegue de propuesta de cambio”. Normalmente, las asignaciones se suelen desarrollar en parejas, usando la herramienta de Visual Studio Code llamada “Live Share”, excepto en tareas concretas como pueden ser los despliegues en el cloud. Las tareas deberán de indicarse si están pendientes por hacer, en desarrollo o terminadas mediante el tablero Kanban de GitHub Projects.
2. Crear una rama que identifique a nuestro subgrupo y muestre que se va a realizar la propuesta de cambio, para ello sugerimos que se llame “voting-prop-de-cambio”.
3. Realizar clone del repositorio con la rama asignada para realizar el desarrollo propuesto para los integrantes asignados. Esto se realizará tomando el siguiente comando:
```
git clone --branch voting-prop-de-cambio https://github.com/decide-part-andarax-3/decide.git
```
Deberán pasar la incidencia “Desarrollo de propuesta de cambio” a la columna “In progress”.

4. Realizar el desarrollo de la propuesta de cambio, y subir dichos cambios con:
```
# se añade en local
git commit -am "Desarrollo de propuesta de cambio terminado"

# se añade los cambios a la rama
git push 
```
5. Las herramientas de integración continua analizarán el código fuente en busca de incidencias nuevas, y además, se encargarán de ejecutar las pruebas en un servidor automatizado que incluyan los cambios, para analizar, si estos cambios alteran el funcionamiento esperado de la aplicación. En caso de que no reporten ningún error, o estos sean subsanados si llegan a aparecer, podemos continuar con el proceso.
6. Mover la incidencia “Desarrollo de propuesta de cambio” a la columna “Done” cuando el desarrollo ya esté finalizado y proseguir con los demás pasos.
7. Exactamente igual que en el paso 3) pero esta vez lo realizan las personas asignadas a “Tests de propuesta de cambio”.
8. Realizar los tests de la propuesta de cambio, y subir dichos cambios con:
```
# se añade en local
git commit -am "Tests de propuesta de cambio terminados"

# se añade los cambios a la rama
git push
```
9. Las herramientas de integración continua analizarán el código fuente en busca de incidencias nuevas, y además, se encargarán de ejecutar las pruebas en un servidor automatizado que incluyan las nuevas pruebas, para analizar, si estas reportan que la funcionalidad de la propuesta de cambio funciona correctamente. En caso de que no reporten ningún error, o estos sean subsanados si llegan a aparecer, podemos continuar con el proceso.
10. Mover la incidencia “Tests de propuesta de cambio” a la columna “Done” cuando las pruebas ya estén finalizadas y proseguir con los demás pasos.
11. Una vez comprobado este nuevo incremento y sus pruebas, y cerradas las incidencias creadas para satisfacer el incremento, será el momento de realizar una propuesta de fusión de rama con la rama de desarrollo o principal del proyecto. Esta solicitud, será cumplimentada de manera adecuada incluyendo los detalles del incremento incluyendo los autores, descripción del cambio, una etiqueta que lo describa y todos los detalles que puedan ser relevantes. Además, un miembro del equipo independiente al proceso de desarrollo, será asignado como supervisor de los cambios realizados.
12. Una vez creada la solicitud los mecanismos de integración continua realizarán un examen de todas las implementaciones realizadas, ofreciendo información relevante que asegure la corrección de las mismas. En caso de obtener un resultado desfavorable, deberán corregirse las deficiencias detectadas. En caso de obtener un caso positivo, y obtener una valoración positiva del individuo revisor, puede procederse con la operación de fusión.
13. Una vez realizada esta operación, sobre la rama principal del proyecto, se ejecutarán de nuevo los mecanismos de integración continua, que de forma automatizada, desplegarán de forma autónoma la aplicación incluyendo la solicitud de cambio.

___

# Conclusiones y trabajo futuro
En esta asignatura se nos ha dado la oportunidad de trabajar con un proyecto ya construido. Creemos que de cara al futuro se trata de una cuestión bastante útil, ya que la mayoría de las empresas en las que puede que trabajemos, es muy posible que tengan proyecto formados y se nos asignen a ellos. La rápida adaptación a código escrito por otras personas es un factor clave en el mundo de la informática; siempre vamos a ver código de los que no seamos propietarios, pero requiere que seamos capaces de identificar la forma de programar de nuestros compañeros. Por otro lado, la opción de integrarnos con otros proyectos otorga más realidad a esta parte de la asignatura, aspirando a ser a un proyecto todavía mayor. Cabe también decir, que las prácticas han sido de gran ayuda en la realización del proyecto, sobre todo en cuánto a trabajar con el entorno y en temas como el despliegue de la aplicación. Si se pudiera señalar algún inconveniente, este sería la gran cantidad de horas que hay que invertir en el proyecto, remarcando también el esfuerzo que hay que ejercer para pensar una mejora qué hacer en la aplicación o el número de pruebas para cubrir la funcionalidad de la aplicación; aunque, siendo esto último, algo más positivo, puesto que ya se nos dan algunas indicaciones al respecto, tal y como a continuación nos toca a nosotros dejar algunas sugerencias de mejoras para el próximo año con respecto a nuestro módulo en el proyecto.
Mejoras que proponemos para 2021-2022:

* Reanudar votaciones. Después de parar una votación, poder volverla a empezar y que se pueda seguir votando (ahora mismo, entendemos que no se puede). Pensamos que puede haber una equivocación a la hora de cerrar una votación, o algún inconveniente o interés que puede requerir de cerrar una votación también. Ejemplo: Se quiere abrir 4 días la votación, sin embargo, sería de miércoles a lunes y al ser sábado y domingo no laborales, se necesita cerrar la votación para continuarla el próximo lunes. Por lo tanto, reabrir una votación puede ser bastante útil.

* Votaciones con múltiples preguntas. A la hora de crear una votación, se debería de dejar seleccionar más de una votación. Esta funcionalidad creemos que es bastante útil a simple vista, poder responder a más de una pregunta en una votación.

* Crear votaciones automáticas a partir de una pregunta. Es decir, se crea una pregunta, y en la misma pregunta, que aparezca un botón que cree una votación con unos parámetros por defecto a partir de ella. Algunas veces puede resultar engorroso crear votaciones que realmente no requieren mucha configuración porque lo importante es la pregunta y las respuestas a esa pregunta.
