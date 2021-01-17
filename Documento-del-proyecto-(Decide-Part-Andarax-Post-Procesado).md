## Resumen ejecutivo
El proyecto realizado consiste en realizar un incremento en el proyecto Decide, en concreto nuestro equipo se ha encargado de realizar un incremento en el módulo de post procesado, añadir que en nuestro caso hemos trabajado en conjunto a otros dos equipos, quienes se han encargado de realizar un incremento en los módulos de autenticación y votación. El proyecto base de decide ofrecido por la asignatura ([EGC](https://github.com/EGCETSII/decide)) consiste en una serie de módulos que, trabajando en equipo, ofrecen una plataforma de votos, por la cual un conjunto de usuarios registrados es capaz de participar en distintas votaciones, siempre que se encuentren registrados en el censo adecuado. Todo esto es capaz de gestionarlo el usuario registrado como administrador.

De forma resumida podemos establecer que nuestro incremento consiste en:
* **Aplicar paridad a los resultados**: en concreto se aplica paridad a los resultados del algoritmo de la ley de D'hont, siendo este el que asigna escaños y el más apto para aplicarle paridad, asignando los escaños de una opción de la forma más equilibrada posible entre hombres y mujeres.
* **Aplicar la ley de D'hont**: se trata de un algoritmo que asigna de forma proporcional unos escaños haciendo uso de los votos que recibe cada opción.
* **Aplicar el algoritmo de recuento borda**: se trata de un algoritmo el cual hace uso de un tipo en concreto de votación, la ordenada, la cual nos ofrece el orden de preferencia de las opciones de una votación de un usuario. Con ello el algoritmo nos devuelve una lista ordenada de mayor a menor en base a una puntuación, la cual se calcula de la siguiente manera: se asigna a cada posición de la respuesta ya ordenada unos puntos (para el primer puesto, el número de opciones, n, para la segunda, n-1, y así sucesivamente), se multiplican esos puntos por el número de votos que ha tenido cada opción en cada uno de los puestos, y por último agrupamos por opción y sumamos las cantidades obtenidas, para conocer la puntuación final de todas las opciones. 
* **Aplicar el algoritmo de mayoría absoluta**: consiste en un algoritmo el cual nos devuelve el ganador de una votación si alguna de las opciones posee más del 50% de los votos.
* **Aplicar el algoritmo de mayoría relativa**: se trata de una versión más compleja del algoritmo previo, la diferencia es que es capaz de ir eliminando las opciones menos votadas y de descontar sus votos del total, quedándonos al final la opción con más de l 50% de los votos.
* Soportar diferentes tipos de votación: lograr que el módulo de postprocesado sea capaz de procesar distintas votaciones, haciendo uso de los diversos algoritmos previos demostrando su versatilidad. 
* **Aplicar el algoritmo de Webster**: se trata de una versión similar al algoritmo de dhont, la diferencia es que los divisores utilizados en este caso son impares. Este método está diseñado para disminuir la función de prioridad de los partidos con más votos a medida que consiguen escaños, de una manera más drástica que en el caso de los divisores naturales. El método tiende a favorecer a los partidos con menor número de votantes.
* **Aplicar el algoritmo de votación por sustracción**: se trata de un tipo de votación en el que cada persona sigue teniendo un único voto, pero puede decidir si lo usa de forma aditiva, sumando el voto a otro partido, o de forma sustractiva, restandole un punto a otro partido. Este sistema de voto se ha planteado como una opción con mayor capacidad de definir los sentimientos de los votantes, lo que podría incrementar también la participación en las elecciones. Para conocer más sobre este sistema pinche aquí: [Voto sustractivo](https://es.wikipedia.org/wiki/Voto_sustractivo)
* **Aplicar el algoritmo de votación por la regla de hamilton**: se trata de un tipo de votación que se emplea para repartir los escaños. Con este método se comienza asignando a cada opción su cuota inferior. El resto de los escaños se van asignando uno a uno a las opciones cuya cuota tiene mayor resto decimal. Para conocer más sobre este sistema pinche aquí: [Regla hamilton](https://es.wikipedia.org/wiki/Regla_de_Hamilton)

Establecer que nuestro objetivo final es ofrecer un módulo de post procesado lo más versátil posible para que los equipos que trabajen con el módulo de votación, cuenten con numerosas opciones para crear diversas votaciones.

Hemos usado otras herramientas para la integración continua con otros equipos (Travis CI) y el análisis de la calidad del código (Codacy CI), detalladas más adelante. Estas herramientas además están preparadas para analizar automáticamente cada push hecho a nuestro repositorio, así podremos asegurar la integridad del repositorio durante el desarrollo. Además se ha utilizado el Projects ofrecido por GitHub para poder manejar nuestras Issues y organizar correctamente las tareas, 

Para entrar en más detalle respecto a los incrementos realizados por el resto de equipos, más adelantes se aportará la documentación de su incremento.


### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[González Lugo, Fco. Javier](https://github.com/fragonlug) | 65 | 15 | 474 | 14 | 18 | Algortimos de ley de D'Hont, mayoría relativa y mayoría absoluta, junto a tests.
[Laso Escot, María](https://github.com/marlasesc) | 65 | 14 | 1450 | 11 | 7 | Implementación de algoritmo de mayoría relativa y absoluta, con sus pruebas correspondientes.
[González Fernández, Alfonso](https://github.com/alfgonfer) | 60 | 14 | 303 | 5 | 6 | Implementación de algoritmo de recuento borda, webster, implementación de pruebas e integración con módulo de votación
[Salas Castizo, Rafael](https://github.com/rafsalcas1) | 60 | 23 | 344 | 10 | 5 | Implementación de los algoritmos de webster, recuento de borda y regla de hamilton, e implementación de pruebas.
[Solís García, Javier](https://github.com/javsolgar) | 60 | 22 | 386 | 11 | 6 | Ley de d'Hont, algoritmo sustracción y sus correspondientes pruebas
[Rosado Barrera, Antonio](https://github.com/antrosbarDP) | 60 | 3 | 280 | 3 | 5 | Implmentación de algoritmo para establecer paridad de género con sus test correspondientes
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

La aportación de **Fco. Javier González Lugo** queda reflejada en el siguiente enlace [Issues](https://github.com/decide-part-andarax-2/decide/issues?q=assignee%3Afragonlug+), donde se encuentran todas las issues en las que ha participado, incluyendo en estas en las características desarrolladas. Y los commits realizados quedan reflejados en el siguiente enlace: [Commits](https://github.com/decide-part-andarax-3/decide/commits?author=fragonlug), añadir que los commits [1](https://github.com/decide-part-andarax-3/decide/commit/bd346836be95c7762bd89a17bb4ff5d7f958bec1), [2](https://github.com/decide-part-andarax-3/decide/commit/f3f056d642248ec34390edfe4b267663b5a0c250) y [3](https://github.com/decide-part-andarax-3/decide/commit/4852c613269ebc3df94d5507a8497e83a27d64ae), aún estando asociados a mi compañera, me corresponden a mi ya que han estado originados por un fallo a la hora de configurar git en local. Mencionar que con las horas dedicadas, se podría haber desarrollado mucho más, pero gran parte de este tiempo ha sido dedicado a resolver problemas del entorno y herramientas, junto a apoyar al resto de compañeros.

La aportación de **María Laso Escot** queda reflejada en el siguiente enlace [Issues](https://github.com/decide-part-andarax-2/decide/issues?q=assignee%3Amarlasesc), donde se encuentran todas las issues en las que ha participado y en estas [Issues](https://github.com/decide-part-andarax-3/decide/issues?q=is%3Aissue+author%3Amarlasesc) las que han sido creadas por mí, incluyendo en estas en las características desarrolladas y también todos los [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=marlasesc) que ha realizado. En esos commits no se incluyen los realizados para implementar la prueba de vista, ni tampoco en la que se comprueba el correcto funcionamiento de las pruebas de carga, pues una incidencia sigue abierta debido a que pertenece a otro módulo, [Commits que no se encuentran en develop](https://github.com/decide-part-andarax-3/decide/commits/postproc-carga?author=marlasesc). En cuanto a las pruebas de carga se ha considerado que no es viable realizarlas pues nuestra función principal es realizar Tally de una votación, pero esta función sólo se puede realizar una vez satisfactoriamente. Por tanto, las pruebas de carga producirían un error 400 sobre una votación en la que ya se ha realizado el Tally. El desarrollo podría haber sido mayor según las horas indicadas, pero gran parte de ese tiempo de ha empleado en en resolver problemas del entorno y herramientas y ayudar al resto de compañeros.

La aportación de **Rafael Salas Castizo**  queda reflejada en el siguiente enlace [Issues](https://github.com/decide-part-andarax-3/decide/issues?q=is%3Aissue+author%3Arafsalcas1+) aquellas issues que son mías y en este otro en las que he participado [Issues](https://github.com/decide-part-andarax-3/decide/issues?q=is%3Aissue+assignee%3Arafsalcas1+), donde se encuentran todas las issues en las que ha participado, incluyendo en estas en las características desarrolladas y también todos los [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=rafsalcas1) que ha realizado, además ha realizado dos commits más en la rama de postproc-borda que no se ven reflejados en esos commits porque se han subido con los nombres de root y rafsalcas1 estos dos commits en vez de con el usuario git [Commits](https://github.com/decide-part-andarax-3/decide/commits/postproc-borda), los demás commits si están todos incluidos en ese enlace.

La aportación de **Alfonso González Fernández** queda reflejada en el siguiente enlace [Issues](https://github.com/decide-part-andarax-3/decide/issues?q=is%3Aissue+assignee%3Aalfgonfer+), donde se encuentran todas las issues en las que ha participado. Para ver las que ha creado él, pinche en este [enlace](https://github.com/decide-part-andarax-3/decide/issues?q=is%3Aissue+author%3Aalfgonfer+). Los commits realizados por este miembro se encuentran aquí: [commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=alfgonfer). En las horas que ha dedicado se podría haber desarrollado más, pero parte de esas horas fueron invertidas en la integración con votación, donde el encargado de escribir el código y realizar por tanto la mayor parte de los commits fue un miembro de ese módulo.

La aportación de **Antonio Rosado Barrera** queda reflejada en el siguiente enlace [Issues](https://github.com/decide-part-andarax-3/decide/issues?q=is%3Aissue+assignee%3AantrosbarDP), donde se encuentran todas las issues en las que ha participado, incluyendo en estas en las características desarrolladas y también todos los [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=antrosbar) que ha realizado.

La aportación de **Javier Solís García** queda reflejada en el siguiente enlace [Issues](https://github.com/decide-part-andarax-3/decide/projects/2?card_filter_query=assignee%3Ajavsolgar), donde se encuentra todas las issues en las que ha participado. En concreto, se ha encargado de la implementación del algoritmo de d'Hont, del algoritmo de sustracción, de las pruebas de cada algoritmo y de la configuración de Travis para aceptar pruebas automáticas de selenium. Los commits que ha realizado se pueden ver en [Commits](https://github.com/decide-part-andarax-2/decide/commits/develop?author=javsolgar).

### Integración con otros equipos

* [Decide Part Andarax Votaciones](https://github.com/decide-part-andarax-2/decide/wiki/Portada-(Decide-Part-Andarax-Votaciones)): con este equipo ha sido con el que más nos hemos podido integrar con lo que respecta a código y funcionalidades, en concreto la integración entre ambos módulos surge debido a que su módulo es el encargado de enviarnos los datos a procesar y hemos trabajado en conjunto para ofrecer un selector en la creación de las votaciones para escoger el algoritmo que se quiere usar, lamentablemente no se ha contemplado escoger los algoritmos que más modificación requieren en el módulo de votaciones. También nos integramos con este módulo para la realización de un tipo de algoritmo, en concreto del recuento borda, en las que las opciones no son iguales que en el resto de votaciones. Para esto, decidimos entre ambos módulos un modelo común a seguir en el formato en el que se enviarían los datos, e hicimos ciertas correcciones y actualizaciones para que al crear una de estas votaciones distintas todo siguiese el funcionamiento esperado.
* [Decide Part Andarax Autenticación](https://github.com/decide-part-andarax-2/decide/wiki/Portada-(Decide-Part-Andarax-Autenticaci%C3%B3n)): debido a la naturaleza del modulo de autenticación, no ha habido integración directa entre ambos módulos más allá de que siempre esta presente la opción de login en la página, reservando la integración entre equipos a un aspecto más de organización.

La integración entre equipos se ha dado en gran medida en la organización entre los numerosos miembros, mostrando en el diario del equipo las reuniones donde establecemos decisiones importantes para todos los equipos. Además que, siempre ha habido una comunicación fluida entre los miembros de los equipos para asegurar la correcta evolución del proyecto pero, debido a la emergencia sanitaria, esta comunicación se ha realizado de forma telemática para asegurar la salud de los miembros del equipo.

### Descripción del sistema
A continuación se expondrá en detalle tanto el concepto a implementar como su desarrollo.

El algoritmo de mayoría relativa consiste en un tipo de votación que escoge al ganador con la mayoría de votos, existiendo dos tipos: bipolar y múltiple. En el caso de bipolar únicamente nos encontramos con dos opciones, pudiendo votar a favor, en contra o abstenerse, saliendo ganador la opción con más de la mitad de los votos. Para el caso de múltiple, contamos con numerosas opciones y sus votos correspondientes, si una de estas opciones cuentan con más de la mitad de los votos, sale ganadora, pero si ninguna lo logra entraremos en un bucle que consiste en la eliminación de la opción menos votada, descontar sus votos del total y comprobamos nuevamente, esto continuará hasta que una de las opciones cuente con más de la mayoría de los votos. Mas información [aquí](https://es.wikipedia.org/wiki/Principio_de_mayor%C3%ADa_simple).

Hablando sobre la implementación del algoritmo de mayoría relativa, lo podemos encontrar en la función de relativa(), siguiendo la explicación previa respecto al funcionamiento del algoritmo, este recibe las opciones de la votación con sus nombres, identificadores y votos correspondientes, se le añade un nuevo parámetro 'postproc' a cero y aprovechamos ese instante para recabar el número total de votos. Una vez tenemos la lista, mientras que queden dos o más opciones, iremos comprobando que porcentaje de los votos tiene cada opción, si supera más de la mitad de los votos, se cambia su valor de 'postpoc' a uno, indicando la opción ganadora, pero si ninguna supera ese margen, obtenemos la opción menos votada, la eliminamos de la lista y descontamos sus votos del total. Al final, la función nos devolverá dos opciones, la ganadora y la que sería la segunda opción más votada.

El algoritmo de mayoría absoluta es un tipo de votación en la que para que haya un ganador, éste necesita obtener más del cincuenta porciento de los votos. Como en el algoritmo de mayoría relativa puede ser tanto bipolar como múltiple. Sea como sea la votación, si alguno de los participantes no ha conseguido un porcentaje mayor al cincuenta porciento se considerara que la votación no ha sido satisfactoria y haría falta repetirla si se quieren conseguir un ganador. Más información [aquí](https://es.wikipedia.org/wiki/Mayor%C3%ADa_absoluta).

En cuanto a la implementación del algoritmo de de mayoría absoluta, que se encuentra en la función absoluta(). El algoritmo recibe las opciones de la votación con sus nombres, identificadores y votos correspondientes, se le añade un nuevo parámetro 'postproc' a cero para indicar que ninguno es el ganador. Ya obtenido los datos si estos tienen más de dos opciones se buscara si alguno de ello ha obtenido más del cincuenta porciento y se le asignara al parámetro 'postproc' a uno, por lo cual es el ganador, si no lo hubiera sería necesario repetirla votación como se menciono hasta obtener un ganador. Por otro lado si sólo existe una opción, a esta se le asignara un uno a su parámetro 'postproc'.

El algoritmo de d'Hont es un método del promedio mayor, usado para asignar escaños y que es común mente usado en sistemas de representación proporcional, por ejemplo, en listas electorales. En este método se irá dividiendo de forma iterativa, mediante sucesivos divisores, los votos totales obtenidos por cada una de las opciones participantes, de forma que en cada iteración se le asignará el escaño a la opción con mayor cociente. Para conocer más de la ley de d'Hont pinche: [aquí](https://es.wikipedia.org/wiki/Sistema_D%27Hondt).

En cuanto a la implementación del algoritmo de d'Hont se encuentra en la función dhont(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo repartirá los escaños según los pasos definidos en el algoritmo de [d'Hont](https://es.wikipedia.org/wiki/Sistema_D%27Hondt), y una vez obtenidos los resultados, el algoritmo responderá con un una lista de diccionarios, en la que vendrán las opciones por el número de escaños obtenidos. El diccionario de cada opción contendrá su nombre, su número, el número de votos y el número de escaños obtenidos, que estará definido en la variable 'postproc'.

El algoritmo de paridad consiste en una función que aplica paridad de género a los resultados de una votación tipo D'Hont. Para ello se hace necesario que cada opción incluya una lista de candidatos, y cada uno de estos candidatos debe tener un género asociado. Entonces el algoritmo asegura que en los resultados haya un número igual de hombres y mujeres en la medida que sea posible, creando una lista extra con los candidatos de cada opción que han conseguido escaños.

En cuanto a la implementación, el algoritmo se ha creado mediante dos funciones. La primera, llamada paridad(), recibe como parámetros una lista de candidatos 'candidates' y un número de escaños 'seats'. En primer lugar, separa a los candidatos en dos listas distintas en función del género, determinado por el atributo 'gender', que puede tener valor 'H' para hombres o 'M' para mujeres. Las listas se llaman 'men' y 'women'. Luego, dependiendo de si el primer candidato es hombre a mujer, va añadiendo a una lista seated candidatos de cada género intermitente siempre que los halla, hasta que el número de elementos de la lista seated sea igual a los escaños, determinados por el parámetro seats. Esta función devuelve la lista seated. La segunda función es aplicarParidad(), que recibe los resultados de una votación D'hont (una lista de opciones ordenadas por votos, en el que atributo 'postrpoc' de cada elemento determina el número de escaños obtenidos), y aplica a cada elemento la función anterior, pasando como parámetros los atributos 'candidates' para los candidatos y 'seat' para los escaños. Lo que se devuelve finalmente es la misma lista results, pero cada elemento tendrá un campo más, 'seated', con la lista ordenada de candidatos que han conseguido escaños.  

El algoritmo de recuento borda es un sistema de proceso electoral en el que las votaciones se realizan mediante la ordenación por preferencia de las distintas opciones sobre las que se le pregunta, en vez de únicamente decantarse por una de las opciones. Es útil para evitar resultados en los que la mayoría de votantes, por diferentes motivos, se decante por una opción, como es el caso de el problema de el hospital y las ciudades. Para ver más información sobre este ejemplo y sobre el recuento borda pinche [aquí](https://es.wikipedia.org/wiki/Recuento_Borda)

Sobre la implementación del algoritmo de recuento borda, empieza con la integración con el módulo de votación para elegir el formato de los datos que se iban a mandar después de hacer el tally. Después de esto, hicimos un selector para el "votingType", es decir, el tipo de votación que se creaba, asociándose ésta con uno de los algoritmos que habíamos creado para postprocesar los datos. Para el caso del recuento borda, la condición era que el parámetro "order_options" no estuviera vacío, en cuyo caso se asignaba el tipo de votación "BORDA". Podíamos usar esa condición ya que es el único método que requería de "order_options", los demás solo necesitan opciones normales. En cuanto al código, se encuentra en la función con su mismo nombre. Para acceder a esta función, el parámetro "type" del "data" debe ser "BORDA", que ya hemos comentado cómo se establece, y la longitud del parámetro "order_options", que es donde se encuentras los resultados de las votaciones, tiene que ser mayor que 0. El método "borda(self, order_options)" recibe como parámetro esas opciones ordenadas que contiene una lista de diccionarios con los nombres, identificadores, posición y votos para cada opción, es decir, con 3 opciones recibiríamos 3*3 líneas en order_options. Por tanto, para dar el resultado, haremos que solo aparezcan una ocurrencia por opción, de manera que para 3 opciones, tengamos 3 líneas en la salida, una por opción. Para calcular las puntuaciones vamos a explicarlo con la "Opción1", y será aplicable al resto de opciones. Se multiplicarán los votos de Opción1 en primera posición (es decir, el número de personas que lo han puesto en primera posición) por n, siendo n el número total de opciones. A ese número obtenido se le sumará los votos de Opción1 en segunda posición multiplicados por n-1, y así sucesivamente. La puntuación final de cada opción se almacena en la variable "postproc" que añadimos al diccionario. Para la salida, ordenaremos las opciones de mayor a menor atendiendo a esa nueva variable. 

El algoritmo de Webster es un método similar al de d'Hont, varía en los divisores que emplea al asignar escaños, este algoritmo hace uso de divisores impares a diferencia del algoritmo de d'Hont. Este método está diseñado para disminuir la función de prioridad de los partidos con más votos a medida que consiguen escaños, de una manera más drástica que en el caso de los divisores naturales. El método tiende a favorecer a los partidos con menor número de votantes. Para conocer más sobre el método Webster pinche: [aquí](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB).

En cuanto a su implementación, se encuentra en la función webster(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo repartirá los escaños según los pasos definidos en el algoritmo de [Webster](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB), y una vez obtenidos los resultados, el algoritmo responderá con un una lista de diccionarios, en la que vendrán las opciones por el número de escaños obtenidos. El diccionario de cada opción contendrá su nombre, su número, el número de votos y el número de escaños obtenidos, que estará definido en la variable 'postproc'.

El algoritmo de voto por sustracción permite la realización de votos sustractivos, votos que restarán a los partidos elegidos. Este tipo de votación ha sido diseñada como una alternativa a las votaciones aditivas que se utilizan en las democracias actuales, ya que este método permitiría representar de una mejor forma los pensamientos de los votantes. Este tipo de voto podría aumentar la participación de la población en las elececciones, ya que habría más personas que podrían representar sus pensamientos gracias a este nuevo sistema. Este sistema de voto se ha implementado junto al algoritmo de la d'Hont, dandole a este la opción votar sustractivamente. Para conocer más sobre este sistema pinche aquí: [Voto sustractivo](https://es.wikipedia.org/wiki/Voto_sustractivo)

En cuanto a su implementación, se encuentra en la función subtrac(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo calculará cual es la cantidad de votos finales de cada opción, es decir, sumará y restará los votos a cada opción según los resultados que hayan obtenido en las elecciones. Tras esto, el algoritmo llamara a la función dhont(), a la cuál le pasará la variable seats y la suma final de cada opción en la variable options. Finalmente, será la función dhont() la encargada de generar el resultado final de las elecciones.

El algoritmo de Hamilton es un método similar al de d'Hont y webster dónde se hace el reparto de unos escaños, sin embargo en esta método se calcula a cada una de las opciones una cuota según la cantidad de votos que han obtenido y se multiplica por los escaños totales, obteniendo así la cantidad de escaños que obtiene esta opción. Para conocer más sobre el método Hamilton pinche: [aquí](https://es.wikipedia.org/wiki/Regla_de_Hamilton).

En cuanto a su implementación, se encuentra en la función hamilton(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo repartirá los escaños según los pasos definidos en el algoritmo de [Hamilton](https://es.wikipedia.org/wiki/Regla_de_Hamilton), y una vez obtenidos los resultados, el algoritmo responderá con un una lista de diccionarios, en la que vendrán las opciones por el número de escaños obtenidos. El diccionario de cada opción contendrá su nombre, su número, el número de votos y el número de escaños obtenidos, que estará definido en la variable 'postproc'.

Cambios que se han desarrollado para el proyecto:

1. Aplicar paridad a los resultados.

2. Aplicar la ley d’Hondt.

3. Aplicar el algoritmo de mayoría relativa.

4. Aplicar el algoritmo de recuento borda.

5. Aplicar el algoritmo de mayoría absoluta.

6. Aplicar el algoritmo de webster.

7. Aplicar el algoritmo de substracción.

8. Aplicar el algoritmo de hamilton.

9. Soportar diferentes tipos de votación: el módulo de postprocesado dispone de las opciones de votación según la ley D’Hondt (con o sin paridad), algoritmo de mayoría relativa, absoluta, de recuento borda y votación por substracción.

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

La última parte para finalizar la preparación del entorno es la configurar la carpeta compartida. Para ello se entra en la configuración de la máquina virtual en el apartado de Carpetas Compartidas y se añade una nueva, colocando la dirección que va a tener en el sistema anfitrión y el punto de montaje en la máquina. También se debe dejar marcada la opción de Automontar.

Una vez hecho esto se arranca la máquina y se ejecutan los siguientes comandos:

* `sudo apt-get update`
* `sudo apt-get install virtualbox-guest-dkms`
* `sudo apt-get install virtualbox-guest-utils`

En este comando se debe especificar el usuario, como ejemplo utilizamos egc:

* `usermod -aG vboxsf egc`
* `reboot`

Y ya estaría preparado el entorno para el desarrollo.

**Instalación de Decide**

A partir de este punto la configuración es valida tanto para la máquina virtual como las particiones con el sistema Ubuntu 20.4. En primer lugar se creará un entorno virtual de python. Para ello se ejecutaran los siguientes comandos, primero instalando Python y la base de datos a emplear.

* `sudo apt-get update`
* `sudo apt-get install python3 python3-venv python3-pip postgresql libpq-dev`
* `python3 -m venv <name>`

Para activar el entorno se ejecuta:

* `source <myenvname>/bin/activate`

Y para desactivarlo:

* `deactivate`

Se creara una carpeta donde se alojará el repositorio y procederemos a clonarlo.

* `git clone https://github.com/decide-part-andarax-2/decide.git`

Para poder ejecutarlo en local necesitaremos instalar los requerimientos especificados en requirement.txt.

* `pip install wheel`
* `pip install -r requirements.txt`

Ahora se configurará la base de datos creando el usuario y la base de datos, se puede colocar el usuario, contraseña, nombre de la base de datos que se deseé.

* `sudo su - postgres`
* `psql -c "create user decide with password 'complexpassword'"`
* `psql -c "create database decidedb owner decide"`
* `exit`, para poder salir de postgres

Para poder lanzar la aplicación necesitamos un archivo local_setting.py, por lo que se hará una copia el archivo local_setting.example.py y se cambiara lo siguiente:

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

Una vez guardados los cambios se ejecutará

* `python ./manage.py migrate`

Se crea un superuser con los datos que se solicitan tras ejecutar el siguiente comando: 

* `python ./manage.py createsuperuser`

Y se podra desplegar en local:

* `python ./manage.py runserver 0.0.0.0:8000`

**Instalación de entorno de pruebas**

Al haber distintos tipos de pruebas se necesita instalar una serie de dependencias, pero primero hay que hacer un pequeño cambio con el usuario para que pueda crear bases de datos.

* `sudo su - postgres`
* `psql -c "alter user decide createdb"`
* `exit`, para poder salir de postgres

El usuario que alteres debe ser el mismo que se creó anteriormente y se coloco en el local_setting.py.

Para ejecutar las pruebas de cobertura se necesitará:

* `pip install coverage`

Para ejecutar las pruebas de vistas se necesitará:

* `sudo apt install chromium-browser chromium-chromedriver`
* `pip install selenium`

Para ejecutar las pruebas de carga se necesitará:

* `pip install locust`
* `pip install requests`

Ya instaladas las dependencias se pueden ejecutar las pruebas, para ejecutar los dos primeros tipos de pruebas se deberá estar en la carpeta que contenga el archivo manage.py.

* `python ./manage.py test`, ejecutará todas las pruebas que contenga el proyecto.
* `python ./manage.py test <nombre-modulo>`, ejecutará sólo las pruebas que estén contenidas en el modulo indicado.

Para ejecutar las pruebas de carga se debe estar en la carpeta loadtest que debe contener un archivo locustfile.py que contienen las pruebas y se deberá poner el siguiente comando:

* `locust <nombre-prueba>`

Para ver los resultados de las pruebas de cobertura se tienen que ejecutar los siguientes comandos:

* `coverage run --source . ./manage.py test`, se lanza un análisis de cobertura sobre todos los test que existen sin incluir las bibliotecas.
* `coverage html`, así guardaremos un html con los resultados que se encontraran en el directorio `decide/htmlcov/index.html`.

**Despliegue en docker**

Primero se debe desinstalar versiones antiguas por si las hubiera.

* `sudo apt-get remove docker docker-engine docker.io containerd runc`

Instalamos las dependencias necesarias.

* `sudo apt-get update`
* `sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
`

Instalamos la llave de cifrado:

* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Añadimos el repositorio.

* `sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"`

Instalamos docker.

* `sudo apt-get update`
* `sudo apt-get install docker-ce docker-ce-cli containerd.io`

Instalamos docker-compose.

* `sudo apt-get install docker-compose`

Añadios nuestro usuario al grupo docker.

* `sudo usermod -aG docker $USER`

Reiniciamos la máquina para que los cambios tomen efecto, para probar que todo funciona ejecutamos el siguiente comando:

* `docker run hello-world`

Para realizar un despliegue en docker hay que seguir los siguientes comandos, pero primero hay que colocarse en la carpeta del proyecto llamada "docker":

* `docker-compose up`, para salir de él simplemente pulsamos Ctrl+C.

Y para pararlo completamente:

* `docker stop $(docker ps -a -q)`, con este comando se pararan todos los contenedores.

## Gestión de incidencias
En este apartado desarrollaremos los procesos que se deben seguir a la hora de gestionar las incidencias que surjan durante el desarrollo del proyecto, diferenciando entre internas y externas. En el primer caso, debe estar originado en nuestro módulo, mientras que en el segundo caso, debe de tener origen externo a nuestro equipo.

### Gestión de incidencias internas
A continuación se expondrá el proceso que se debe seguir para la creación de incidencias para añadir características por parte de un miembro del equipo:

1. Para poder crear la incidencia de este tipo, la característica debe ser referente a lo que se abarca de nuestro módulo.
2. A continuación nos dirigiremos al apartado de 'Projects', y nos dirigimos a nuestro proyecto, donde crearemos la issue, con un título que resuma la característica, con una descripción que defina la característica, se le añade la label 'enhancement' y se asigna a uno o varios de los miembros del equipo.
3. Se procederá a crear una rama a raíz de 'develop', nombrándola tal que 'postproc-característica', y el equipo comenzará a trabajar en dicha rama.
4. Tras desarrollar el algoritmo, se realizará un commit, resumiendo en el mensaje lo realizado en este y Travis se asegurará que no se rompe la integridad del repositorio.
5. Tras esto, el equipo se hará cargo de abrir una nueva incidencia, indicando que se van a realizar las pruebas de esta característica, añadiendo la label 'test' y asignándola a las personas a cargo del desarrollo de la característica.
6. Se vuelve a la misma rama, comenzado a realizar los tests pertinentes, realizando el commit, volviéndose a comprobar la integridad con Travis.
7. Una vez hecho, se realizará la pull request siguiendo la plantilla establecida, cerrando las issues relacionadas y quedando resuelta la incidencia.

Dicho proceso se puede observar en las siguientes issues sobre la implementación de la ley de D'hont: [Issue característica](https://github.com/decide-part-andarax-2/decide/issues/2) y [Isuue tests](https://github.com/decide-part-andarax-2/decide/issues/5). En dichas issues observamos que ha creado una issue entorno a la característica, indicando que se desea desarrollar, con la label 'enhancement' y unos miembros asignados. Posteriormente se crea la issue de los tests de dicha característica, con la label 'test' y repitiendo los miembros asignados. Ambas se cierran tras realizar la [pull request](https://github.com/decide-part-andarax-2/decide/pull/14).

A continuación se expondrá el proceso que se debe seguir para lograr resolver los problemas encontrados durante el desarrollo de nuestro módulo:

1. Para poder crear la incidencia de este tipo, el problema debe de estar originado en nuestro módulo, sin afectar al resto del proyecto.
2. A continuación nos dirigiremos al apartado 'Issues' del repositorio en GitHub, generando aquí la issue sobre nuestro problema, avisando por los canales de comunicación al equipo.
3. El contenido de la issue debe de seguir esta estructura: resumen del problema, cómo replicar dicho problema y finalmente indicar la posible fuente del problema. Además se les debe asignar esta issue a quienes estuvieron desarrollando la característica problemática, junto a la label 'bug'.
4. Se creará una nueva rama si se ha hecho merge con develop, sino se podrá trabajar en la propia rama de la característica problemática.
5. Cuando las personas logren resolver el problema, deben dirigirse a la issue en cuestión e indicar los cambios realizados para resolver el problema, quienes han estado involucrados en la solución y los commits que reflejan estos cambios. Además, se avisará al resto del equipo a través de los canales de comunicación definidos.
6. Finalmente se cierra la issue una vez resuelto el problema. 

Dicho proceso lo podemos ver reflejado en la siguiente [incidencia ](https://github.com/decide-part-andarax/decide/issues/32). En esta issue podemos observar que se ha encontrado un fallo del algoritmo de mayoría relativa durante la ejecución de los tests, indicando como replicar el problema y la posible fuente del problema. Se añade la label 'bug' y se les asigna a las personas involucradas en el desarrollo del algoritmo, posteriormente se añade el comentario indicando como se ha solucionado el problema y los commits donde se refleja la solución.

Para las incidencias referentes a la documentación:

1. Para poder crear la incidencia de este tipo, la documentación debe ser desarrollada entorno de nuestro equipo.
2. A continuación nos dirigiremos al apartado de 'Projects', y nos dirigimos a nuestro proyecto, donde crearemos la issue, con un título que resuma la documentación a realizar, con una descripción que defina la documentación, se le añade la label 'documentation' y se asigna a uno o varios de los miembros del equipo.
3. Una vez realizada, podemos dar por cerrada la incidencia.

Dicha plantilla podemos verla aplicada en esta [Issue](https://github.com/decide-part-andarax-2/decide/issues/181), indicando que parte de la documentación se va a desarrollar, el miembro asignado y la label correspondiente, y cuando se acaba de realizar, se cierra.

### Gestión de incidencias externas
A continuación se expondrá el proceso que se debe seguir para la creación de incidencias para añadir características por parte externa al equipo:

1. Para poder crear la incidencia de este tipo, la característica debe ser referente a lo que se abarca de nuestro módulo.
2. A continuación nos dirigiremos al apartado de 'Projects', y nos dirigimos a nuestro proyecto, donde crearemos la issue, con un título que resuma la característica, con una descripción que defina la característica, se le añade la label 'enhancement' y se asigna a uno o varios de los miembros del equipo.
3. Se procederá a crear una rama a raíz de 'develop', nombrándola tal que 'postproc-característica', y el equipo comenzará a trabajar en dicha rama.
4. Tras desarrollar el algoritmo, se realizará un commit, resumiendo en el mensaje lo realizado en este y Travis se asegurará que no se rompe la integridad del repositorio.
5. Tras esto, el equipo se hará cargo de abrir una nueva incidencia, indicando que se van a realizar las pruebas de esta característica, añadiendo la label 'test' y asignándola a las personas a cargo del desarrollo de la característica.
6. Se vuelve a la misma rama, comenzado a realizar los tests pertinentes, realizando el commit, volviéndose a comprobar la integridad con Travis.
7. Una vez hecho, se realizará la pull request siguiendo la plantilla establecida, cerrando las issues relacionadas, respondiendo al solicitante y quedando resuelta la incidencia.

Este proceso no se ha presentado durante el desarrollo del proyecto, con lo que no podemos ofrecer una aplicación de esta.

A continuación se expondrá el proceso que se debe seguir para lograr resolver los problemas encontrados durante el desarrollo de nuestro módulo, pero que dicho problema esté relacionado con módulos externos al nuestro o que recibimos un aviso externo de un fallo nuestro:

1. Para poder crear la incidencia de este tipo, el problema debe de estar relacionado con nuestro módulo pero estando originado en un módulo externo.
2. A continuación nos dirigiremos al apartado 'Issues' del repositorio en GitHub, generando aquí la issue sobre nuestro problema, avisando por los canales de comunicación al conjunto de equipos.
3. El contenido de la issue debe de seguir esta estructura: resumen del problema, cómo replicar dicho problema y finalmente indicar la posible fuente del problema. Además se les debe asignar esta issue a quienes estuvieron desarrollando la característica problemática, junto a la label 'bug'. En caso de desconocer el origen directo del problema, se le asignará a los coordinadores del módulo problemático para que gestionen el problema.
4. Cuando las personas logren resolver el problema, deben dirigirse a la issue en cuestión e indicar los cambios realizados para resolver el problema, quienes han estado involucrados en la solución y los commits que reflejan estos cambios. Además, se avisará al resto del equipo a través de los canales de comunicación definidos.
5. Finalmente se cierra la issue una vez resuelto el problema. 

Un caso se puede observar en esta [Issue](https://github.com/decide-part-andarax-2/decide/issues/178), referente a un fallo del módulo de booth, describiendo el problema, los pasos a seguir, con la label 'bug' y un posible origen del fallo, en este caso no se encuentran más personas asignadas ya que no hay un equipo a cargo de dicho módulo. 

## Gestión del código fuente
### Herramientas utilizadas
Hemos usado [Github](https://github.com/) para alojar el proyecto, usando [Git](https://git-scm.com/) como sistema de control de versiones. Para la edición del texto, hemos usado distintos entornos, como [Visual Studio Code](https://code.visualstudio.com/) o [PyCharm](https://www.jetbrains.com/es-es/pycharm/), dependiendo de las preferencias de cada uno de los miembros.

### Organización del repositorio
Para llevar a cabo la gestión del código se decidió en su día organizarlo de la siguiente manera:

A parte de la rama master, hay otra rama principal, develop, que es compartida por todos los subgrupos del repositorio decide-part-andarax. Solo se trabajará sobre ésta si se ha consultado previamente con todos los miembros del repositorio, no solo del subgrupo, y éstos dan su aprobación, y será para llevar a cabo acciones relacionada con la configuración de otras herramientas, como Travis.

Dentro del repositorio hay tres proyectos distintos con sus respectivas issues para cada uno de los subgrupos. Éstos son gestionados por los miembros de cada subgrupo, que deben otorgarle a cada issue un título, una descripción (si procede) la persona o personas encargadas de llevarla a cabo y una etiqueta para saber por qué se ha creado. Aquí la vista de los tres [projects](https://github.com/decide-part-andarax/decide/projects) y de una [issue](https://github.com/decide-part-andarax/decide/issues/3).

Para llevar a cabo las funcionalidades sobre el proyecto, se sacarán las ramas de la rama develop, adoptando la siguiente nomenclatura que fue consensuada en su momento: "nombreMódulo-nombreIncremento", donde "nombreMódulo" es el nombre del módulo (voting, authentication, postproc) y "nombreIncremento" serán una o dos palabras que reflejen el incremento que se va a llevar a cabo en esa rama. A excepción de esto, si dos módulos tienen que integrarse y quieren realizar pruebas, crearán una rama cuyo nombre será "nombreMódulo1-nombreMódulo2". Ejemplo de [rama normal](https://github.com/decide-part-andarax/decide/tree/postproc-borda) y de [rama de integración](https://github.com/decide-part-andarax/decide/tree/voting-postproc).

A la hora de hacer merge de las ramas creadas con develop, primero se deberán ejecutar todos los tests en local y comprobar que corren de manera satisfactoria, sin ocasionar nuevos errores. Si esto ocurre, podrá crear una pull request, en la que se deberá dar información de lo realizado en esa rama mediante un título y una breve descripción más explicativa donde se debe entrar en detalle de lo realizado, y en la que al final se incluya quién o quiénes han trabajado en esa rama usando la tecla "@" seguida del nombre de usuario de los miembros para acceder a sus perfiles, para que quede constancia. Aquí un ejemplo de una [pull request](https://github.com/decide-part-andarax/decide/pull/14).

Esta manera de organización ha sido llevada a cabo por todos los subgrupos de decide-part-andarax, por tanto, para nuestro subgrupo se aplica de la misma forma. La única diferencia con otros módulos ha sido que nosotros, decide-part-andarax-postprocesado ha realizado los tests sobre la misma rama de la funcionalidad, a diferencia de otros compañeros que han creado ramas para realizar los tests. Esto quiere decir que nosotros, antes de subir las implementaciones a la rama develop, ya estábamos probando que nuestros tests se ejecutasen bien en conjunto con los demás y asegurándonos de que la funcionalidad siguiera el comportamiento esperado. De esta manera nos evitábamos crear ramas adicionales y hacer el repositorio más simple.

Esta última indicación se podría romper en caso de haber hecho merge de una rama, si a posteriori alguno de los miembros descubre que falta algo, tanto en la implementación como algún caso de prueba, en vez de volver a reabrir esa rama, se creará otra en la que realizar los cambios, siguiendo la nomenclatura mostrada arriba. Una vez realizado los cambios pertinentes y asegurándose, como hemos mencionado anteriormente, que todas las pruebas pasen, se procederá a realizar la pull request y el posterior merge de esa rama con develop. Esto solo nos ha ocurrido una vez, por lo que hemos podido mantener el repositorio lo más simple posible. Aquí la [pull request](https://github.com/decide-part-andarax-3/decide/pull/173) asociada a este caso.

### Commits
Sobre los commits, se dejó un poco de libertad personal en cuanto a cuándo hacer commit, pero se estableció una nomenclatura en cuanto a la información que debía contener, acordando que debían tener un título en el que se reflejase lo realizado en ese commit. Esto incluye commits en los que se hayan tenido que corregir errores, hacer pequeñas adiciones a las funcionalidades o añadir métodos de pruebas. También se podían realizar (seguido de un push) en caso de estar trabajando en esa misma rama con otra persona para que ésta pudiera tener los cambios realizados hasta el momento. Al contrario que para el merge, no era necesario tener toda la funcionalidad perfectamente implementada para hacer los distintos commits, y tampoco había que dar una descripción detallada de lo realizado, siempre que con el título quedase bien reflejado.

[Commit normal](https://github.com/decide-part-andarax/decide/commit/ca07c6c34dc3b6705c04e5bbc0255a5a986bc3f5) : en este commit, realizado por el miembro de postprocesado Francisco Javier González, vemos como añade la opción de mayoría relativa para que pueda ser usada a la hora de procesar los datos de la votación. Es un commit realizado para añadir parte de un incremento.

[Commit corrigiendo errores](https://github.com/decide-part-andarax/decide/commit/1f64c06b6ad975151496cff307b33688a0a16683) : En este commit, realizado por el miembro Alfonso González, vemos como realiza corrige los errores necesarios para que las pruebas sobre el algoritmo de recuento borda funcionen de acuerdo al comportamiento esperado.

[Commit añadiendo tests](https://github.com/decide-part-andarax/decide/commit/630ae63db5e5d0554a4def24b6ec88d04da97f45) : Por último, en este commit realizado por el miembro del equipo Javier Solís vemos como añade un test sobre el algoritmo d'Hont en el que no se le pasan datos, y realiza los cambios necesarios para que funcione como se espera.

Como estos hay muchos commits más que, como hemos mencionado, podían ser realizados en cualquier momento por los miembros del equipo. Solo se exigía un título suficientemente descriptivo para que al leerlo pudiéramos saber los demás miembros los cambios que se habían realizado. 

Como se puede observar, todos los miembros del subgrupo de postprocesado han seguido las directrices expuestas para llevar a cabo todas sus labores.

### Gestión de la construcción e integración continua

Al tener la intención de realizar un proceso de desarrollo dónde estaríamos tres grupos de seis miembros cada uno involucrados implementamos un procedimiento de construcción e integración continua para poder evitar conflictos que pudieran aparecer por el trabajo conjunto de varios equipos con módulos distintos, ya que esto a su vez exige una buena coordinación. Por ello las razones que nos llevaron a establecer un procedimiento de construcción e integración continua fueron la automatización del proceso de despliegue y el proceso de ejecución, que nos ayudaría controlar e identificar los errores o conflictos que puedan aparecer mediante la ejecución de todas las pruebas necesarias. 
Por ello será necesaria la implementación de pruebas que nos ayuden a identificar esos errores simulando el entorno en el cual el proyecto va a estar sometido. También será necesario realizar un análisis y revisión del código para poder establecer una monotonía en la estructura y estética del código fuente y eliminar posibles líneas que aumenten su complejidad.

Para poder hacer efectivo todos estos objetivos marcados y poder hacer una buena implementación de un proceso de construcción e integración continua ha sido necesario la utilización de varias herramientas que faciliten este trabajo.

* **Travis CI**: Esta herramienta la emplearemos para ejecución de pruebas a medida que hacemos commits para poder identificar fallos en el nuevo código implementado por los miembros de los equipos en los commits o en las peticiones de merge entre las ramas, y así poder evitar conflictos. Podemos acceder a la documentación en este [enlace](https://docs.travis-ci.com/).

* **Codacy**: Esta herramienta se encarga en controlar la complejidad, legibilidad y líneas de código inutilizadas, y también controlar y supervisar que se cumplan estándares de codificación de código para supervisar la calidad del código. Esta herramienta se utilizará y ejecutará automáticamente cuando se haga merge sobre la rama master y la rama de desarrollo, develop. Esta herramienta nos facilitará el empleo de buenas prácticas y reducir la complejidad en el código fuente. Para obtener más información acerca de esta herramienta consultar este [enlace](https://docs.codacy.com/).

* **GitHub**: Esta herramienta se encarga del control de versiones sobre la que vamos a ir desarrollando todo el código fuente todos los miembros de los equipos de los distintos modulos. También servirá para hacer un seguimiento de las tareas que estén acabadas y por hacer, y quién o quienes tienen asignadas esas tareas haciendo uso de la pizarra de proyectos To do/In progress/Done. Para más información consultar este [enlace](https://docs.github.com/es).

* **Heroku**: Se trata de un servidor de despliegue de aplicaciones, que hemos elegido tanto por su flexibilidad como su uso gratuito como por la experiencia que tienen el equipo con él. Esta herramienta nos automatizará el proceso del despliegue. Podemos consultar más información [aquí](https://devcenter.heroku.com/).
 
Una vez explicadas las herramientas que vamos a utilizar para el proceso de construcción e integración continua el procedimiento que vamos a utilizar es el siguiente:

Cualquier miembro hará un commit en el repositorio de GitHub para incluir en el mismo los avances producidos por el mismo y quedando guardados en el repositorio.
Travis CI, al hacer commit, se encargará de comprobar al compilar de forma remota la aplicación, la iniciará y ejecutará todas las pruebas, tras esto Travis CI generará un informe para comprobar el estado del código implementado y si hay existencia de conflictos o errores. Además, se hará el despliegue automatizado, si procede por la rama en la que se ha producido el commit.
Por último Codacy hará un análisis de la calidad del código, y generará un informe detallado sobre la calidad del código implementado.
Por último si es necesario o se ha terminado o empezado una tarea deberá de cerrarse o mover de columna la issue correspondiente, para informar del estado de esa tarea al resto del equipo.

**Indicadores de calidad de código**

Cuando examinamos los criterios a tener en cuenta en la calidad del software que desarrollamos, nuestro equipo de desarrollo ha decidido tener en cuenta ciertos criterios y métricas, y el resultado obtenido del análisis de los procesos de integración continua se ve reflejado en los informes devueltos por las herramientas empleadas. Los criterios o indicadores de calidad de código que hemos tenido en cuenta son:

* **Código no usado**: eliminar completamente todo el código existente que no este en uso o haya quedado obsoleto a raíz de nuevas actualizaciones en el mismo. Mediante la herramienta Codacy el seguimiento y análisis del código mediante los informes que este elabora no va a tener una gran complejidad y dicho código duplicado podrá ser identificado y por tanto solucionado.
* **Código duplicado**: eliminar todo el código existente que este duplicado, facilitando su comprensión, eliminando por tanto todo el código sobrante cuyas funciones sean cumplidas por otro código existente. Mediante la herramienta de Codacy podremos observar la localización, mediante los informes que elabora mediante el análisis del código, e identificación del código que este duplicado.
* **Errores de código por pruebas**: gracias a la ejecución de las pruebas se podrá hacer un seguimiento y análisis de todo el código que va a ir siendo implementado en el proyecto, el equipo de desarrollo ha marcado una gran importancia al seguimiento de este criterio ya que será de ayuda, en el seguimiento de calidad y validación del nuevo código que es implementado en el proyecto, además de evitar posibles conflictos o errores que puedan aparecer y también ayudar a aumentar la calidad del código. Mediante la herramienta Travis CI, este seguimiento va a ser muy fácil de ejecutar y puede avisar de posibles errores que no se hayan contemplados en un primer momento.
* **Cobertura del código por tests**: mantener una cobertura mínima a la inicialmente obtenida, siendo la cobertura esperada o igual o mayor a la inicial. Este criterio facilitará el poder mantener una calidad en el código bastante alto ya que la búsqueda de una gran cobertura por parte de las pruebas, va a dar como resultado el poder evitar la aparición de posibles conflictos en el código al igual que posibles errores en el nuevo código implementado, además de restar complejidad al código, facilitando la tarea de comprensión del mismo y por tanto aumentando su calidad.
* **Complejidad del código**: mantener una complejidad adecuada del código, como mínimo mantener la complejidad ciclomática inicial, esta complejidad ciclomática hace referencia a mantener una complejidad lógica de un conjunto de posibles caminos independientes que puede tomar un programa en ejecución. Mediante los informes elaborados por Codacy, podremos hacer un análisis de dicha complejidad calculada pudiéndolo comparar con un valor inicial observando la desviación que esta toma. Con esto podremos ver si el código elaborado por el equipo de desarrollo cumplen las expectativas esperadas, o si podrían mejorarse. 
* **Issues**: estadísticas en las que se va a poder observar la evolución que va a tener del proyecto a lo largo de su ciclo de vida de desarrollo. También poder hacer un seguimiento del estado del código y como esta va a ir tomando forma a medida que se van implementando y terminando esas issues.

## Gestión de liberaciones, despliegue y entregas 

### Proceso definido para las liberaciones

En principio solo se contempla una única liberación, que se realizará a partir de la rama master una vez todos los incrementos funcionales de todos los grupos de decide-andarax estén operativos en la rama develop. Se espera que esto ocurra con suficiente antelación a la fecha establecida en el entregable M3. Solo entonces, y previamente a comprobar que no hay fallos, se mergeará la rama develop a master y, tras comprobar una vez más que no hay errores, se realizará la liberación 1.0.0-M3. 

También queda contemplada la posibilidad de que se realicen liberaciones posteriores en caso de que no se supere la defensa del M3, y por tanto se haga necesario otra entrega para el M4. En ese caso, el procedimiento a seguir será idéntico, es decir, todas las modificaciones se harán en ramas a partir de develop, y cuando todo este listo se mergeará a master y se hará un nuevo release.

En cuanto a la herramienta usada para las liberaciones, se ha elegido github por su facilidad de uso, especialmente al tratarse de un proyecto con integración continua. Para hacerla debemos ir a al área 'Releases' del repositorio y dar clic al botón de 'create new release'. A continuación se añadirá al nombre la versión, y la rama utilizar será siempre 'master'. 

Las liberaciones así realizadas se considerarán como versiones de prueba o alpha, y el público general siempre tendrá acceso gratuito a ellas. 



### Elección de la licencia de Software

Entre todos los grupos de decide-andarax se acordó que la licencia fuera AGPLv3 de tipo GNU, para mantenerla consistente con la licencia original de la aplicación decide. Se trata de una licencia de uso público, que permite copyleft, exime a los autores de responsabilidad y permit usar, estudiar, compartir y modificar el software con independencia de su uso, por lo que entedemos que es la más adecuada para un proyecto de carácter didáctico como el nuestro, ya que sería muy posible añadir incrementos extra a los nuestros. 


### Procesos definidos para el despliegue

Se han establecido tres formas distintas de despliegue, en coordinación con los grupos de decide-andarax. 

En primer lugar, el despliegue local, que se usa principalmente para desarrollo en cada rama. Dicho despliegue se realiza mediante un entorno virtual de python, en el cual se deben instalar los requisitos de decide contenidos en al archivo requiretements.txt. Además se debe levantar una base de datos con postgres y crear usuarios con los permisos correspondientes. También hay que modificar el archivo local-settings según sea necesario. Tras esto se pueden ejecutar las diversas opciones del archivo manage.py de decide.

En segundo lugar, el despliegue remoto se realizará mediante heroku. Para ello simplemente instalaremos heroku CLI en una de las máquinas del equipo y crearemos una aplicación en remoto de decide. A partir de ahí, toda la configuración puede realizarse desde la consola. 

En tercer lugar, como alternativa al despliegue local en entorno virtual, se establece también el despliegue en contenedores con docker. Para ello se usará el comando docker-compose y la configuración de docker que decide ya incluye por defecto.

### Proceso definido para las entregas

Las entregas se establecen en función del calendario de la asignatura. Se realizará una única entrega antes del 18 de Enero. Solo en caso de tener que presentarse al M4 se realizará una segunda entrega antes del 4 de Febrero. 

En las entregas, el código fuente estará disponible en el repositorio de decide-andarax, y la documentación correspondiente estará disponible en la wiki asociada a ese mismo repositorio

### Política de nombrado e identifiación de los entregables

Para nombrar los entregables, seguirán los mismos patrones descritos para las ramas y los releases. Es decir, cada entregable, se llamará decide-andarax-v X.0.0-MM, siendo X un número entero que empieza como uno e irá ascendiendo a medida que se hagan nuevos releases, si es que se hacen, y MM es el milestone correspondiente, M3 o M4.

## Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

El cambio que proponemos consiste en la implementación del algoritmo de Webster  modificado, siendo este una variante del ya implementado. Este cambio implica la realización de un nuevo algoritmo de postprocesado y hacer posible su selección en el archivo views.py, junto a la realización de nuevos tests comprobando el correcto funcionamiento de este.

El proceso que sigue esta propuesta es el siguiente:

1. Primero se realiza la creación de la Issue, indicando la que se desea implementar el algoritmo, entrando en más detalle en la descripción, se le establece la label 'enhancement' y se le asigna a uno o varios miembros del equipo de post procesado.
2. Se creará una nueva rama a raíz de 'develop' nombrándola de la siguiente forma: postproc-funcionalidad, en nuestro caso seria postproc-webstermod.
3. Posteriormente procederán a importarla en el entorno de desarrollo de los miembros a cargo, comenzado su desarrollo con el comando 'git clone URL_DEL_REPOSITORIO' y se cambiará a la rama con 'git fetch postproc-webstermod'.
4. A continuación el equipo comenzará a desarrollar el algoritmo, traduciendo el método [Webster Modificado](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB) a nuestro lenguaje y ofreciendo la posibilidad de ser seleccionado.
5. Tras acabar de desarrollar el algoritmo, se realizará un commit indicando que se ha desarrollado el algoritmo, con 'git add .' para añadir los cambios,'git commit - m "mensaje"' para realizar el commit y 'git push' para subirlo al repositorio, donde será analizado por Travis para asegurar que no se ha perturbado la integridad del equipo.
6. Sin cerrar la issue, el equipo abrirá y se asignará la issue indicando que se procede a realizar los tests pertinentes para asegurar que el algoritmo funciona correctamente.
7. En nuestro caso, realizaremos un par de tests de la API para asegurarnos que método devuelve lo correspondiente.
8. Una vez asegurado que el algoritmo se ha completado satisfactoriamente, se suben los tests, siguiendo los comandos previamente mencionados y siendo analizados nuevamente por Travis.
9. Con la nueva característica lista, se realiza una pull request con el contenido establecido.
10. Se comprueba que no se rompe la integridad del repositorio.
11. Nuestra característica ya está lista en 'develop' para una futura versión de 'master', donde se ejecutará Travis y desplegará la página en Heroku.

### Conclusiones y trabajo futuro

Para concluir esta documentación, podemos destacar diversos aspectos del desarrollo. En concreto, la dificultad de tomar un proyecto ya desarrollado, sin conocerlo previamente, generando confusión al comienzo pero que, tras dedicarle tiempo en prácticas como individualmente, hemos podido llegar a comprender su funcionamiento y de donde dirigirnos para poder completar los incrementos establecidos. Además, pese a no haberse podido integrarse de mayor manera con los equipos, resultó ser muy satisfactorio observar como, algoritmos desarrollados por el equipo, cumplen con su función establecida. Mencionar que el uso de plantillas y de llevar una metodología en común entre los equipos, ha facilitado de gran manera el desarrollo de las tareas y de localizarlas.

Sobre las mejoras en un futuro, nos gustaría poder resolver el problema existente con las pruebas de vistas, ya mencionado previamente y sobre todo nos gustaría lograr un mayor nivel de integración con el módulo de votaciones, modificando sus modelos para que acepten los campos necesarios para la ejecución del resto de algoritmos desarrollados, logrando así una versión de Decide mucho más diversa y competente a la hora de post procesar votaciones.