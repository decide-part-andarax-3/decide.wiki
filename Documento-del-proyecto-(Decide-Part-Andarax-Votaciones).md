https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto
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
> Cabe mencionar que este incremento se encuentra implementado en el módulo de votaciones, por lo que solamente es gestionado y administrado desde el panel de administración de Django. Para que este incremento se vea reflejado en todas las áreas de la aplicación el resto de módulos tendrían que trabajar para implementarla.
>
> Además de implementar la definición en el modelo, este incremento ha supuesto modificar las pruebas relativas al módulo de votaciones.

>El tercer incremento ha sido añadir una URL configurable/personalizable a una votación. Esto se ha realizado añadiendo un campo a la hora de crear o actualizar una votación. Para acceder a la URL personalizada se tendrá que acceder desde booth/url/link, siendo "link" el campo a rellenado. 
>
>En adición, este incremento ha supuesto modificar las pruebas relativas al módulo de votaciones.

>Por último, se ha almacenado y comprimido el resultado de los votos en un archivo .tar; en dicho comprimido encontramos una carpeta llamada "voting" que contiene los resultados de cada votación por separado en un fichero .txt. Se podrá comprobar que se ha seguido una estructura clara y concisa para la visualización de los votos. Este comprimido se creará en el directorio "/voting".

Con estos incrementos funcionales se pretende agregar valor, además de funcionalidades adicionales para la creación de votaciones, ya que se agregan varios elementos nuevos a las votaciones y su configuración para que las votaciones sean más personalizables y den una mayor información a los usuarios y al administrador.

