

***

# Índice
1. [Resumen ejecutivo](#resumen-ejecutivo-bar_chart)
    * [Indicadores del proyecto](#indicadores-del-proyecto)
    * [Integración con otros equipos](#integración-con-otros-equipos)
2. [Descripción del sistema](#descripción-del-sistema-information_source)
3. [Visión global del proceso de desarrollo](#visión-global-del-proceso-de-desarrollo-earth_africa)
4. [Entorno de desarrollo](#entorno-de-desarrollo-computer)
5. [Gestión de incidencias](#gestión-de-incidencias-warning)
6. [Gestión del código fuente](#gestión-del-código-fuente-fountain)
7. [Gestión de la construcción e integración continua](#gestión-de-la-construcción-e-integración-continua-construction)
8. [Gestión de liberaciones, despliegue y entregas](#gestión-de-liberaciones-despliegue-y-entregas-white_check_mark)
9. [Ejercicio de propuesta de cambio](#ejercicio-de-propuesta-de-cambio-arrows_clockwise)
10. [Conclusiones y trabajo futuro](#conclusiones-y-trabajo-futuro-checkered_flag)

***





# Resumen ejecutivo :bar_chart:

Nuestro proyecto consiste en mejorar el sistema de Decide proporcionado por la asignatura (https://github.com/EGCETSII/decide) a través de incrementos funcionales en el módulo de autenticación. Además, como veremos en la sección “Integración con otros equipos”, el proyecto contendrá mejoras en los módulos de voting y post-procesado. 

Empezaremos describiendo el proyecto base del que partimos, es decir, Decide. En él, tenemos una plataforma de votos, por la cual un conjunto de usuarios registrados es capaz de participar en distintas votaciones, siempre que se encuentren registrados en el censo adecuado. Todo esto es capaz de gestionarlo el usuario registrado como admin en el sistema.

A continuación, haremos una pequeña descripción de nuestros incrementos y en qué consisten:

-	_Formulario de registro para nuevos usuarios_: Los nuevos usuarios tendrán la oportunidad de registrarse en el sistema por ellos mismos, sin necesidad de acudir al admin del sistema. Además, se han añadido atributos extras al modelo de usuario para poder obtener más datos de ellos (teléfono, si desea doble autenticación, etc), necesarios para siguientes incrementos.

-	_Autenticación mediante GitHub_: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta de GitHub, sin necesidad de estar registrados en el sistema.


-	_Autenticación mediante correo electrónico_: Los usuarios tendrán la posibilidad de hacer login mediante un enlace enviado a su correo electrónico, sin necesidad de introducir su nombre de usuario ni contraseña.

-	_Autenticación mediante Facebook_: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta en la red social de Facebook, sin necesidad de estar registrados en el sistema, siempre t cuando pidan al administrador ser incluidos en la lista de usuarios permitidos para esta funcionalidad.

-	_Autenticación mediante Google_: Los usuarios tendrán la posibilidad de hacer login mediante su cuenta en Google, sin necesidad de estar registrados en el sistema.

-	_Autenticación de dos factores_: Los usuarios tendrán la posibilidad de acceder al sistema mediante un código QR, siempre y cuando previamente en el registro de usuarios se haya especificado.  

Nuestro objetivo con estos incrementos es crear una plataforma mucho más robusta en cuanto al tema de autenticación, es decir, poder ofrecer al usuario muchas más posibilidades a la hora de poder participar en la aplicación.

A parte de la implementación, nuestro grupo se ha encargado de realizar las pruebas correspondientes a cada incremento. Estas pruebas son de distintos tipos: unitarias, de modelo, de API y de vistas. Estas últimas están implementadas mediante la herramienta Selenium, para poder simular el comportamiento del usuario en la interfaz gráfica de nuestra versión de la aplicación. 

Hemos usado además otras herramientas, como se detallará en más detalle más adelante en este mismo documento, para la integración continua con otros equipos (Travis CI) y el análisis de la calidad del código (Codacy CI). Estas herramientas además están preparadas para analizar automáticamente cada push hecho a nuestro repositorio, sea de la rama que sea. Así los miembros de los equipos son capaces de identificar si sus cambios pueden unirse a la rama principal del proyecto, sin temor a cometer algún fallo no identificado anteriormente. Se han usado las propias herramientas de GitHub, como es la creación de Issues, para crear un tablero Kanban y ser capaces de organizar cada miembro del grupo sus tareas asignadas, además de gestionar las incidencias mediante estas mismas Issues.

Respecto a los equipos con los que nos hemos integrado, ellos detallarán sus incrementos en sus respectivos documentos, pero todos ellos tienen que ver con sus módulos elegidos, persiguiendo el mismo objetivo que nosotros, mejorar la aplicación de Decide ya existente y mejorar la experiencia de los usuarios al utilizarla.

Detallaremos a continuación en los siguientes apartados aún más a fondo la forma en la que el equipo se ha compenetrado él mismo y con el resto de los equipos elegidos.
 

## Indicadores del proyecto

En nuestro equipo nos hemos organizado en parejas para poder llevar a cabo la práctica de "Programación en Pareja" y con la idea de poder reducir así el número de posibles errores cometidos. Las parejas establecidas han sido:

- Antonio Suárez Bono y Javier Navarro Pliego.
- Jesús Gámez Larrad y Julián Gómez Rodríguez.
- Pablo Rodríguez Garrido y Julia Soult Toscano.

Para cumplir con las normas del proyecto, cada pareja ha implementado dos incrementos. La forma de trabajar ha sido ir turnando pantalla compartida y una sesión mediante la herramienta Live Share de Visual Studio Code (para compartir código simultáneamente), siendo un miembro de la pareja quién hacía los commits en algunas sesiones y en otras el otro miembro, pero siendo la carga de trabajo la misma, y por lo tanto el esfuerzo se computará igual para los mismos miembros de la pareja. 

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento | Commits e Issues |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | ------------- | 
[Gámez Larrad, Jesús](https://github.com/jesgamlar) | 67 | 17 | 304 | 7 | 7 | Autenticación mediante Facebook y Autenticación mediante Google. | <ul><li> [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=jesgamlar)</li><li> [Issues](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Ajesgamlar) </li></ul>
[Gómez Rodríguez, Julián](https://github.com/JulianGR) | 69 | 25 | 305 | 6 | 6 | Autenticación mediante Facebook y Autenticación mediante Google. | <ul><li> [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=JulianGR)</li><li> [Issues](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3AJulianGR) </li></ul>
[Navarro Pliego, Javier](https://github.com/javnavpli) | 66 | 15 | 319 | 9 | 6 | Autenticación mediante correo electrónico y Autenticación de dos factores | <ul><li> [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=javnavpli)</li><li> [Issues](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Ajavnavpli)  </li></ul>
[Suárez Bono, Antonio](https://github.com/antsuabon) | 67 | 36 | 381 | 11 | 10 | Autenticación mediante correo electrónico y Autenticación de dos factores |  <ul><li> [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=antsuabon) </li><li>[Issues](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Aantsuabon) </li></ul>
[Rodríguez Garrido, Pablo](https://github.com/PabloRodriguezGarrido11) | 66 | 28 | 310 | 9 | 8 | Formulario de registro para nuevos usuarios y Autenticación mediante GitHub. | <ul><li> [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=PabloRodriguezGarrido11)</li><li> [Issues](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3APabloRodriguezGarrido11) </li></ul>
[Soult Toscano, Julia](https://github.com/julsoutos) | 66 | 36 | 310 | 9 | 15 | Formulario de registro para nuevos usuarios y Autenticación mediante GitHub. | <ul><li> [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=julsoutos) </li><li>[Issues](https://github.com/decide-part-andarax-2/decide/issues?q=is%3Aissue+author%3Ajulsoutos) </li></ul>
**TOTAL** | 401 | 157 | 1929 | 51 | 52 



Para contabilizar los commits y las líneas de código exactas se han utilizado los siguientes comandos en consola:

```
# Para contar los commits por usuario.
git shortlog -s -n --all 

# Para contar las líneas de código por usuario.
git ls-files -z | xargs -0n1 git blame -w | perl -n -e '/^.*\((.*?)\s*[\d]{4}/; print $1,"\n"' | sort -f | uniq -c | sort -n
```

El resto de indicadores (horas, pruebas e issues) se han contabilizado de forma manual.

A la vista de los resultados de la tabla anterior, cabe comentar que como hay parejas que han trabajado de forma simultánea (Pablo y Julia), el número de pruebas y líneas de código se han sumado las de ambos y luego dividido entre dos, porque se han elaborado conjuntamente. Otras parejas han trabajado de forma equitativa pero no simultánea y por tanto cada uno tiene sus propios datos. Cabe destacar también que debido a que había incrementos (los de Oauth como Facebook) que tenían pocas pruebas que se le pudieran realizar (porque además Travis no ejecutaba bien las redirecciones por utilizar puertos aleatorios), hay compañeros como Antonio que han decidido ceder parte de sus posibles pruebas a realizar a otros compañeros para que pudieran estos últimos cumplir los mínimos y realizar pruebas aunque no fueran de sus incrementos.  


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
Hemos decidido integrarnos con los siguientes equipos:  

* [Decide-Part-Andarax-Votaciones](https://github.com/decide-part-andarax/decide/wiki/Portada-(Decide-Part-Andarax-Votaciones))
* [Decide-Part-Andarax-Postprocesado](https://github.com/decide-part-andarax/decide/wiki/Portada-(Decide-Part-Andarax-Post-Procesado))

Esta integración se ha dado por la relación ya establecida anteriormente entra la mayoría de los miembros de los equipos, y previa experiencia trabajando en cursos pasados. Debido a la situación de pandemia y educación de forma online en la que nos encontramos, toda relación se ha establecido de manera telemática (reuniones mediante Discord, conversaciones mediante un grupo de Whatsapp común, etc). 

En una de las reuniones iniciales se estableció la forma de trabajar juntos: se ha creado una organización común para los tres equipos en Github, se han creado proyectos diferentes para cada equipo, para gestionar así las issues correspondientes solo a su equipo. Respecto al código, se ha creado una rama develop común a todos los equipos, donde se unirán cada incremento junto a sus pruebas que se encotrarán en distintas ramas. Una vez el develop se compruebe que funciona correctamente, se unirán los cambios definitivos a la rama master.

***

# Descripción del sistema :information_source:
En este apartado se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas.

* **Autenticación por correo electrónico**: Este componente se ha diseñado para un usuario que tenga configurada previamente su dirección de correo electrónico pueda iniciar sesión sin necesidad de aportar su usuario y contraseña. El funcionamiento general del componente se puede resumir en 2 partes. En primer lugar, se dispone de un formulario en cabina de votación que permite enviar un correo electrónico al usuario (en esta etapa el servidor almacena una clave secreta OTP que es válida durante una hora y envía el correo electrónico al usuario con el enlace que le permite autenticarse). La segunda parte consiste en un enlace que redirige al usuario a la vista de votación concediéndole la sesión de usuario. Para el envío de correos electrónicos, se ha utilizado las funciones de correo del framework de Django. Además, ha sido necesario configurar una cuenta de Google de prueba (permitiendo conexiones no seguras) como servidor SMTP. Para la generación de claves OTP se ha utilizado la librería de pyotp.
Cabe destacar que para el diseño de este componente ha sido necesario realizar también cambios en la cabina de votación, puesto que entre los grupos con los que se colabora no hay ningún grupo que se haga cargo de la cabina de votación. Por tanto, el grupo ha asumido que para hacer completamente funcional el componente era necesario modificar la plantilla de cabina de votación en lo que respecta al inicio de sesión.

* **Formulario de registro de usuarios**: Este componente ha sido diseñado para aquellas personas que no estuvieran registradas previamente en el sistema, para poder facilitarles la creación de un usuario en la aplicación sin necesidad de acudir al usuario admin del sistema. Se ha creado una vista de inicio, la cual ha sustituido a la que traía el proyecto de base. En esta vista inicial el usuario puede acceder al enlace para registrarse, observando así una serie de campos de formulario, generados a partir del modelo básico de User de Django y un modelo Extra, creado por nosotros y enlazado a User, para poder añadir así atributos nuevos a usuario (como el teléfono). Este formulario se ha generado con el framework de Django y las validaciones de Extra han sido creadas a mano. El formulario comprueba que en el campo teléfono solo haya 9 dígitos, y no cualquier otro caracter. Una vez el usuario se registra y si no ha tenido errores, se accede a una vista de inicio de sesión donde la aplicación lo saluda por su nombre de usuario, para que se compruebe que todo ha ido correctamente. En la vista inicial de la que hablábamos anteriormente, también hay un enlace de Login, para usuarios ya existentes, generado con Django, una vez se inicia sesión ahí se accede a la misma página de saludo al usuario que antes accedíamos con el registro. Esto se ha hecho para un posible mejora futura de esa vista de saludo, pudiendo añadir en un futuro las votings en las que puede votar dicho usuario.

* **Autenticación por GitHub**: Este componente ha sido diseñado para un usuario que posea una cuenta de GitHub y desee autenticarse en el sistema mediante esta sin la necesidad de tener registrado un usuario en la plataforma decide. Para poder realizar este incremento, se ha hecho uso del componente [social-auth-app-django](https://github.com/python-social-auth/social-app-django), para el cual hemos tenido que realizar una configuración previa en nuestro proyecto, como el registrar la opción de autenticación mediante GitHub en las opciones establecidas en _AUTHENTICATION_BACKENDS_ de nuestro archivo settings.py, entre otras dependencias más, como lo es el establecer la url de redirección una vez se haya completado la autenticación mediante la variable _SOCIAL_AUTH_LOGIN_REDIRECT_URL_. El paso previo a toda esta configuración, ha sido la creación de una aplicación Oauth en nuestra cuenta GitHub, que será la encargada de comprobar que los credenciales introducidos por el usuario, están asociados a una cuenta registrada en GitHub. Tras crear la aplicación, tendremos que generar tanto la **KEY** como la **KEY_SECRET**, que serán introducidas también en settings.py asociadas a variables predefinidas por django-social. Pasando a la parte funcional de este incremento, hemos esta opción de autenticación en la cabina de votación, dado que, como hemos visto en la wiki de la aplicación, es ahí donde donde el usuario en cuestión tendrá que realizar cualquier tipo de autenticación en el sistema para poder realizar la votación. Esta opción asociada a un enlace, llamará mediante una url definida a django-social para ser redirigidos al formulario de login ofrecido por los servicios de GitHub. Además, se ha tenido que añadir en esta el parámetro que contendrá el id de la votación en la que el usuario desea votar, dado que va a ser necesaria para la construcción de la url de callback para poder volver a esta una vez hayamos creado el _token_ y _cookie_, los cuales necesarios para que se nos muestren las opciones de la votación y poder votar en caso de que el usuario se encuentre dentro del censo asociado a esa votación.


* **Autenticación por Google**: La autenticación por Google tiene cabida en el módulo de autenticación porque si un usuario tiene una cuenta de Google y la quiere usar para autenticarse, podrá hacerlo sin estar previamente registrado en decide. Para esto, se usa el protocolo OAuth2 que provee Google. Para realizar el incremento se ha usado la dependencia [social-auth-app-django](https://github.com/python-social-auth/social-app-django). Esta dependencia hace que la construcción de la URL de request sea casi automática, y controla también el Backend. Para realizar el incremento, se ha tenido que cambiar el HTML de Booth para agregar enlaces y botones de "login" y "logout" de Google. También se ha agregado en settings.py el backend del servicio, así como el Client ID y el secret para cuando se haga la petición. También se han hecho la página de redirección, que controla adónde mandar al usuario después de que se haya loggeado satisfactoriamente con Google. Para la parte de obtener el Client ID y el secret, se hace uso de la plataforma Google Cloud Platform, en la cual ha habido que poner la tarjeta de crédito personal de un miembro del equipo, y esa es la razón por la cual este incremento no recibe pruebas de estrés - porque si se pasa el número de request, se puede cobrar al miembro del equipo que puso la tarjeta. Dentro de Google Cloud Platform, se especifica una pantalla de consentimiento, así como la URL de origen y de callback.

* **Autenticación de dos factores**:Esta funcionalidad se ha diseñado para que un usuario pueda añadir seguridad a su cuenta mediante un código otp por tiempo, y esto lo decidirá en el formulario de registro. Como añadido a la funcionalidad del Formulario de registro, en el servidor se creará un código secreto base 32, el cual será convertido a una URI y mostrada al usuario como QR gracias a la librería [django-qr-code](https://github.com/dprog-philippe-docourt/django-qr-code). La Contraseña única basada en tiempo (TOTP) será revelada en cliente gracias a alguna aplicación móvil dedicada a esta función, como Google Authenticator, tratándose de una contraseña de seis dígitos que cambiará cada treinta segundos. Si el usuario rellena el campo del código en el formulario del registro, se comprueba en servidor que es válida para el código secreto en ese mismo instante de tiempo. En ese caso, se almacena en la base de datos el usuario y un objeto Extra en el que se guarda la base secreta, quedando asociada a ese usuario, y procede a logearse. Para logearse, el usuario dispondrá de dos formularios cuando intenta acceder a la cabina de votación, uno para usuarios que tengan asociado el código secreto y otro para los que no. Cada uno debe acceder con sus credenciales desde el que le corresponda, si no, se le mostrará el código 400 Bad Request. Los que accedan desde la ventana de 2fa deberán rellenar el campo del código totp con el código que se le genere en cliente en ese instante de tiempo. Si el sistema verifica que es correcta, se procede al Login de usuario. Todas las funcionalidades nombradas han sido implementadas gracias a la librería [PyOTP](https://github.com/pyauth/pyotp).

* **Autenticación por Facebook**:Esta funcionalidad permite realizar la autenticación antes de entrar a una votación mediante tu cuenta de Facebook. Dicha funcionalidad esta implementada con la libreria social-auth, la cual ofrece metodoa se login con cuentas diferentes plataformas y redes socales. Para poder usar la autenticación de Facebook primero se le debe solicitar permiso al administrador con tu cuenta o que ell te proporcione una cuenta con la que tener acceso. Debido a la situación de COVID actual Facebook ha dejado de ofrecir el servicio de verificación individual de proyectos y no permite el uso publico de la api. Tras tener los permisos y realizar la autenticación Facebook te devolverá a la página de la votación que deseabas realizar y se te permitira completarla.


A continuación, se enumeran explícitamente cuáles han sido los cambios que se han desarrollado para el proyecto:
1. Formulario de registro de usuarios.
2. Autenticación por GitHub.
3. Autenticación por correo electrónico.
4. Autenticación de dos factores.
5. Autenticación por Google.
6. Autenticación por Facebook.
 
***

# Visión global del proceso de desarrollo :earth_africa:

En este apartado se va a explicar las metodologías usadas en el proceso de desarrollo. Dicho proceso, para mejor compresión, se dividirá en tres campos: gestión de las comunicaciones, administración de trabajo y ambiente de trabajo. Se hablará de cada uno de ellos, realizando una breve descripción, una enumeración y explicación de los beneficios como perdidas obtenidos en su uso y una conclusión y lecciones aprendidas al final, que incluirá distintas propuestas de mejoras para futuros proyectos. 

Cabe destacar que el equipo estaba estructurado en tres subdivisiones distintas: Autenticación, Votaciones y postprocesado. Cada una se encarga de una parte distinta de la aplicación, siendo completamente independientes.

**Gestión de las comunicaciones**

La comunicación entre los miembros del equipo se ha realizado generalmente por WhatsApp con un grupo únicamente con los managers de cada subdivisión del equipo, aunque para comunicar las incidencias producidas en el desarrollo se ha utilizado GitHub. A su vez cada subdivisión mantenía su propio grupo de WhatsApp con todos los integrantes para organización.

El método empleado ha sido fructífero. La información necesaria llegaba a sus respectivos destinatarios, sin que otras personas que no tenían nada que ver con ella se vieran afectados. Aunque se cierto que se ha gestionado bien, es notable que WhatsApp no es una herramienta de comunicación enfocada al trabajo: mensajes importantes se perdían en una larga conversación y a veces se mezclaban temas de conversación.

Para futuros trabajos seria recomendable usar otra plataforma de comunicación orientada a ello o realizar una división de grupos en WhatsApp por categoría, de forma que los Anuncios de equipo se mantengan disponibles y las conversaciones se superpongan en menor grado.

**Administración de Trabajo**

Para la administración y reparto del trabajo se ha usado el servicio que ofrece GitHub para la gestión de proyectos. Se ha creado un proyecto por cada división del equipo y se ha estructurado todo el trabajo por hacer en tareas, asignándose a su respectivo proyecto he integrante que la debe hacer. También se han dividido las tareas en distintos campos usando las etiquetas (documentación, bug, …). Dichas tareas se podían colocar en distintos estados según estaban sin empezar, en proceso o terminadas. Aquellos problemas o incidencias producidos en el desarrollo también se registraban como tareas a ser completadas.

La estructuración de ramas del software se ha dividido según cada subdivisión del equipo, de forma que a partir de la rama de deployment surgía una rama por cada subdivisión y en ellas se creaban las ramas de trabajo independientes por cada tarea. Al registrar incidencias se dejaba un comentario con una descripción del fallo en sí, al igual que al hacer una unión de ramas se describía brevemente la nueva implementación.
Aunque si es cierto que se ha llevado a cabo una buena organización de tareas y software, la información del repositorio se ha visto un poco abrumada debido a que todos estábamos trabajando sobre él. Aun así, el servicio ofrecido por GitHub es excelente, permitiéndonos realizar una gestión adecuada a las necesidades del proyecto.

Para proyectos venideros se podría considerar realizar un fork por cada subdivisión, ya que al ser funcionalidades independientes no se afectan entre sí. También se podría usar alguna herramienta de contabilidad de tiempo, de forma que se realice un mejor reparto de tareas.

**Entorno de trabajo**

El entorno de trabajo usado por cada integrante del equipo es distinto, yendo desde máquinas virtuales hasta particiones de Linux. También se han usado distintos editores de trabajo. Para poder ejecutar la aplicación en los distintos entornos se han usado entornos virtuales, en los cuales se instalaban los requisitos de la aplicación. Dichos requisitos están en el archivo requirements.txt del repositorio.

Tener tal variedad de entornos hacía que se produjeran errores muy diversos, ajenos al proyecto en sí. Algunos eran por no poderse realizar correctamente la instalación, mientras que otros eran completamente externos. Dichos errores nos hacen pensar en usar una configuración más parecida para próximos proyectos, de forma que salgan menos errores o, en caso de haberlos, sean similares y poder solucionarlos en conjunto.

También cabe destacar que el entorno social del equipo es bastante bueno. Gran parte de ellos son conocidos y, a pesar de están en cuarentena y no haber realizado reuniones en persona, existe confianza entre los integrantes. 

***

# Entorno de desarrollo :computer:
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

***

# Gestión de incidencias :warning:
### · Introducción

Con objetivo de mantener un ritmo de producción adecuado y conseguir el producto final
esperado debemos establecer un procedimiento para poder resolver los problemas que vayan
surgiendo a lo largo del desarrollo. Para conseguir esto, para cada uno de los incidentes que
surjan se debe dar una descripción clara y detallada, y, si ha sido posible, encontrar una
solución para este, explicar cómo se ha podido llegar a esta. Además, vamos a diferenciar dos tipo de incidencias, según si están dirigidas o han surgido dentro de el equipo de desarrollo, o si son problemas que afectan también a otros grupos de trabajo, es decir, a nivel de organización.

### · Tipo de incidencias

Existen variedad de tipos de incidencias, estos dependerán de cuál sea el objetivo que se busca con cada una de estas. A continuación, vamos a dar una pequeña descripción de cuáles son los tipos de incidencias más habituales en nuestro ámbito de desarrollo, indicándose el tipo de esta mediante el atributo "label" a la hora de crear la issue correspondiente:

Tipo | Descripción |
------------- | ------------- | 
Enhancement | Dirigidas a realizar una implementación que suponga una mejora en la aplicación o un incremento en la misma. |
Test | Realización de pruebas para algún tipo de cambio o implementación realizada. |
Bug | Estas serán creadas cuando surja algún tipo de error en alguno de los módulos de los subsistemas realizados durante el ciclo de desarrollo del sistema. |
Documentation | Enfocadas a la creación de los diferentes puntos que conformarán la documentación del equipo de desarrollo con respecto al trabajo realizado y los características principales de este. |
Invalid | Este tipo de incidencias serán creadas cuando se encuentre algún tipo de característica en nuestro sistema que, por ejemplo razones de seguridad, deben ser eliminadas o modificadas para que la versión final de la aplicación sea la esperada.

### · Proceso de creación

Tras como se ha mencionado anteriormente, se debe tener claro el procedimiento a seguir cuando surja cualquier tipo de incidencia, tanto para aquellas que se produzcan dentro de nuestro módulo de autenticación, y, aquellas que afecten a toda la organización (decide-part-andarax) o pertenezcan a algunos de los otros subsistemas que la componen. 

* #### Gestión de incidencias internas

Vamos a definir el proceso que se va a realizar para poder gestionar las incidencias propias de nuestro módulo, desde los pasos a seguir por parte de aquellos miembros que participen activamente en estas, los diferentes estados por los que esta debe pasar o la estructura a seguir para la explicación y resolución de esta.
 
1.- Cuando algún miembro de equipo de desarrollo considere necesario la creación de una nueva incidencia (ya sea por algún problema surgido durante la implementación de alguno de sus incrementos, nueva documentación, creación de alguna mejora para el proyecto, etc.), este deberá dirigirse a la sección de "[Issues](https://github.com/decide-part-andarax-2/decide/issues)" del repositorio de la organización. Para reportar una nueva incidencia deberá darle a la opción de "[New issue](https://github.com/decide-part-andarax-2/decide/issues/new)", donde a partir de aquí la incidencia pasará a estar al estado **TO DO** y mediante el atributo "Label", se indicará el tipo de incidencia que se está creando. Además, se deberán indicar los siguientes atributos:

Atributo| Descripción |
------------- | ------------- | 
Assignees| En este atributo se incluirán aquellos miembros del grupo que vayan a participar en la incidencia, tanto el creador de esta, cómo aquellos/as que van a participar en la resolución de esta.  |
Projects| Indicaremos el proyecto al que pertenece la incidencia, que al tratarse de una incidencia interna, se corresponderá con Decide-Part-Andarax-Autenticación. |


2.- La estructura para la descripción de esta, dependerá del tipo de issue de la que se trate. Nosotros hemos definido dos tipos de formato:

> 2.1.- Este formato irá dirigido para aquellas incidencias que no traten de algún error. 

Nombre | Descripción |
------------- | ------------- | 
Objetivos | Se deberá dar una explicación de qué se quiere conseguir mediante la realización de la incidencia creada. Por ejemplo, si se trata de algún tipo de mejora, se reflejar brevemente qué se va a hacer y qué impacto va a tener en el proyecto. |

>  2.2.- Este formato irá dirigido para aquellas incidencias que traten de algún error o algo que no sea correcto en nuestro sistema.

Nombre | Descripción |
------------- | ------------- | 
Descripción del problema| Deberá darse una explicación detallada del error que se ha producido o de cuál es el problema que ha sido encontrado. |
Traza del error| Deberán indicarse los pasos seguidos para llegar al problema descrito. |
Sugerencias y pruebas| Se proporcionarán diferentes ideas de por qué se da este error, y, si es posible se proporcionarán capturas del error o el commit asociado. |

3.- Una vez definida la incidencia de la forma indicada, esta será emitida al miembro al que se le haya asignado esta, por lo que deberemos ir a la sección de "[Projects](https://github.com/decide-part-andarax-3/decide/projects)", donde seleccionaremos nuestro proyecto [Decide-Part-Andarax-Autenticación](https://github.com/decide-part-andarax-3/decide/projects/3) y moveremos la incidencia creada a la columna **IN PROGRESS**. Se podrá llegar a la solución de esta según el tipo de incidencia que se este tratando:

> 3.1.- Mediante correcciones en el código o análisis del error.

> 3.2.- Realización de algún tipo cambio en la documentación para la mejora de esta.

> 3.3.- Realización de algún tipo de mejora o funcionalidad en el propio código del proyecto.

4.- Una vez el miembro asignado haya conseguido llegar a la solución de esta, deberá especificar en la propia incidencia en caso de que se tratara de algún tipo de error, la raíz del problema y en qué consiste la solución encontrada, pudiendo poner el trozo de código que ha sido necesario implementar o el commit que ha subido a la rama a la que pertenece este problema. 

5.- Tras esto, el miembro que haya creado la incidencia deberá verificar si la solución aportada es válida, pasando al estado **DONE** en caso de afirmativo y posteriormente cerrando la incidencia en cuestión, o indicando que la solución proporcionada no es adecuada permaneciendo en el estado **IN PROGRESS**.

A continuación, se proporcionan varias incidencias de diferentes tipos para mostrar como ha sido su resolución:

Nombre | Descripción | Tipo |
------------- | ------------- | ------------- | 
[Fallo al iniciar sesión Github](https://github.com/decide-part-andarax-2/decide/issues/105)| Este error consistía en que al intentar iniciar sesión mediante Github teniendo la sesión de admin abierta se producía el error **AuthAlreadyAssociated at /authentication/social-auth/complete/github/**. La solución a esto consistía en desloguearte antes de acceder a la votación creada para iniciar sesión mediante Github en el sistema.   | Bug |
[Fallo protección url](https://github.com/decide-part-andarax-2/decide/issues/41)| Se producía un fallo de seguridad, dado que se podía acceder a una vista a la cual sólo se debería poder entrar en caso de que el usuario se encontrase autenticado en el sistema. Finalmente, para poder cubrir este fallo, se hizo uso de un decorador el cual redirigía al usuario a la página de login en caso de que quisiera acceder sin haberse logueado previamente. | Invalid |
[Documentación: Gestión de las incidencias](https://github.com/decide-part-andarax-2/decide/issues/167)| Realización de este mismo apartado en el documento de nuestro proyecto. | Documentation |
[Pruebas de autenticación por correo electrónico](https://github.com/decide-part-andarax-2/decide/issues/28)| Estas pruebas consistían en probar el formulario de correo electrónico y el enlace enviado al correo mediante el cual se va autenticar el usuario.| Test |

* #### Gestión de incidencias externas

Esta gestión será similar a la ya mostrada, pero con algunas diferencias en algunos de sus puntos:

1.- La asignación de estas incidencias será realizada dependiendo del impacto de esta:

> 1.1.- En caso de que se trate de un error que afecte a toda la organización e impida el desarrollo del proyecto, esta incidencia será asignada a los diferentes coordinadores de cada uno de los grupos que conforman ```decide-part-andarax```.

> 1.2.-  En caso de que se trate de algún tipo de problema de algún módulo en concreto, la incidencia será asignada al coordinador de ese módulo.

La forma de resolución será igual a la desarrollada para las internas del equipo.

Una de las incidencias externas más graves que han surgido ha sido la siguiente:

Nombre | Descripción | Tipo |
------------- | ------------- | ------------- | 
[Fallo en Tracis CI](https://github.com/decide-part-andarax-2/decide/issues/69)| Este problema supuso una pausa en el desarrollo de los incrementos de cada uno de los equipos, dado que al quedarnos sin créditos en Travis, no podíamos continuar con la integración continua seguida, la cual era necesaria para comprobar el correcto funcionamiento de todo el proyecto. Para poder solucionar esto se tuvo que migrar toda la organización para que no perder todo el progreso realizado por los diferentes equipos de trabajo. | Bug |
 

***

# Gestión del código fuente :fountain:

Nuestra organización optó finalmente por trabajar en un único repositorio común, por el que se han compartido las ramas develop y máster y desde el que se puede acceder a todas las ramas de funcionalidades creadas por los tres módulos. Esto ha supuesto una constante comprobación del funcionamiento de las ramas principales al momento de sufrir un cambio por la integración de nuevo código.

#### Flujo de trabajo

Tras una reunión donde participaron algunos organizadores de los tres equipos, se llegó a un consenso en el que los commits deberían contener un mensaje breve, pero con el que se pudiese identificar el motivo del commit. La organización ha usado la metodología Git Flow para el desarrollo del código del proyecto. 

La rama `master` se trata de la rama principal, estable y completamente funcional del proyecto, común a todos los equipos. Esta es la rama que procederá a desplegarse en remoto y con la que se llevará a cabo el versionado de releases. La rama `develop`, también común a todos los equipos, es en la que se irán mergeando todas las funcionalidades para comprobar que se integren correctamente con el resto del código. Una vez se hayan incorporado todas las funcionalidades y se verifique que pasan los tests de Travis y de Codacy, se procede a realizar una pull request hacia la rama `master`, que será gestionada por los organizadores y contendrá un mensaje aclaratorio sobre aquello que se integra. Por último, encontramos las ramas de tareas, que serán creadas para cada funcionalidad o corrección a realizar. El nombre de estas ramas deberá cumplir el formato `<módulo>-<breve nombre de la tarea>`. Cuando una rama esté totalmente funcional, y tras haber pasado sus pruebas, deberá hacerse una pull request hacia `develop`, que incluirá una descripción de lo que se está añadiendo o cambiando.

Nuestro equipo, el módulo Autenticación, ha usado la programación en pareja, como ya se ha comentado en [Indicadores del proyecto](#indicadores-del-proyecto). Debido a esto, las ramas que se han ido creado de nuestro equipo han podido ser trabajadas de forma conjunta, pero siempre cumpliendo que se tratase de una rama para una funcionalidad. Cada incremento y sus pruebas han sido trabajados en la misma rama, además de haberse creado dos nuevas para realizar un cambio visual a un incremento tras el consejo dado por nuestro tutor en la sesión de seguimiento.

Un caso práctico en nuestro grupo de trabajo donde se puede ver un correcto flujo de trabajo es el siguiente:
1. Con el repositorio y las ramas principales (`master` y `develop`) creadas, una pareja crea la rama `autenticación-registro`.
2. Desarrollan la funcionalidad y verifican que pasen sus tests.
3. Crean una pull request hacia `develop` que pasa las pruebas de Travis y Codacy, así que mergean los cambios con la rama.
4. Repetido el proceso con las otras parejas y los otros módulos, teniendo un gran porcentaje de incrementos implementados, se crea una pull request de develop hacia `master`, que se mergea una vez pasadas las pruebas, con al menos un representante de cada módulo.
5. Se realiza el seguimiento del proyecto el día 7 de enero y el profesor propone un cambio visual en dicha funcionalidad.
6. Otra persona crea la rama `autenticacion-formateo-visual` para cambiar el estilo css del registro. Comprueba que sigue pasando los tests a los que podía afectar y realiza la pull request hacia `develop`.
7. Cuando `develop` ya ha sufrido un mayor número de cambios, se vuelven a reunir algunos representantes de los módulos y realizan la pull request hacia master.

#### Commits

Sobre cuándo hacer commits, la organización no puso ninguna restricción, así que cada grupo ha podido organizarse como quisiese. En nuestro grupo, por ejemplo, se decidió que se haría un commit cada vez que se modificase un conjunto de tareas relacionadas con una funcionalidad: por ejemplo, en el desarrollo de un incremento se haría un commit con todos los archivos modificados para su correcto funcionamiento, mientras que los tests de la misma irían en un nuevo commit. Al trabajar en pareja, también se han realizado commits si alguien de la pareja quería que su compañero revisase y corrigiese su trabajo, aunque siempre se ha tratado de trabajar con un plugin de código colaborativo o compartiendo pantalla, para reducir al mínimo la cantidad de dichos commits. Sí ha sido importante establecer que los commits únicamente afectasen a una funcionalidad, aunque se tratase de la funcionalidad de una persona y la de su pareja, para tener un mejor control y facilitar la reversión del código si se comprobase que cierto commit produce algún fallo relevante. [Aquí](https://github.com/decide-part-andarax-2/decide/commit/532b9a791b9cacbf24c3c8bc12b49ec0c0d0ef02) se puede ver el ejemplo de un commit de nuestro grupo.

A pesar de la inexperiencia del equipo con la línea de comandos de git, decidimos realizar toda la gestión del código usándola de cara a conocerla mejor para el examen de la asignatura y nuestro futuro laboral, por lo que hemos observado la importancia de su conocimiento para realizar acciones que con interfaces gráficas no podríamos llegar a hacer. 

#### Pull request

Cuando hacer una pull request hacia las ramas master y develop ya se ha comentado anteriormente. Ahora vamos a ver cómo decidimos hacerlas. La rama desde la que se vaya a realizar la pull request debe ser totalmente funcional y probar que los tests de su modulo pasan correctamente, y entonces ya podrá realizarse la petición. Para poder mergearla con la de destino, debe esperarse que pase las pruebas de Codacy y Travis. En caso de no pasarlas, se observará el log para identificar el fallo, pudiendo encontrarnos en dos escenarios: si Travis no ha aceptado la petición por fallos de nuestro módulo, la pareja responsable de la rama debe corregir dichos fallos y volver a hacer un commit a su rama para que se resetee la comprobación de Travis y dé el visto bueno; si el fallo corresponde a código de los otros módulos, dicho error se notificará a dicho módulo y se esperará una respuesta para proceder a mergear los cambios. También se han ido aceptando finalmente algunas pull request a pesar de fallar Travis con algunas pruebas del módulo votación, porque se descubrió que dichas pruebas podían pasar o no sin haberle encontrado un motivo. 

Por otra parte, cuando observamos los detalles de Codacy tras una mala pull request, decidimos dejar pasar ciertas anotaciones de mala praxis que notificaba un fallo de seguridad con los códigos de seguridad de nuestro incremento, ya que esto facilitaba la aceptación del build de Travis, pero sí decidimos intentar mejorar la calidad de nuestro código con los otros tipos de errores, por lo que el autor de dicho código debería hacer un nuevo commit a su rama con los cambios pertinentes para que se reseteen la build de Travis. En todo momento se ha intentado evitar nuevas build de Travis y Codacy aplicando los fallos de otras pull request anteriores, para que los créditos de la cuenta de Travis no llegasen a su límite, como nos pasó en nuestra primera organización que tuvimos que migrar. En caso de encontrarnos con un error mergeando a la rama develop o master, como [en este caso](https://github.com/decide-part-andarax-2/decide/pull/95), el autor de dicha pull request debía revertir los cambios de la misma y volverla a lanzar, de [esta misma forma](https://github.com/decide-part-andarax-2/decide/pull/98). Tras cada pull request, los usuarios serán los encargados de cerrar las issues que estuviesen relacionadas con la misma. 

[Aquí](https://github.com/decide-part-andarax-2/decide/pull/55) se puede observar una pull request de una rama de nuestro módulo autenticación hacia develop.

***

# Gestión de la construcción e integración continua :construction:

#### Introducción

La gestión de la integración continua es una importante parte del proyecto, pues cada vez que alguien hace commit, se ejecutan una serie de comandos y pasos que aseguran que el software tenga una calidad determinada. La integración continua es el proceso de fusionar (o mergear) código en pequeños incrementos (cada commit) en vez de hacerlo todo al final del ciclo de desarrollo. Esto ayuda a que el software final tena una mejor calidad, y que el proceso de integración sea más llevadero. 

#### Proceso

1. Un desarrollador hace commit a su rama
2. Travis y Codacy empiezan a ejecutarse en esa rama
3. Si las builds fallan, el desarrollador tendrá que hacer los cambios oportunos. En el caso de que no fallen...
4. Se abre Pull Request de su rama a la rama develop, que es la rama que tiene todos los incrementos funcionales


#### Componentes


* **Entorno local**: Linux o máquina virtual con Linux
* **Control de versiones**: git y GitHub
* **Integración continua**: Travis para pruebas y Codacy para calidad
* **Despliegue**: Heroku
* Por supuesto también se necesitan los **archivos de configuración** de las distintas plataformas


#### herramientas

* **Git y Github**: Para la gestión del código fuente (explicado en previos apartados) se usa el sistema de git. Brevemente, este sistema, inventado por Linus Tordvals, permite que los desarrolladores trabajen sobre la misma base de código simultáneamente, permitiendo resolver los conflictos que puedan aparecer en la integración, llevando un control de versiones. En nuestro caso, todo el proceso de git se hace en la plataforma Github, la cual nos permite que se enlace con otras plataformas de integración continua, como Travis.

* **Travis**: Travis es el componente encargado de comprobar que el código pase los tests correspondientes. Travis se enlaza con el repositorio, y las pruebas corren en una máquina externa, totalmente automatizada, que ejecuta todas las pruebas cada vez que algún desarrollador hace commit. Esto se puede ver en cualquier rama que se ejecute, en la que a la izquierda del número de commit, aparece un tick verde, indicando que ha pasado la build, o una cruz roja, indicando que no ha pasado la build. 

El proceso que sigue Travis es el siguiente: Travis clona el repositorio de Github y empieza a correr las pruebas. Este proceso se llama Job, y si funciona todo, devuelve el código 0. Los pasos que sigue este Job se llama Phase, y hay varias, como por ejemplo install, script o deploy. A varios Jobs se les llama build, y son el conjunto de todos los pasos que da Travis.


Un ejemplo del log que genera Travis de la build se encuentra en [https://travis-ci.com/github/decide-part-andarax-2/decide/builds/212496965](https://travis-ci.com/github/decide-part-andarax-2/decide/builds/212496965) . Estos logs son muy útiles a la hora de ver dónde ha fallado Travis, y sirven para arreglar lo que falle para la siguiente build.

Todos estos pasos se pueden (y deben) configurar en un fichero que acompaña al repositorio, llamado _.travis.yml_, en formato de especificación YAML, que además de poder ser leídos por máquinas, facilita la lectura a los humanos por su sintaxis, en opocisión a formatos de especificación con más sintaxis como JSon. En el caso de nuestro repositorio, tenemos una fase de before_script, la cual se encarga de simular la instalación del entorno de desarrollo local que cada desarrollador tiene instalado (por ejemplo, creadno la base de datos, instalando el driver de Chrome para las pruebas de Selenium...); también tenemos una fase de script, que simularían los comandos que nosotros tenemos que ejecutar en local para correr los tests; y por último, una fase de deploy, en la que se ha enlazado con Heroku, nuestra plataforma de despliegue. Además, se han configurado notificaciones por email para cuando fallen las builds.



* **Codacy**: Codacy es la herramienta que se encarga de controlar la calidad del código. Se ejecuta automáticamente cuando se hace un commit, a la ver que Travis. Codacy sirve para asegurarnos de que la calidad del software que se desarrolla tenga unos mínimos. Esta calidad viene indicada por los factores de calidad, explicados en futuros apartados.



* **Heroku**: Heroku es la plataforma que se usa para desplegar nuestra aplicación. Esta plataforma se ofrece como "PaaS", es decir, plataforma como servicio, y nos provee del entorno de despliegue entero, pudiéndonos despreocupar así del hardware, del mantenimiento o de la administración de servidores. En nuestro caso, la aplicación se despliega desde el fichero de travis, en el que se le indica a heroku que tiene que desplegar la rama master. También tiene una api key encriptada.

#### Factores de calidad


* **Issues de Codacy**: En el caso de Codacy, cada vez que se hace un commit, se ejecuta Codacy para ver la calidad del código. Tomemos por ejemplo el caso de los "Trailing spaces", o espacios sobrantes al final de cada línea. Cada vez que se hace un commit con un espacio sobrante al final de la línea, en Codacy aparece como un issue que debe ser resuelto. En este caso en particular, los espacios sobrantes al final de cada línea suponen una mala práctica porque aumentan el ruido del commit, es decir, información que no aporta nada. Además, cuando hay literales de cadena repartidos en varias líneas, si hay un espacio de por medio, el literal contendrá el espacio, y si no se quiere que se incluya el espacio, puede ser difícil detectarlo.

Hemos visto el caso de los espacios sobrantes, y de por qué son mala práctica, pero hay muchos más (duplicaciones de línea, importaciones que no se usan, variables no usadas y que ocupan memoria...). Todos estas malas prácticas se notifican por medio de un informe del análisis, y el desarrollador es el encargado de mejorar la calidad de su próximo commit, atendiendo a estas indicaciones que aparecen en el informe. 

* **Cobertura de código**: La cobertura del código también está recogida en los informes de Codacy, y refleja cuántos casos posible están recogidos en las pruebas, o lo que es lo mismo, cuánta porción del código está incluida en un test. Es una métrica importante, porque en nuestro proyecto pretendemos que la mayor parte del código posible esté incluida en los tests, para minimizar la probabilidad de que hayan comportamientos no deseados. Esta cobertura se puede ver en [https://app.codacy.com/gh/decide-part-andarax-2/decide/dashboard?utm_source=github.com&utm_medium=referral&utm_content=decide-part-andarax-2/decide&utm_campaign=Badge_Coverage](https://app.codacy.com/gh/decide-part-andarax-2/decide/dashboard?utm_source=github.com&utm_medium=referral&utm_content=decide-part-andarax-2/decide&utm_campaign=Badge_Coverage), en las que se crean diferentes gráficas que indican cuál es la evolución de esta cobertura.

* **Número de pruebas fallidas**: El número de pruebas fallidas es otro factor de calidad a tener en cuenta, esta vez dado por parte de Travis. El factor es simple de entender, pero no tan simple de ejecutar: si hay aunque sea solo 1 prueba que no pase, el código de la rama no se mergeará a la rama develop. Este estándar es muy importante y estricto, puesto que no se acepta código cuyas pruebas no pasen la build de Travis, para evitar que una funcionalidad que no está depurada y pulida del todo se propague a los repositorios de desarrolladores que están trabajando con la rama de develop suponiendo que todo el código de esa rama funciona todo correctamente. Antes de hacer merge y de abrir Pull Request, cada desarrollador es el responsable de que en local al menos, los tests se ejecuten sin ningún fallo.

* **Número de funcionalidades**: Otro factor de calidad del software que desarrollamos. En el caso de la asignatura, se nos exije un mínimo de 1 incremento por participante del equipo. En el caso de autenticación somos 6 componentes, así que tenemos que desarrollar 6 funcionalidades. No se admite que la versión final del software tenga menos de 6 funcionalidades correctamente funcionando, ya que entonces estaríamos dando como producto final un software con menos funcionalidades de las que se nos requiere, dando así un software una calidad más pobre del que se daría si diéramos uno con todas las funcionadlidades exigidas.


* **Issues de Gituhb resueltas con respecto a las abiertas**: Las issues de Github son diferentes a las issues de Codacy. Las de Codacy, se ven en un aplicación web, y las de Github, en la página del repositorio. Al final del proyecto se espera que haya un total de 0 issues abiertas (quizás alguna por descuido de algún miembro de algún equipo, pero nada que no esté resuelto). Durante el proyecto, se van creando issues, que son útiles reflejando la evolución del proyecto. Estos issues no se limitan solo a resolver bugs (aunque son la mayoría), sino también a hacer documentación, o a agregar funcionalidades nuevas, marcadas como "enhancements". Los issues se intentan resolver lo más rápido posible, y al final de proyecto no debería haber ninguno abierto.

**Fuentes**:

* [https://docs.travis-ci.com/user/for-beginners](https://docs.travis-ci.com/user/for-beginners)
* [https://1984.lsi.us.es/wiki-egc/index.php/Travis_CI_para_integraci%C3%B3n_continua](https://1984.lsi.us.es/wiki-egc/index.php/Travis_CI_para_integraci%C3%B3n_continua)
* [https://devcenter.heroku.com/categories/reference](https://devcenter.heroku.com/categories/reference)

***

# Gestión de liberaciones, despliegue y entregas :white_check_mark:

## Gestión de liberaciones

Las liberaciones del proyecto son los estados finales del proyecto antes de ser desplegado. Estas implenmentan funcionalidades completas y probadas, estando la aplicación lista para salir al mercado.

Las liberaciones se gestionarán mediante el siguiente sistema de versionado:
Se  clasificarán con la nomenclatura vX.Y.Z, de tal forma que X incrementará cuando la diferencia de la aplicación a la anterior sea de funcionalidades nuevas y completas, la Y cuando la diferencia sea de pequeños cambios en las funcionalidades existentes y la Z cuando los cambios sean meros hotfix. Además, los equipos de decide-part-andarax han decidido la adición del sufijo "MX" al versionado, donde la X indicará el hito al que se está refiriendo, siendo M3 para el tercer entregable y M4 para la segunda oportunidad.

En el calendario se prevé ya la primera liberación antes del 26 de Enero de 2021, pero no se sabe si se realizarán más posteriormente debido al final de la docencia de la asignatura. La versión de dicha liberación será v1.0.0-M3, ya que corresponde a la primera oportunidad de la última entrega.

La licencia de despliegue usada es AGPLv3 de tipo GNU. Esto es debido a que es una licencia pública y sin costo alguno y permite hacer nuestro programa público y de libre uso. También contiene una cláusula extra a la licencia GLP que obliga a todo aquel que lo use para ofrecer servicios en la red a distribuir el código fuente. Se ha usado esta licencia porque la heredamos del proyecto padre, [Decide](https://github.com/wadobo/decide), y no se ha requerido hacer ninguna modificación por el uso de ninguna librería usada durante el proyecto. Además, con este tipo de licencia no se frenará ninguna posible mejora de la aplicación, esperando que la comunidad siga mejorando el producto a su libre elección en un futuro.

## Gestión de despliegue

La gestión de despliegue tiene relación con el apartado de integración contínua, ya que se explica en parte ahí. En el caso de nuestro proyecto, hay 3 maneras de conseguir que el código funcione:

#### Local
 
Para el despliegue en local se usan entornos virtuales de Python3 (venv). Estos entornos son muy útiles para trabajar con librerías y módulos de pip, ya que no se instalan directamente sobre la máquina, permitiendo reducir el número de conflictos entre las depedencias del sistema operativo que estemos usando y las dependencias del proyecto. Para desplegar en local, habrá que seguir los siguientes pasos:

```
#creación del entorno
python 3 -m venv /ruta/del/nuevo/entorno/virtual

#activar y usar el entorno virtual
source /ruta/del/nuevo/entorno/virtual

git clone URL_del_repo
cd /ruta/hacia/proyecto

#una vez dentro del proyecto, se instalarán las dependencias, 
#   usando --no-cache-dir para que no use los paquetes
#   cacheados, sino que se descargue todo cada vez
pip3 install -r requirements.txt --no-cache-dir

cd decide/

#copiamos y pegamos en la misma carpeta el local_settings.example.py y
# lo renombramos a local_settings.py
# también escribimos en él nuestra configuración personal

#para crear la base de datos de Postgres
sudo su - postgres
psql -c "create user decide with password 'decide'"
psql -c "create database decide owner decide"


#para hacer las migraciones de la bbdd
# makemigrations es para generar los comandos SQL
# migrate es para ejecutar esos comandos

python3 ./manage.py makemigrations
python3 ./manage.py migrate

#para crear el superuser que administre Django
pyhton3 ./manage.py createsuperuser

python3 ./manage.py runserver
```

Siguiendo el script de arriba deberíamos poder haber conseguido desplegar la aplicación en local. Para acceder, simplemente hay que copiar la URL que aparece en la consola, que será hhtp://127.0.0.1:8000, la URL de localhost.


#### Docker

El uso de Docker es similar al de los entornos virtuales de Python (VENV), pero pudiéndose extender a despliegues en la nube. Después de seguir los pasos para instalar Docker de la wiki ([https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores)), solamente hay seguir estos comandos:

```
cd decide/docker

docker-compose up -d
```

Eso desplegará la imagen, y por la consola saldrá una URL de localhost que podremos copiar y a la que podremos acceder desde el navegador. Este `docker-compose up -d` coge la configuración de despliegue que haya en el fichero _docker-compose.yaml_ y crea una imagen en docker. Para parar los servicios de este conjunto de imágenes, usamos

```
docker-compose down
```


#### Heroku
Finalmente, en Heroku es donde se desplegará la aplicación. Para ello, tendremos que crear un proyecto en Heroku, el cual tendrá una Key, que servirá para identificar al proyecto. Para enlazar Heroku con Travis, hay que añadir al final del fichero de _.travis.yml_ la siguiente configuración:

```
deploy:
  provider: heroku
  app: <<your app name>>
  strategy: git
  api_key: <<your api key>>
```
Así, especificamos a Travis que intente hacer un push al proyecto de Heroku, desde la rama que queramos. En el caso de nuestra aplicación, esa rama será **master**. Asimismo, se han seguido los pasos de la práctica ([https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_Continua_y_Despliegue_Continuo](https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_Continua_y_Despliegue_Continuo)) para encriptar la Key de Heroku. 

También, como buena práctica, se han eliminado del fichero de _settings.py_ las api keys y los secrets de las diferentes plataformas de OAuth2 (Google, Facebook, Github) y se han colocado directamente en Heroku como variables de entorno. Esto se hace porque si _hardcodeamos_ las api keys y los secrets en el código directamente, son accesibles a todo internet, y pueden aparecer demasiadas requests - haciendo que el servicio nos bloquee -, o directamente tener un gran agujero de seguridad. 

## Gestión de entregas

Nuestro proyecto ha seguido el calendario establecido en la [wiki](https://1984.lsi.us.es/wiki-egc/index.php/Proyecto_-_20/21) de la asignatura para establecer los distintos milestones, quedando las fechas de entregas de la siguiente forma:

* M0: Inscripción de los equipos
  * 30 Oct 2020
* M1: Sistema funcionando con incremento
  * 6 Nov 2020
* M2: Seguimiento
  * 7 Ene 2021
* M3: Entrega y defensa de proyectos
  * Dos últimas semanas de clases
* M4: Mejoras
  * 5 de Febrero

Las inscripciones a los distintos formularios las han rellenado los organizadores de nuestro equipo, [Javier Navarro Pliego](https://github.com/javnavpli) y [Antonio Suárez Bono](https://github.com/antsuabon), indistintamente. Ya que la organización con los otros dos módulos estuvo decidida desde el primer momento, y que nuestro módulo fue elegido de forma unánime por todos los integrantes de nuestro equipo, no se tuvo que pensar en algún cambio de módulo. Para la primera entrega, el M1, se proporcionó a través de la entrega en la enseñanza virtual un enlace hacia el Acta fundacional, almacenada en una cuenta del disco virtual proporcionado por la US, junto al vídeo explicativo del proyecto por parte del organizador de nuestro equipo Antonio y un enlace para acceder a nuestro [repositorio](https://github.com/decide-part-andarax-2/decide), donde se podía comprobar el código y el diario del equipo. Para el segundo milestone, al no tener que realizar ninguna entrega, el equipo llevaba preparado para esa fecha cuatro de los seis incrementos finales en la rama develop, ya que estaban totalmente funcionales y pasando sus tests correspondientes. Los otros dos incrementos, a pesar de haberse comprobado localmente que funcionaban, se decidió que no se integrasen en la rama develop por no verificar su correcto funcionamiento con el resto del código. En ese seguimiento se mostró al profesor únicamente los cuatro primeros incrementos desplegando la aplicación en local, y pudimos modificar nuestro trabajo según el feedback que se nos dio ese día. 

Finalmente, para la entrega y defensa del proyecto para el tercer milestone, se ha dejado todo el repositorio con lo necesario para la fecha indicada, el 18 de enero, para que pueda consultarse lo que se desee. A modo interno, nuestro módulo estableció dos nuevas fechas: 10 de enero para cualquier corrección e implementación de nuestros incrementos en master, y el 13 de enero para redactar toda la documentación requerida en el entregable. De esta forma, nos quedamos con cinco días que usaremos con los otros equipos de nuestra organización para solucionar los errores y problemas que surjan a partir del despliegue de nuestra aplicación en remoto. Javier, el otro organizador, ha sido el encargado de elaborar el vídeo explicativo del proyecto en esta entrega, que se ha enviado de la misma forma que en el primer milestone. Solo en este último entregable será cuando se integrará todo el funcionamiento de los tres módulos en la rama master. 



***

# Ejercicio de propuesta de cambio :arrows_clockwise:
Para la propuesta de cambio, se proponen dos variantes, la A y la B. Se proponen dos y no una por el grado de dificultad, ya que la propuesta B es quizás demasiado compleja para realizarla durante el tiempo que tendremos disponibles en la defensa, además de depender de terceros (otra aplicación de OAuth2 como Instagram, Amazon...) para conseguir la clave. 

Estas dos propuestas no son para hacerlas las dos, sino elegir una y llevarla a cabo; son totalmente independientes. La primera propuesta, la A, trataría sobre la creación de un formulario para un usuario registrado y logeado, desde el que podrá cambiar sus datos en la aplicación. La propuesta B sería sobre la implementación de una nueva forma de login por alguna aplicación que permita OAuth2. 

Ya que ambas propuestas suponen la creación de diversos códigos y archivos, en este apartado únicamente vamos a detallar la forma de tratar correctamente las propuestas.

Lo primero que habría que hacer es crear una incidencia con la propuesta. Siguiendo el apartado de [gestión de incidencias](#gestión-de-incidencias-warning) de la documentación, nos dirigimos a issues y creamos una nueva, asignándola a todos los miembros de nuestro equipo y añadiéndole la etiqueta “enhancement” al tratarse de un incremento. 

[![Creacion de issue](https://i.postimg.cc/G3Q3hMrz/crearissue.png)](https://postimg.cc/3WkQtFkD)

Una vez creada, en el tablón de nuestro equipo moveríamos la issue al estado IN PROGRESS en el momento en que vayamos a empezar a trabajarla.

[![Issue in progress](https://i.postimg.cc/8CQgbWNj/issueinprogress.png)](https://postimg.cc/21wtk1qD)

Creamos la nueva rama sobre la que trabajaremos desde github, a partir de la rama develop y siguiendo la estructura de nombre que se estableció en la organización, `autenticacion-<nombre funcionalidad>`.

[![Crear rama](https://i.postimg.cc/02T4gs34/crearrama.png)](https://postimg.cc/7fN97pq1)

Ahora, la(s) persona(s) que decidamos que se encargará(n) de su implementación deberán activar su entorno de desarrollo con el comando `$ source <dirección del entorno>`, dirigirse a la carpeta de decide con el comando `$ cd <dirección de decide>` , actualizar su repositorio local con `$ git pull` y cambiar a la nueva rama con el comando `$ git checkout autenticacion-<nombre funcionalidad>` .

Una vez implementado el código de la funcionalidad, se procede a añadirlo al stash de git con el comando `$ git add <nombre del archivo>` si se quiere ir añadiendo al stash uno por uno los ficheros, asegurándonos de subir solo los que queremos, o `$ git add –all` para añadir todos los archivos modificados. 

Se hace un commit con los cambios con `$ git commit -m “Añadido la funcionalidad x”` , que es la estructura del commit que se planteó en nuestra organización. En caso de ser necesario realizar tests de la nueva funcionalidad, como sería el caso de estos dos ejercicios propuestos, repetiríamos el proceso del cambio de código y siguiente para los test, siendo ahora el titulo del commit “Añadido los test de x”. 

Una vez finalizada la funcionalidad, corremos los nuevos tests en local mediante el comando `$ python ./manage.py test <nombre del archivo del test>` . Seguros ya que este incremento se puede integrar bien con el resto de la aplicación, procedemos a cargar el nuevo contenido en nuestra rama remota mediante `$ git push` .

Ahora que nuestros cambios ya están subidos a nuestra rama, procedemos a crear una pull request desde esta hacia develop, introduciendo nuestra estructura de mensaje y asignando la pull request a un compañero de nuestro equipo. Esperamos que se cargue el build de Travis y Codacy y, si vemos que no tiene problemas o decidimos que los fallos resultantes de Codacy no requieren atención, el compañero procede a aceptar la pull request y mergear finalmente nuestra rama en develop.

Una vez que hemos terminado todo el trabajo, accedemos a la issue que creamos y la cerramos para finalizar el proceso.

[![Cerrar issue](https://i.postimg.cc/CxDktTTm/cerrarissue.png)](https://postimg.cc/tsqsZcgx)

***

# Conclusiones y trabajo futuro :checkered_flag:

### Conclusiones

* #### Proyecto

Tal como se nos ha indicado a lo largo de los cursos, trabajar con un proyecto que ha sido realizado por otros desarrolladores no es tarea fácil, ya que requiere del estudio a fondo de este, tanto de la implementación de los módulos que lo componen, como de la estructura que se le ha dado. Además de esto, antes de poder empezar a desarrollar los incrementos que componen el trabajo realizado por nuestro grupo, hemos tenido que realizar un estudio previo del propio framework, dado que para la mayoría de los miembros del equipo era la primera vez que se enfrentaban a Django o incluso al lenguaje en el que está desarrollado, Python. A pesar de esto, tras realizar este estudio previo, hemos sabido desenvolvernos en el entorno, tanto en las herramientas de desarrollo y framework, como en lo que se refiere a la parte de gestión de la integración de continua.

* #### Módulo de Autenticación

En lo que se refiere al módulo en el que hemos trabajado, que se corresponde con la parte de autenticación en el sistema, todos hemos llegado a una misma conclusión. Lo realmente complicado de trabajar en este módulo, es depender de aplicaciones o librerías externas, dado que hay que realizar una configuración previa que dependerá del tipo de autenticación que deseemos implementar, por lo que habrá muchas variaciones entre los diferentes parámetros que estos sistemas requieren. A pesar de esto, muchas veces estos sistemas externos actúan como una caja negra, por lo que para poder conseguir el funcionamiento deseado, debes de implementar métodos intermediarios entre los diferentes estados por los que se pasa desde que el usuario introduce sus credenciales, hasta que en este contexto de decide, se vuelve a la página de votaciones una vez el usuario ya ha sido autenticado.

### Trabajo futuro

A continuación, vamos a proponer una posible que nos hemos planteado pero no hemos podido implementar por cuestiones de tiempo:

 ##### Panel de votaciones

Dado que [decide](https://github.com/wadobo/decide) se ha desarrollado con un vista a ser un proyecto educativo, tiene una interfaz de usuario limitada, centrándose en la eficiencia y simplicidad. Por ello, con objetivo de mejorar un poco la experiencia del usuario, hemos pensado que una posible mejora sería el ofrecer una vista a este dónde, tras loguearse en la plataforma, se le mostrasen de una forma visual las votaciones en las que puede participar, es decir, en las que este haya sido añadido en su correspondiente censo. Nosotros hemos dado el primer paso, creando una página de inicio donde se le permitirá al usuario registrarse en caso de que no tenga una cuenta creada en la plataforma, o con vistas al futuro, la opción de poder loguearse para posteriormente ser redirigido a este panel. Obviamente este vista tendría que ser "dinámica", actualizándose constantemente en caso de que se abriesen nuevas votaciones o ocultando aquellas votaciones en las que el usuario ya haya enviado su elección de respuesta.