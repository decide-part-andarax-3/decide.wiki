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

Nuestro proyecto consiste en mejorar el sistema de Decide proporcionado por la asignatura (https://github.com/EGCETSII/decide) a través de incrementos funcionales en el módulo de autenticación. Además, como veremos en la sección “Integración con otros equipos”, el proyecto contendrá mejoras en los módulos de voting y post-procesado. 

Empezaremos describiendo el proyecto base del que partimos, es decir, Decide. En él, tenemos una plataforma de votos, por la cual un conjunto de usuarios registrados es capaz de participar en distintas votaciones, siempre que se encuentren registrados en el censo adecuado. Todo esto es capaz de gestionarlo el usuario registrado como admin en el sistema.

A continuación, haremos una pequeña descripción de nuestros incrementos y en qué consisten:

-	_Formulario de registro para nuevos usuarios_: Los nuevos usuarios tendrán la oportunidad de registrarse en el sistema por ellos mismos, sin necesidad de acudir al admin del sistema. Además, se han añadido atributos extras al modelo de usuario para poder obtener más datos de ellos (teléfono, si desea doble autenticación, etc), necesarios para siguientes incrementos.

-	_Autenticación mediante GitHub_: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta de GitHub, sin necesidad de estar registrados en el sistema.


-	_Autenticación mediante correo electrónico_: Los usuarios tendrán la posibilidad de hacer login mediante un enlace enviado a su correo electrónico, sin necesidad de introducir su nombre de usuario ni contraseña.

-	_Autenticación mediante Facebook_: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta en la red social de Facebook, sin necesidad de estar registrados en el sistema.

-	_Autenticación mediante Google_: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta en Google, sin necesidad de estar registrados en el sistema.

-	_Autenticación de dos factores_: Los usuarios tendrán la posibilidad de acceder al sistema mediante un código QR, siempre y cuando previamente en el registro de usuarios se haya especificado.  

Nuestro objetivo con estos incrementos es crear una plataforma mucho más robusta en cuanto al tema de autenticación, es decir, poder ofrecer al usuario muchas más posibilidades a la hora de poder participar en la aplicación.

A parte de la implementación, nuestro grupo se ha encargado de realizar las pruebas correspondientes a cada incremento. Estas pruebas son de distintos tipos: unitarias, de modelo, de API y de vistas. Estas últimas están implementadas mediante la herramienta Selenium, para poder simular el comportamiento del usuario en la interfaz gráfica de nuestra versión de la aplicación. 

Hemos usado además otras herramientas, como se detallará en más detalle más adelante en este mismo documento, para la integración continua con otros equipos (Travis CI) y el análisis de la calidad del código (Codacy CI). Estas herramientas además están preparadas para analizar automáticamente cada push hecho a nuestro repositorio, sea de la rama que sea. Así los miembros de los equipos son capaces de identificar si sus cambios pueden unirse a la rama principal del proyecto, sin temor a cometer algún fallo no identificado anteriormente. Se han usado las propias herramientas de GitHub, como es la creación de Issues, para crear un tablero Kanban y ser capaces de organizar cada miembro del grupo sus tareas asignadas, además de gestionar las incidencias mediante estas mismas Issues.

Respecto a los equipos con los que nos hemos integrado, ellos detallarán sus incrementos en sus respectivos documentos, pero todos ellos tienen que ver con sus módulos elegidos, persiguiendo el mismo objetivo que nosotros, mejorar la aplicación de Decide ya existente y mejorar la experiencia de los usuarios al utilizarla.

Detallaremos a continuación en los siguientes apartados aún más a fondo la forma en la que el equipo se ha compenetrado él mismo y con el resto de los equipos elegidos.
 

### Indicadores del proyecto

En nuestro equipo nos hemos organizado en parejas para poder llevar a cabo la práctica de "Programación en Pareja" y con la idea de poder reducir así el número de posibles errores cometidos. Las parejas establecidas han sido:

- Antonio Suárez Bono y Javier Navarro Pliego.
- Jesús Gámez Larrad y Julián Gómez Rodríguez.
- Pablo Rodríguez Garrido y Julia Soult Toscano.

Para cumplir con las normas del proyecto, cada pareja ha implementado dos incrementos. La forma de trabajar ha sido ir turnando pantalla compartida y una sesión mediante la herramienta Live Share de Visual Studio Code (para compartir código simultáneamente), siendo un miembro de la pareja quién hacía los commits en algunas sesiones y en otras el otro miembro, pero siendo la carga de trabajo la misma, y por lo tanto el esfuerzo se computará igual para los mismos miembros de la pareja. 

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Gámez Larrad, Jesús](https://github.com/jesgamlar) | HH | XX | YY | ZZ | II | Autenticación mediante Facebook y Autenticación mediante Google. 
[Gómez Rodríguez, Julián](https://github.com/JulianGR) | HH | XX | YY | ZZ | II | Autenticación mediante Facebook y Autenticación mediante Google. 
[Navarro Pliego, Javier](https://github.com/javnavpli) | HH | XX | YY | ZZ | II | Autenticación mediante correo electrónico y Autenticación de dos factores 
[Suárez Bono, Antonio](https://github.com/antsuabon) | 67 | 21 | 381 | 14 | 9 | Autenticación mediante correo electrónico y Autenticación de dos factores
[Rodríguez Garrido, Pablo](https://github.com/PabloRodriguezGarrido11) | 66 | 28 | 331 | 9 | 8 | Formulario de registro para nuevos usuarios y Autenticación mediante GitHub.
[Soult Toscano, Julia](https://github.com/julsoutos) | 66 | 35 | 331 | 9 | 11 | Formulario de registro para nuevos usuarios y Autenticación mediante GitHub.
**TOTAL** | tHH  | tXX | tYY | tZZ | tII 

Para comprobar los commits (de forma detallada) e issues de cada miembro, podemos acceder a estos enlaces:
* [Commits Jesús Gámez Larrad](https://github.com/decide-part-andarax-2/decide/commits/develop?author=jesgamlar)
* [Issues Jesús Gámez Larrad](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+assignee%3Ajesgamlar)
* [Commits Julián Gómez Rodríguez](https://github.com/decide-part-andarax-2/decide/commits/develop?author=JulianGR)
* [Issues Julián Gómez Rodríguez ](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+assignee%3AJulianGR)
* [Commits Javier Navarro Pliego](https://github.com/decide-part-andarax-2/decide/commits/develop?author=javnavpli)
* [Issues Javier Navarro Pliego](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+assignee%3Ajavnavpli) 
* [Commits Antonio Suárez Bono](https://github.com/decide-part-andarax-2/decide/commits/develop?author=antsuabon)
* [Issues Antonio Suárez Bono](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+assignee%3Aantsuabon)
* [Commits Pablo Rodríguez Garrido](https://github.com/decide-part-andarax-2/decide/commits/develop?author=PabloRodriguezGarrido11)
* [Issues Pablo Rodríguez Garrido](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+assignee%3APabloRodriguezGarrido11)
* [Commits Julia Soult Toscano](https://github.com/decide-part-andarax-2/decide/commits/develop?author=julsoutos)
* [Issues Julia Soult Toscano](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+assignee%3Ajulsoutos)

Para contabilizar los commits y las líneas de código exactas se han utilizado los siguientes comandos en consola:
```
git shortlog -s -n --all : Para contar los commits por usuario.
git ls-files -z | xargs -0n1 git blame -w | perl -n -e '/^.*\((.*?)\s*[\d]{4}/; print $1,"\n"' | sort -f | uniq -c | sort -n : Para contar las líneas de código por usuario.
```

El resto de indicadores (horas, pruebas e issues) se han contabilizado de forma manual.

A la vista de los resultados de la tabla anterior, cabe comentar que como hay parejas que han trabajado de forma simultánea (Pablo y Julia), el número de pruebas y líneas de código se han sumado las de ambos y luego dividido entre dos, porque se han elaborado conjuntamente. Otras parejas han trabajado de forma equitativa pero no simultánea y por tanto cada uno tiene sus propios datos.


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Hemos decidido integrarnos con los siguientes equipos:  

* [Decide-Part-Andarax-Votaciones](https://github.com/decide-part-andarax/decide/wiki/Portada-(Decide-Part-Andarax-Votaciones))
* [Decide-Part-Andarax-Postprocesado](https://github.com/decide-part-andarax/decide/wiki/Portada-(Decide-Part-Andarax-Post-Procesado))

Esta integración se ha dado por la relación ya establecida anteriormente entra la mayoría de los miembros de los equipos, y previa experiencia trabajando en cursos pasados. Debido a la situación de pandemia y educación de forma online en la que nos encontramos, toda relación se ha establecido de manera telemática (reuniones mediante Discord, conversaciones mediante un grupo de Whatsapp común, etc). 

En una de las reuniones iniciales se estableció la forma de trabajar juntos: se ha creado una organización común para los tres equipos en Github, se han creado proyectos diferentes para cada equipo, para gestionar así las issues correspondientes solo a su equipo. Respecto al código, se ha creado una rama develop común a todos los equipos, donde se unirán cada incremento junto a sus pruebas que se encotrarán en distintas ramas. Una vez el develop se compruebe que funciona correctamente, se unirán los cambios definitivos a la rama master.


### Descripción del sistema (1.500 palabras aproximadamente)
En este apartado se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas.

* **Autenticación por correo electrónico**: Este componente se ha diseñado para un usuario que tenga configurado previamente su dirección de correo electrónico. En funcionamiento general del componente se puede resumir en 2 partes. En la primera parte, un formulario en cabina de votación que permita enviar el correo electrónico al usuario (para ello el servidor almacena una clave secreta otp que es válida durante una hora y envía el correo electrónico al usuario con el enlace). La segunda parte consiste en un enlace que redirige al usuario a la vista de votación concediéndole la sesión de usuario. Para el envío de correos electrónicos, se ha utilizado las funciones de correo del framework de django. Además, ha sido necesario configurar una cuenta de Google de prueba (permitiendo conexiones no seguras) como servidor SMTP. Para la generación de claves otp se ha utilizado la librería de pyotp.
Para el deseño de este componente ha sido necesario realizar también cambios en la cabina de votación, puesto que entre los grupos con los que se colabora no hay ningún grupo que se haga cargo de la cabina de votación. Por tanto, el grupo ha asumido que para hacer completamente funcional el componente era necesario modificar la plantilla de autenticación en lo que respecta al inicio de sesión.

* **Formulario de registro de usuarios**: Este componente ha sido diseñado para aquellas personas que no estuvieran registradas previamente en el sistema, para poder facilitarles la creación de un usuario en la aplicación sin necesidad de acudir al usuario admin del sistema. Se ha creado una vista de inicio, la cual ha sustituido a la que traía el proyecto de base. En esta vista inicial el usuario puede acceder al enlace para registrarse, observando así una serie de campos de formulario, generados a partir del modelo básico de User de Django y un modelo Extra, creado por nosotros y enlazado a User, para poder añadir así atributos nuevos a usuario (como el teléfono). Este formulario se ha generado con el framework de Django y las validaciones de Extra han sido creadas a mano. El formulario comprueba que en el campo teléfono solo haya 9 dígitos, y no cualquier otro caracter. Una vez el usuario se registra y si no ha tenido errores, se accede a una vista de inicio de sesión donde la aplicación lo saluda por su nombre de usuario, para que se compruebe que todo ha ido correctamente. En la vista inicial de la que hablábamos anteriormente, también hay un enlace de Login, para usuarios ya existentes, generado con Django, una vez se inicia sesión ahí se accede a la misma página de saludo al usuario que antes accedíamos con el registro. Esto se ha hecho para un posible mejora futura de esa vista de saludo, pudiendo añadir en un futuro las votings en las que puede votar dicho usuario.

* **Autenticación de dos factores**:Esta funcionalidad se ha diseñado para que un usuario pueda añadir seguridad a su cuenta mediante un código otp por tiempo, y esto lo decidirá en el formulario de registro. Como añadido a la funcionalidad del Formulario de registro, en el servidor se creará un código secreto base 32, el cual será convertido a una URI y mostrada al usuario como QR gracias a la librería [django-qr-code](https://github.com/dprog-philippe-docourt/django-qr-code). La Contraseña única basada en tiempo (TOTP) será revelada en cliente gracias a alguna aplicación móvil dedicada a esta función, como Google Authenticator, tratándose de una contraseña de seis dígitos que cambiará cada treinta segundos. Si el usuario rellena el campo del código en el formulario del registro, se comprueba en servidor que es válida para el código secreto en ese mismo instante de tiempo. En ese caso, se almacena en la base de datos el usuario y un objeto Extra en el que se guarda la base secreta, quedando asociada a ese usuario, y procede a logearse. Para logearse, el usuario dispondrá de dos formularios cuando intenta acceder a la cabina de votación, uno para usuarios que tengan asociado el código secreto y otro para los que no. Cada uno debe acceder con sus credenciales desde el que le corresponda, si no, se le mostrará el código 400 Bad Request. Los que accedan desde la ventana de 2fa deberán rellenar el campo del código totp con el código que se le genere en cliente en ese instante de tiempo. Si el sistema verifica que es correcta, se procede al Login de usuario. Todas las funcionalidades nombradas han sido implementadas gracias a la librería [PyOTP](https://github.com/pyauth/pyotp).



A continuación, se enumeran explícitamente cuáles han sido los cambios que se han desarrollado para el proyecto:
1. Formulario de registro de usuarios.
2. Autenticación por GitHub.
3. Autenticación por correo electrónico.
4. Autenticación de dos factores.
5. Autenticación por Google.
6. Autenticación por Facebook.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. 

### Entorno de desarrollo (800 palabras aproximadamente)
A continuación, se explica cuál es el entorno de desarrollo que se ha usado, indicando las versiones y que pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados. 

El equipo ha acordado una configuración sobre un entorno de Ubuntu 20.04. Sobre el cuál se ha realizado el desarrollo y las pruebas.

#### Instalación del entorno de Decide
En primer lúgar, es necesario trae a nuestro equipo la aplicación Decide utilizando la intrucción git clone sobre el repositorio.
Una vez tengamos la aplicación descargada, se creará un entorno virtual de Python, para que las dependencias utilizadas en el proyecto no entren en conflicto con las dependencias del entorno predeterminado de Python.

- Creación de un entorno virtual de Python: `python3 -m venv <myenvname>`
- Activación del entorno virtual: `source <myenvname>/bin/activate`
- Desactivación del entorno virtual: `deactivate`

Dentro del entorno virtual de Python podemos instalar las de dependencias de proyectos con la instrucción `pip install -r requirements.txt`.

Las siguientes intrucciones indican como inicializar la base de datos `decidedb`, junto a un usuario `decide` con contraseña `complexpassword` y permiso para crear tablas.
```bash
sudo su - postgres
# Creación del usuario
psql -c "CREATE USER decide WITH PASSWORD 'complexpassword'"
psql -c "ALTER USER decide CREATEDB"

# Creación de la base de datos
psql -c "DROP DATABASE IF EXISTS decidedb"
psql -c "CREATE DATABASE decidedb OWNER decide"
```

Se utilizara aproximadamente la siguiente configuración en `local_settings.py`:

```python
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
        'PASSWORD': 'complexpassword',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

Una vez realizada esta configuración únicamente es quedará poblar la base de datos con `./manage.py migrate` desde la raíz del proyecto Django.

Para obtener más información entrar en: Para obtener más información entrar en: [Práctica 1](https://1984.lsi.us.es/wiki-egc/index.php/Instalaci%C3%B3n_de_Decide)

#### Instalación de Visual Studio Code:
Para la implementación y edición de codigo se ha instalado el entorno de Visual Studio Code con las siguientes extensiones:
- Python: Extensión que compatibiliza el entorno de Visual Studio Code con el lenguaje Python, para su código mas ligible.
- Visual Studio IntelliCode: Extensión que provee de una herramienta de autocompletado para facilitar la edición de código.
- Pylance: Esta extensión junto con IntelliCode buscan enriquicer Visual Studio Code para aumentar la velocidad de desarrollo.
- Code Runner: Esta extensión permite la ejecución del código en mutiples leguajes de programación entre los cuales se encuentra Python. Además, provee de una herramienta de depuración de código para facilitar la resolución de errores.


#### Instalación del entorno de pruebas
A continuación se indica como intalar las dependencias necesarias para empezar a ejecutar las distintas tipos de pruebas existentes para el proyecto.

```bash
# Dependencia para las pruebas de cobertura
pip install coverage

# Dependencias para las pruebas de vistas
sudo apt install chromium-browser chromium-chromedriver
pip install selenium

# Dependencias para las pruebas de carga
pip install locust
pip install requests
```
Para obtener más información entrar en: [Práctica 2](https://1984.lsi.us.es/wiki-egc/index.php/Pruebas_de_software)

#### Instalación del entorno con contenerores
A continuación, se indica paso a paso como instalar podman y docker para poder desplegar la aplicación dentro de contenedores.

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

Para lanzar la aplicación con docker simplemente hay que ejecutar la instrucción `docker-compose up` en el directorio `docker`.

Para obtener más información entrar en: [Práctica 4](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores)

#### Instalación del entorno con máquinas virtuales
A continuación, se indica paso a paso como instalar vagrant para poder desplegar la aplicación dentro de máquinas virtuales.

```bash
sudo apt update
sudo apt install virtualbox vagrant ansible

#Para probar que funciona
vagrant init ubuntu/trusty32
vagrant up
vagrant ssh -c 'hostnamectl'   

#Comparar que devuelve el comando con respecto a ejecutar hostnamectl en local
vagrant destroy #Para eliminar la imagen y liberar espacio
```

Para ejecutar decide en vagrant solo es necesario elecutar `vagrant up` sobre el directorio vagrant del proyecto decide.

Para obtener más información entrar en: [Práctica 5](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_M%C3%A1quinas_virtuales)

### Gestión de incidencias (1.500 palabras aproximadamente)
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso. 

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un _commit_, señalar el _commit_ dentro de la propia incidencia y viceversa. 

Céntrese en los aspectos particulares de su proyecto en concreto:
* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles

En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla. 

### Gestión del código fuente (1.500 palabras aproximadamente)
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Guía de cómo y cuándo hacer _commits_: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías. 
* _Usage model_ del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?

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