El desarrollo viene acompañado de pruebas para verificar el correcto funcionamiento de la nueva funcionalidad. Así mismo, el proyecto está integrado con [Travis CI](https://travis-ci.com/github/decide-part-andarax/decide) y [Codacy](https://app.codacy.com/gh/decide-part-andarax/decide/dashboard) para automatizar la ejecución de pruebas de la aplicación y mejorar la calidad del código respectivamente.

Para disponer de un código  conciso y con una probabilidad de errores baja, se ha utilizado la metodología _Pair Programming_, de forma que, en grupos formados por dos personas del equipo, hemos desarrollado el código. La forma de trabajar por las parejas ha sido ir turnando pantalla compartida en una sesión mediante la herramienta Live Share de Visual Studio Code (para compartir código simultáneamente), siendo un miembro de la pareja quién hacía los commits en algunas sesiones y en otras el otro miembro, pero siendo la carga de trabajo la misma, y por lo tanto, en un principio el esfuerzo se computará igual para los miembros de la pareja. De esta forma, el código escrito queda supervisado y estructurado por una segunda opinión. Las parejas formadas por el módulo de votaciones son las que siguen:
* Daniel Arellano Martínez y José Manuel Sánchez Ruiz
* Eduardo Miguel Botía Domingo y Juan Noguerol Tirado
* Alejandro Sánchez Saavedra y Javier Vázquez Zambrano

## Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |
[Arellano Martínez, Daniel] | 30 | [XX][commits danaremar] | YY | 12 | [9][issues danaremar] | Descripción breve
[Botía Domingo, Eduardo Miguel] | 26,5 | [14][commits edubotdom]| 347 | 4 | [5](https://github.com/decide-part-andarax/decide/issues?q=assignee%3Aedubotdom) | Posibilidad para crear votaciones ordenadas
[Noguerol Tirado, Juan] | HH | [11][commits juanogtir] | 240 | 7 | [5][issues juanogtir] | Supervisar la creación de votaciones ordenadas y validaciones
[Sánchez Ruiz, José Manuel] | HH | [XX][commits jossanrui5]| YY | ZZ | [II][issues jossanrui5] | Descripción breve
[Sánchez Saavedra, Alejandro] | HH | [20][commits alesansaa]| 400 | 5 | [II][issues alesansaa] |  URL personalizable y supervisión de almacenamiento y compresión de votos
[Vázquez Zambrano, Javier] | 31 | [20][commits javvazzam]| 400 | 5 | [5][issues javvazzam] | Almacenamiento y compresión de votos y supervisión de URL personalizable
**TOTAL** | tHH  | tXX | tYY | tZZ | [tII][issues equipo] | Descripción breve

[Arellano Martínez, Daniel]:https://github.com/danaremar
[Botía Domingo, Eduardo Miguel]:https://github.com/edubotdom
[Noguerol Tirado, Juan]:https://github.com/juanogtir
[Sánchez Ruiz, José Manuel]:https://github.com/jossanrui5
[Sánchez Saavedra, Alejandro]:https://github.com/alesansaa
[Vázquez Zambrano, Javier]:https://github.com/javvazzam

[commits danaremar]:https://github.com/decide-part-andarax/decide/commits/develop?author=danaremar
[commits edubotdom]:https://github.com/decide-part-andarax/decide/commits/develop?author=edubotdom
[commits juanogtir]:https://github.com/decide-part-andarax/decide/commits/develop?author=juanogtir
[commits jossanrui5]:https://github.com/decide-part-andarax/decide/commits/develop?author=jossanrui5
[commits alesansaa]:https://github.com/decide-part-andarax/decide/commits/develop?author=alesansaa
[commits javvazzam]:https://github.com/decide-part-andarax/decide/commits/develop?author=javvazzam

[issues danaremar]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+assignee%3Adanaremar
[issues edubotdom]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+assignee%3Aedubotdom
[issues juanogtir]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+assignee%3Ajuanogtir
[issues jossanrui5]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+assignee%3Ajossanrui5
[issues alesansaa]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+assignee%3Aalesansaa
[issues javvazzam]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+assignee%3Ajavvazzam
[issues equipo]:https://github.com/decide-part-andarax/decide/issues?q=is%3Aissue+project%3Adecide-part-andarax%2Fdecide%2F4+

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto
### Evidencias de LoC


## Integración con otros equipos
En el módulo de votaciones nos hemos integrado con los siguientes módulos:
* [Decide-Part-Andarax-Autenticación](https://github.com/decide-part-andarax/decide/wiki/Portada-(Decide-Part-Andarax-Autenticación))
* [Decide-Part-Andarax-Postprocesado](https://github.com/decide-part-andarax/decide/wiki/Portada-(Decide-Part-Andarax-Post-Procesado))

Esta integración resulta en la compartición de un repositorio común, usando técnicas de gestión del código fuente que se explicarán más adelante. Esta integración fue previamente acordada para trabajar en conjunto y tener relación con los módulos más relacionados con el nuestro de votación. Debido a las nulas posibilidades de reuniones presenciales, se han llevado a cabo conferencias entre varios miembros de cada módulo para llegar a los acuerdos necesarios para la integración, como las tecnologías a usar para la comunicación y la forma de gestionar el repositorio común.
___
# Descripción del sistema

se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 
___
# Visión global del proceso de desarrollo

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. 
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

Para la descarga del proyecto desde el repositorio de GitHub, debemos ejecutar el comando `git clone https://github.com/decide-part-andarax/decide.git`. Se recomienda crear el entorno virtual en la misma ruta donde se clone el repositorio.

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
Para desplegar decide, ejecutaremos el comando `docker compose-up` en el directorio [docker](https://github.com/decide-part-andarax/decide/tree/master/docker), donde se encuentra el Dockerfile necesario para construir el contenedor.

### Entorno de máquinas virtuales
Para ejecutar la aplicación en una máquina virtual, en la carpeta [vagrant](https://github.com/decide-part-andarax/decide/tree/master/vagrant) tenemos el archivo VagrantFile que creará dicha máquina.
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

* Gestión de incidencias internas:

Para que se trate de una incidencia interna, el fallo, error, o bug encontrado debe afectar solo y exclusivamente al módulo de votaciones dentro del proyecto de decide. El proceso seguido para cualquier incidencia interna se describe a continuación:

1.	La persona que está trabajando en el proyecto reportará una incidencia cuando se encuentre con alguna incapacidad del sistema para realizar una función, algo que provoca un fallo o bug, o algún error relacionado con el estado interno del sistema. Una vez localizado y detectado el problema y estando seguro de qué es lo que está ocurriendo, se creará una issue en GitHub dentro de nuestro proyecto (en nuestro caso decide-part-andarax-votaciones) con el estado To Do y el tipo de problema obtenido, indicándolo así en la configuración de esta en Labels (por ejemplo, bug). En el caso de que algún commit esté involucrado tendrá que indicarlo. Dicha issue tendrá que contener en el cuerpo:

	* Error encontrado y traza del error
	* Pasos seguidos para encontrar el error
	* Motivo del error, y que se busca para dar el problema como solucionado

2.	Una vez emitida la issue, se le asignará a un miembro del equipo en concreto que se encargará de resolverla, y la issue pasará a estado In Progress. Este miembro tiene la tarea de reproducir y diagnosticar el problema para confirmarlo, y por último arreglarlo; y en el caso de que requiera algún cambio en el proyecto, actualizarlo. En el caso de que algún commit esté involucrado tendrá que indicarlo. Posteriormente responderá a la issue anterior con la siguiente información:

	* Diagnóstico del problema
	* Cambios realizados para solucionar el problema
	* Una muestra de que el problema ha dejado de persistir si se considera oportuno.

3.	La persona encargada de emitir la issue será la misma que verificará que la incidencia se ha resuelto correctamente. Una vez hecho esto, dejará el estado de la issue a Done y la cerrará.
En nuestro caso, no se ha dado ninguna incidencia interna, por lo tanto, no podemos reflejar que se han seguido estos pasos; sin embargo, en el caso de que surgiera una incidencia este sería el procedimiento seguido por el equipo.

* Gestión de incidencias externas

El proceso seguido para las incidencias externas será compartido por los dos módulos independientes al nuestro (módulo de autenticación y postprocesado), el cuál se describe a continuación:

1.	La persona que está trabajando en el proyecto reportará una incidencia cuando se encuentre con alguna incapacidad del sistema para realizar una función, algo que provoca un fallo o bug, o algún error relacionado con el estado interno del sistema. Una vez localizado y detectado el problema y estando seguro de qué es lo que está ocurriendo, se creará una issue en el repositorio común de GitHub (decide-part-andarax) con el tipo de problema obtenido, indicándolo así en la configuración de esta en Labels (por ejemplo, bug). En el caso de que algún commit esté involucrado tendrá que indicarlo. Dicha ‘issue’ tendrá que contener en el cuerpo:

	* Error encontrado y traza del error
	* Pasos seguidos para encontrar el error
	* Motivo del error, y que se busca para dar el problema como solucionado

2.	Una vez emitida la issue, se le asignará a un miembro en concreto que se encargará de resolverla. Este miembro tiene la tarea de reproducir y diagnosticar el problema para confirmarlo, y por último arreglarlo; y en el caso de que requiera algún cambio en el proyecto, actualizarlo. En el caso de que algún commit esté involucrado tendrá que indicarlo. Posteriormente responderá a la issue anterior con la siguiente información:

	* Diagnóstico del problema
	* Cambios realizados para solucionar el problema
	* Una muestra de que el problema ha dejado de persistir si se considera oportuno.

3.	La persona encargada de emitir la issue será la misma que verificará que la incidencia se ha resuelto y finalmente la cerrará.

En el siguiente enlace se refleja el proceso aquí descrito para la gestión de incidencias externas. En este caso se encontró un fallo a la hora de acceder a la visualización del recuento de votos de una votación con más de un voto. Puesto que se accede a través del módulo de booth, no se trata de un problema de nuestro módulo, así que nos encontramos con una incidencia externa que afecta a todo el proyecto de decide. Al parecer otro módulo ya consiguió dar con el problema y su solución; y puesto que no requirió hacer ningún cambio en el proyecto, simplemente indicó que es lo que estaba fallando realmente y cómo se resolvía dicho problema. Había un fallo de autentificación, y lo único que había que hacer era salir y acceder de nuevo a la sesión de administrador para poder visualizar correctamente el recuento de votos. Cómo se comprobó que esto era cierto, se dio por resuelta la incidencia y se cerró la issue.
___
# Gestión del código fuente
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Guía de cómo y cuándo hacer _commits_: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías. 
* _Usage model_ del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?
___
# Gestión de la construcción e integración continua
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto. 


___
# Gestión de liberaciones, despliegue y entregas
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones
* Licencia de software
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables
___
# Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 
___

# Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega