# **Reunión Nº1 – 17/10/2022 18:30**

## Orden del día: 

1. Crear un orden establecido para las reuniones 

2. Establecer requisitos Pilgrimfy 

3. Establecer uso wiki y GitHub 

4. Terminar la reunión y sacar conclusiones constructivas 

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

## Punto 1 ”Crear un orden establecido para las reuniones” 

Hemos creado un hábito para hacer las reuniones de forma híbrida (Presencial/online) los lunes a las 18:30. De forma excepcional, si fuere necesario cambiar la hora o el día de la reunión, añadiremos en el apartado de conformidad en la reunión en qué fecha y hora se ha realizado.

De esta manera, queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/33) este punto y podemos pasar con el siguiente el lunes 17 de octubre a las 18:49 horas 

## Punto 2 “Establecer requisitos Pilgrimfy”

Antes de la reunión, quedamos cada uno del equipo conformes, con leernos por nuestra cuenta el enunciado y sacar conclusiones. Esto ha conseguido que en la reunión nos hayamos encontrado con 6 archivos ".txt" que hemos podido comparar, poner en común y, así pues, dejar en claro los requisitos sin mayor problema. 

Los puntos a aclarar dentro de los requisitos han sido sobre todo con respecto al tema de si debiere haber uno o dos tipos de usuario dentro de la aplicación debido a que existe la manera de crear puntos de interés. Finalmente, lo resolvimos diciendo que simplemente habrá un usuario que pueda ser los dos tipos de usuario, siempre y cuando pueda acreditar que tiene o maneja ese punto de interés (Así añadiendo los números de cuenta, de facturación o lo que fuese necesario según el BOE del momento). 

Adjuntamos a continuación los requisitos acumulados. Esta lista no es evidentemente definitiva y está sujeta a cambios propuestos por el profesor: 

[Requisitos Funcionales - Documentación Proyecto](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Documentación-del-proyecto#requisitos-funcionales-pendientes-de-revisión). Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/32) este punto a las 18:55 horas del 17 de octubre. 

 

## Punto 3 “Establecer uso wiki y GitHub”

Para este punto, primero comprobamos que estuviéramos todos conformes y funcionales dentro del propio equipo de GitHub. Para ello creamos dos equipos puramente dichos; uno que sería el oficial y otro que sería el equipo en el que haríamos pruebas para comprobar si todos veíamos lo que subíamos y dar formato a lo que sería el trabajo final. 

Este trabajo venía hecho de antes de la reunión, pero queríamos dejar acta de ello en la reunión propiamente dicha pues lo creemos de suma importancia para entender la constancia del equipo con los commit que se van a suceder. 

Para la wiki del proyecto, planteamos los puntos base que la compondrán, pero decidimos ir haciéndolo a lo largo de la semana que se va a suceder, pues no tenemos mucha experiencia creando wikis de proyectos y queríamos ver algún ejemplo más para que resultase más vistoso, por ejemplo, nos gustaría tener una foto de equipo que añadir o una lista más detallada de entornos que vayamos a utilizar 

Con esto queda el apartado del wiki solucionado. Ahora solo queda terminar con el GitHub. 

Aclaramos que los commit de los documentos correspondientes a las reuniones (como éste) los subirá generalmente y salvo excepción, el secretario; y para este mismo motivo, era importante decidir quién sería el secretario. Por votación democrática queda definido como secretario Diego Cordero Contreras. 

Damos con esto [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/34) el punto de la reunión a las 19:07:38 horas del 17 de octubre del 2022

## Punto 4 ”Terminar la reunión y sacar conclusiones constructivas” 

Llegados a este punto, podríamos dar por concluida la sesión, pero, al ser la primera sesión (documentada), decidimos hablar sobre los puntos que nos habían parecido mejores y peores.

En este caso, a reunión ha tenido que ser online, y por ello mismo se ha perdido más tiempo del necesario ya solo por tener que conectarse. Por ello sabemos que debemos mejorar el sistema de quedar, hacerlo de forma más oficial. 

Finalizado a las 19:14 horas del 17 de octubre  

## Conformidad con la reunión 

Reunión realizada de 18:30 a 19:15 del 17 de octubre, con una duración de 45 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 


# **Reunión Nº2 – 08/11/2022 20:00**


## Orden del día:
1. Revisar el diagrama de casos de usos realizado
2. Comenzar desarrollo con PUD:
   * Supuestos
     * Costes
     * Horas 
   * Reparto
     * Horas casos de uso
     * Reparto de roles
   * Comienzo desarrollo de PUD
3. Sacar conclusiones y terminar reunión
    
## Asistentes:
* Alejandro Medina Valderas
* Carlos Fernández-Aparicio Margotón
* Juan Caravantes Algaba
* Rosa María Fernández-Baíllo Callejas
* Diego Cordero Contreras
* Mohamed Essalhi Ahamyan

## 1. Revisar el diagrama de casos de usos realizado

Primero hemos de revisar el diagrama de usos que hemos ido realizando antes de la reunión. Como tal primero comprobamos los casos de uso en la tabla mapeado a requisitos. Establecemos cual será el caso de uso que asentará la arquitectura base del proyecto, que en este caso hemos decidido que sea el caso de uso 2, que es el que implmenta que se den de alta negocios, rutas y sitiosd e interés. Sin este caso de uso implementado no tendría sentido por ejemplo valorar, consultar opiniones o incluso reservar en ningún sitio. En definitiva, con el caso de uso 2 vemos implementada la "BBDD" sobre la que el resto de casos de uso van a trabajar.

Una vez establecido que caso de uso va a ser el que establezca la línea base del proyecto, el que tiene prioridad 1, nos ponemos con la prioridad del resto de casos de uso. En este, los casos de uso que tienen prioridad 2, son el cdu 5 y cdu 7; y con prioridad 3 son el cdu 3 y el cdu 6; por último  el caso de uso 1, 4 y 8 prioridad 4.

Por último con los casos de uso, en orden de prioridad, hemos ido asignando a cada caso de uso una iteración.

[Finalizamos](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/35) este punto a las 20:47

## 2. Crear supuestos del pud

Comenzamos con la implmetnación del proyecto unificado de desarrollo, para ello, primero exponemos nuestros supuestos:

 * Costes
    * Asignaremos los costes en función del rol:
       * Analistas: 50€/hora
       * Diseñadores: 40€/hora
       * Implementador: 30€/hora
       * Tester: 25€/hora
 * Horarios
   * Días festivos, contamos únicmante hasta el día supeusto de entrega de proyecto:
      * 6 de Diciembre
      * 8 de Diciembre
      * No se trabaja los sábados y domingos
   * Horas
      * Se trabajan 5 horas al día
      * Se suponen únicamente días enteros, en caso de duda se redondeará hacia arriba
   * Roles
      * Cada empleado podrá tener un rol distinto en cada iteración, esto estará definido por una tabla que se adjuntará posteriormente.

Ahora asignamos las horas correspondientes a los casos de uso en cada fase:

Requisitos | Caso de Uso | Prioridad | Requisitos | Analisis | Diseño | Implementación | Pruebas
-- | -- | -- | -- | -- | -- | -- | --
1 | 1 | 4 | 5 | 10 | 5 | 20 | 5
2,3,6 | 2 | 1 | 10 | 15 | 10 | 25 | 10
5 | 3 | 3 | 5 | 10 | 10 | 20 | 5
17 | 4 | 4 | 5 | 10 | 5 | 15 | 5
14,15 | 5 | 2 | 10 | 20 | 15 | 25 | 10
13 | 6 | 3 | 10 | 15 | 10 | 15 | 5
7,8,9,10,11 | 7 | 2 | 15 | 20 | 20 | 35 | 10
4,12,16 | 8 | 4 | 10 | 15 | 10 | 30 | 10

Posteriormente hacemos el reparto de roles por interacción, para ello primero asignamos un número a cada empleado:

Empleado |  
-- | --
Rosa María | 1
Juan | 2
Mohamed | 3
Alejandro | 4
Carlos | 5
Diego | 6

A continuación realizamos el reparto de roles de manera que se repitan lo menos posible:


Iteraciones  | Requisitos | Análisis | Diseño | Implemantación | Pruebas
-- | -- | -- | -- | -- | --
It1 | 3 | 4 | 5 | 1,2 | 6
It2 | 6 | 3 | 4 | 5,1 | 2
It3 | 2 | 6 | 3 | 4,5 | 1
It4 | 1 | 2 | 6 | 3,4 | 5
It5 | 5 | 1 | 2 | 6,3 | 4
It6 | 4 | 5 | 1 | 2,6 | 3
It7 | 3 | 4 | 5 | 1,2 | 6
It8 | 6 | 3 | 4 | 5,1 | 2

El excel donde se encuentra todo lo correspondiente al pud, será subido a la documentación del proyecto, en artefactos.

Tenemos así ya preparado todo para realizar el proceso unificado de desarrollo.

No obstante, el día posterior al que realizamos esta reunión una tutoría, esperaremos confirmación de que todas las horas, requistos, cdu... para realziar el pud. Subimos de momento el excel sin terminar el desarrollo del pud.

Este punto queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/36) a las 21:25.

## 3. Sacar conclusiones y terminar reunión

Concluimos la reunión habiendo termiando el maepo de casos de requisitos a casos de uso, realizado el diagrama de casos de uso, hecho explícitos los supuestos del pud, repartido roles y horas; y comenzado como tal el PUD. Queda como trabajo pendiente completar/corregir lo que sea modificado en la tutoría del día 9 y terminar el pud en el espacio que tenemos entre reuniones con lo que hayamos cambiado.

[Concluímos](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/36) este punto y, por tanto, la reunión a las 21:34 

## Conformidad con la reunión 

Reunión realizada de 20:00 a 21:35 del 08 de Noviembre, con una duración de 1 hora y 35 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

# Reunión Nº3 – 18/11/2022 17:30

## Orden del día: 

1. Establecer nueva planificación

2. Añadir apartado versiones

3. Crear ramas correspondientes

4. Terminar la reunión y sacar conclusiones constructivas 

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

## 1. Establecer planificación
Habiendo tenido reuniones y comparando con otros trabajos, hemos decidido rehacer toda la planificación de cero. Actualizamos por tanto la documentación en la wiki y realizamos los commits [correspondientes](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/main/Iteraci%C3%B3n%200). También añadimos los costes que, por un error, no estaba añadido en el último archivo. Para ello realizamos otro commit, esta vez asignado a Carlos.

La estimación de horas qeuda finalmente así:

![image](https://user-images.githubusercontent.com/92685068/202765767-15f6b3b6-13a2-4f69-aa26-70b3466a0f15.png)

Tardaríamos en teoría por tanto 16 días, acabando el día 12 de Diciembre. Tenemos por tanto bastante margen para la iteración final.

Como este trabajo venía de antes, en la reunión solo hemos tenido que aprobar la nueva planificación y dar por finalizados los issues correspondientes. Pasamos pues al siguiente punto del día

Queda [terminado](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/5) este punto a las 18:05

## 2. Añadir apartado versiones
Hemos creado también antes de la reunión la especificación de las versiones, es decir, en que versión debería acabar implementado cada caso de uso y por tanto cada requisito funcional. Actualizamos por tanto [esta sección de la wiki](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Control-de-Versiones)

Creamos también los commits correpsondientes con los archivos que especifican esta información y los subimos a la iteración 0. Pasamos al siguiente punto del día.

Queda [terminado](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/16) este punto a las 18:25

## 3. Crear ramas correspondientes
Hemos creado en github las diferentes ramas necesarias, en este caso, las correspondientes a cada aplicación, y la de [iteración 1](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/it1/Iteraci%C3%B3n%200) y su [testing correspondientes](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/it1-testing). Una vez esté terminada ésta, procederemos con la creación de la rama de la iteración 2,3...

Sin mucho más que hacer en este punto, cerramos y pasamos al siguiente punto del día.

Queda [terminado](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/47) este punto a las 18:36

## 4. Cerrar issues pendientes
Quedaban ciertos issues pendientes de otras reuniones, como por ejemplo realizar los [grupos de trabajo](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Documentaci%C3%B3n-del-proyecto#componentes-y-roles), añadir los enlaces a nuestros linkedin dentro del [apartado de equipo](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Documentaci%C3%B3n-del-proyecto#componentes-y-roles) y otros más consultables [aquí](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues?q=is%3Aissue+is%3Aclosed)

Queda finalizado este punto a las 18:42

## 5.  Realización investigación creación de pull request con entornos tipo Gitkraken o git desktop

Para la facilitación de siguientes commits en las respectivas iteraciones de cada grupo de trabajo, hemos realizado una investigación sencilla de como realizar pull request, asignando como revisores a la presidenta o al secretario como revisores, de forma sencilla

Establecemos por defecto la realización de estos pull a partir de ahora desde las plataformas gitkraken o github desktop a partir de ahora.

Queda finalizado este punto a las 18:48

## 6. Conclusiones y finalización de reunión

En esta reunión hemos establecido definitivamente los tiempos y los costes estimados, de modo que ya podemos empezar a trabajr definitvamente en las iteraciones principales. A partir de ahora, las reuniones probablemente se harán conforme a las iteraciones y que hay que subir; pero las bases y la iteración 0 queda definitvamente concluido

Hemos, además, retocadoa aspectos a corregir de la wiki y realizado investigaciones acerca de github en otras plataformas, que nos harán más sencillo el tener que crear pull request desde otras ramas

En definitiva, podemos concluir que ha sido probablemente nuestra reunión más productiva hasta la fecha, donde lo más importante que hemos hecho ha sido finalizar la iteración 0

Queda concluido este punto a las 18:50

## Conformidad con la reunión 

Reunión realizada de 17:30 a 19:00 del 18 de Noviembre, con una duración de 1 hora y media, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

# Reunión Nº4 – 19/11/2022 10:00

## Orden del día: 

1. Establecer requisitos calidad
2. Establecer release plan
3. Establecer costes por iteración y terminar calendario
4. Esclarecer mejoras del nuevo plan con respecto al anterior
5. Crear issues anteriores reuniones 
6. Crear tabla de imputaciones
7. Termino de reunión y conclusiones

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

## 1.Establecer requisitos calidad

A la hora de la gestión de calidad, pensamos que para nuestra aplicación las características más importantes son:

* Adecuación funcional, creemos que es muy importante que nuestro software cumpla con todos los requisitos y se ejecute correctamente sin ningún tipo de error para el usuario. 

* Mantenibilidad, para su correcto funcionamiento durante un periodo de tiempo establecido por el contrato, para saber cuanto nos podría costar ampliar el proyecto y si nos llegaría a interesar ampliarlo o no por su capacidad de ser modificado.

* Seguridad, al tratarse nuestro software de una red social, consideramos muy importante la privacidad de los datos de cada usuario, pues es una aplicación donde probablemente se vaya a tratar con datos bancarios y personales.

Damos por [finalizado](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/29) este punto en la reunión, a las 10:35

## 2. Establecer release plan

En la reunión anterior nos olvidamos de poner este punto, pero resolvimos el tema subiendo documentación al respecto en la [iteración 0](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/main/Iteraci%C3%B3n%200) . El plan contará con tres fases:

* Versión Alfa: Publicada tras alcanzar el producto mínimo vital tras
acabar la fase de construcción, el día 13/12.
* Versión Beta: Publicada tras analizar y corregir los errores de la
versión beta durante la fase de transición, el día 14/12. Los usuarios nos
podrán seguir dando feedback sobre errores.
* Versión Final: Publicada al acabar la fase de transición donde todos los
errores tomados hasta el momento serán arreglados. Lanzada el día 19/12

Con esto [terminaríamos](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/13) el punto, que queda concluído a las 10:40

## 3. Establecer costes y calendario
Hemos tenido que añadir en el excel de la planificación los costes por iteración y completado el calendario. Esto es debido a que en la reunión anterior se nos olvidó poner este punto en el orden del día, y por tanto añadirlo en el excel. Al resubir el excel también hemos corregido el nombre anterior que tenía y no coincidía con lo establecido en el versionado, esto se ha corregido con un patch y ahora se llama Planificación_1.2.2.xlsx. 

Finalmente, en el calendario establecemos que la iteraciíón inicial finalizó ayer con la reunión, día 18 de Noviembre, y el resto de iteraciones antes de la final, terminarían el día 12 de Diciembre. La iteración final comenzará el 13 de Diciembre.

En esta iteración final nos centraremos en corregir fallos de la MVP y la beta, hasta el release final.

Queda [finalizado](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/20) el punto a las 11:16

## 4. Esclarecer mejoras del nuevo plan con respecto al anterior

Otro punto que se nos olvidó poner o comentar por lo menos en la reunión anterior, fue comentar el hecho como tal que nos llevó a cambiar la planificación.

En la planificación anterior no contemplábamos la estimación de tiempo por aplicaciones, directamente trabajábamos por grupos funcionales, mientras que en la nueva planificación consideramos primero el tiempo por aplicación y después lo agrupamos por grupos funcionales. Esto nos permite en todo momento saber que requisitos se ha implmentado para cada aplicación y saber que porcentaje llevamos de cada una.

También hemos modificado los grupos de trabajo. Antes estaba establecido que no hubiera parejas fijas, es decir, cada miembro del equipo trabaja una vez por rol, salvo en implentación, donde trabajaban dos personas a la vez que nunca eran las mismas. En esta nueva planificación hemos hecho que haya tres parejas de trabajo fijas, cada una se encarga en la misma iteración, de al menos un rol. En algunos casos ( ya que solo hay tres parejas y son cinco fases por iteración y cuatro roles) la misma pareja puede encargarse en la misma iteración de dos fases o incluso de tener dos roles distintos.

En la nueva planificación además, tenemos unas horas asignadas, y por tanto, un calendario más realista, ya que este finalzia antes de la fecha de entrega, tiene margen de error por si hubiere que realizar alguna modificación importante. 

También hemos modificado [los requisitos](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/main/Iteraci%C3%B3n%200)

Queda terminado este punto a las 11:47.

## 5. Crear issues anteriores reuniones 
En las primeras dos reuniones no entendíamos muy bien el funciomiento de los "Issues" de github, es por ello, que todo lo que en su momento cambiamos y/o añadimos, lo hemos creado en esta reunión como issue, con la etiqueta bug pues era un error no haberlo puesto antes, para un mejor seguimiento del proyecto. Estos issues serían **los que están entre el 31 y el 36**.

Uno de estos issue de ejemplo sería el [siguiente](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/34).

Queda concluído este punto a las 12:00

## 6. Crear tabla de imputaciones
En el excel de planificación, [iteración 0](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/main/Iteraci%C3%B3n%200), hemos creado la tabla de imputaciones para poder mantener el seguimiento activo de si las iteraciones se han completado a tiempo, y cada fase ha tenido el desarrollo estimado. 

Esta tabla, se actualizará con el resto de excel al final de cada iteración para saber si es necesario algún cambio en la planificación.

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/9) este punto a las 12:20.

## 7. Término de reunión y conclusiones
Esta ha sido, con diferencia, la reunión más larga mantenida hasta ahora. Esto ha sido debido a que, a pesar de que teníamos trabajo adelantado de la reunión mantenida ayer, ha habido que realizar mejoras y cambios en lo establecido hasta ahora. Esto incluía a todo lo que llevábamos hasta ahora para que no hubiera problemas el lunes 21 de Noviembre que es cuando de verdad empezamos con la iteración 1.

Estos cambios nos han llevado mucho tiempo, pero también hemos podido añadir, por ejemplo, la tabla de imputaciones y algunos otros fixes para dejar lo hecho hasta ahora impoluto. 

En resumen, ha sido una reunión muy productiva y creemos que completamente suficiente, para empezar de lleno con la iteración 1.

Queda concluido este punto y por tanto la reunión a las 12:30

## Conformidad con la reunión 

Reunión realizada de 10:00 a 12:35 del 19 de Noviembre, con una duración de 2 hora y 35 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

# Tutoría Nº2 – x/11/2022 20:00
## Orden del día: 

1. Dudas propuestas

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

## 1. Dudas
Tenemos ciertas dudas que nos gustarían fueran resueltas:
* ¿El release plan es factible a partir del día 13 de Diciembre?

# Reunión Nº5 – 21/11/2022 18:30

## Orden del día: 

1. Revisión progreso iteración 1

2. Añadir pestaña en la wiki de gestión de la configuración 

3. Revisar página wiki iteración 0

4. Añadir ramas de release

5. Terminar la reunión y sacar conclusiones constructivas 

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan

## 1. Revisión del progreso en iteración 1
Nos hemos reunido hoy principalmente, teniendo en cuenta que hace solo dos días que nos reunimos otra vez, primero por mantener el hábito de reunirnos los lunes, y segundo para comprobar si se ha avanzado conforme a lo previsto con la iteración 1.

Para haber avanzado como lo previsto con la iteración 1, el equipo de Juan y Rosa y  de Mohamed y Carlos debían haber subido los [requisitos](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/24) y el [análisis](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/23) respectivamente. Como esto ha ocurrido así, afirmamos que la planificación va conforme a lo previsto

[Terminamos](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/it1) este punto a las 18:51

## 2. Editar la información en la wiki de gestión de la configuración 
No nos convencía como estaba ahsta ahora puesto en nuestra wiki todo lo relacionado con la gestiónde la configuración, por lo que hemos decidido añadir una nueva pestaña con toda la inforamación al respecto. 

Simplemente nos hemos puesto a ello y lo hemos terminado.

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Gesti%C3%B3n-de-configuraci%C3%B3n) este punto a las 18:57

## 3. Revisar página wiki iteración 0
Como en anteriores reunión ya cambiamos la planifciación,aprovechamos en esta reunión para modificar todo lo que a posteriori sabemos que está mal de la [iteración 0](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Iteraci%C3%B3n-0) en nuestra wiki. Por ejemplo, hasta ahora no teníamos especificado la estimación de costes y tiempo en la wiki como tal, solo había un enlace a el documento correspondiente.

Añadimos unos cuantos puntos y quitamos otros que han quedado obsoletos. 

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/48) este punto a las 19:04

## 4. Añadir ramas de release
Tal y como pone ne nuestra página de [gestión de la configuración](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Gesti%C3%B3n-de-configuraci%C3%B3n#ramificaci%C3%B3n), debemos tener las ramas de:
* [Release Alfa](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/Release-Alfa)
* [Release Beta](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/Release-Beta)
* [Release Final](https://github.com/RosaMariaFdez/2022-ISO2-BC2/tree/Release-Final)

Creamos las ramas correspondientes y finalizamos con el punto

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/49) este punto, a las 19:20.

## 5. Terminar la reunión y sacar conclusiones constructivas 
Esta ha sido una reunión tal vez algo menos productiva, peor que aún así nos ha servido para mantener el hábito a pesar de que hubiera menos cosas que hacer. Hemos podido también modificar ciertos aspectos, que por dejar atrás en otras reuniones, corrían riesgo de quedarse olvidados.

Con esta reunión, aprendemos que no es necesario hacer reuniones unicamente cuando tengamos más cosas que hacer, si no, de forma habitual para no dejar que esas cosas se nos acumulen

Queda conlcuido este punto a las 19:25

## Conformidad con la reunión 

Reunión realizada de 18:30 a 19:25 del 21 de Noviembre, con una duración de 55 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

# Reunión Nº6 – 24/11/2022 20:30

## Orden del día: 

1. Estudiar uso compartido de visual paradigm mediante team 

2. Cambio estructural ramas

3. Cambio versionado

4. Cambiar planificación por inconvenientes

5. Terminar la reunión y sacar conclusiones constructivas 

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan

## 1. Estudiar uso compartido de visual paradigm mediante team 
Éste podíamos decir que ha sido uno de los grandes motivos por los cuales se ha convocado esta reunión "extraordinaria"; y es que en la clase de hoy hemos aprendido que no debemos hacer un archivo de visual paradigm distinto por fase de cada iteración, si no que todas las iteraciones de hecho deberían compartir mismo archivo. Para esto se nos han enseñado dos métodos:
* 1.Compartir el archivo exportado a XML por gitHub
* 2.Usar el repositorio online propio de Visual paradigm
Hemos optado por la segunda opción que nos permitía una mejor colaboración. Esto no obstante nos ha llevado un tedioso trabajo de investigación hasta que hemos conseguido por fin poder acceder al repositorio que ha creado el compañero Juan.

Finalmente, como apuntaremos en la metodología, usaremos este tipo de repositorio para trabajar con los archivos tipo .vpp.

Queda concluido este punto a las 21:50

## 2. Cambio estructural ramas
En cuanto a las ramas también nos hemos dado cuenta de varios errores cometidos hasta ahora. Para empezar teníamos tres ramas por iteración, Iteración, iteración.testing, iteración-desarrollo, de las cuales, al menos una hemos descubierto no es necesaria. Solamente sería necesaria tener dos ramas , pues en una se van haciendo los commits y en otra se hace el testing. 

Esto nos lleva a otro error cometido, y es que no hacíamos commits hasta ahora teníamos tres ramas porque usábamos una rama para meter cada fase, y después hacer pull request a la rama de iteración. Hoy también hemos aprendido que solo hay que hacer pull request una vez se termine la iteración y se haría al main. Lo que nos lleva a otro error, solo tenemos un main pero tenemos tres aplicaciones.

De esto podemos concluir varias cosas, primero, debemos borrar una de las ramas de la iteración, dejar de hacer pull request cada vez que se termine una sola fase y empezar a hacerlos hacia el main correspodiente de cada aplicación (ramas que también procedemos a crear a raíz de esto).

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/65) este punto a las 22:10

## 3. Cambio versionado
De nuevo tras lo aprendido en clase, hemos tenido que cambiar el modelo de versionado. Lo apuntamos en el apartado de control de versiones de la wiki.

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Gesti%C3%B3n-de-configuraci%C3%B3n#gesti%C3%B3n-de-versiones) este punto a las 22:15

## 4. Cambiar planificación por inconvenientes
Como no hemos podido seguir la planificación debido a estos errores (Que en parte detectamos antes de la clase de hoy por lo que paramos antes, y hoy confirmamos esos errores).

Para sobrepasar estos errores reharemos la planificación desde este punto, volverá a comenzar el desarrollo a partir del viernes 25 y trabajaremos ese fin de semana a pesar de ser festivo para poder cumplir con la fecha establecida de entrega. Añadiremos que se pueda trabajar en fin de semana a los supuestos del PUD.

Queda pendiente la modificación del excel. Esto nos lleva también a decir que hemos añadido las imputaciones, donde de hecho irá la modificación de la planificación.

Queda [conlcuido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/66) este punto a las 22:30
## 5. Terminar la reunión y sacar conclusiones constructivas 
Esta ha sido más una reunión de urgencia para rápidamente poder solucionar un problema que nos ha surgido y que, junto a otro cúmulo de cosas ya acumuladas de antes, ha hecho que el grupo estuviera cerca de explotar. Por suerte, hemos sabido organizar las cosas y entendernos hablando, compartiendo y sobre todo poniendo en claro todos los cambios que hay que realizar.

Por tanto ha sido una reunión más que productiva.
Queda concluido este punto a las 22:33

## Conformidad con la reunión 

Reunión realizada de 20:30 a 22:33 del 24 de Noviembre, con una duración de 2 horas y 33 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

# Reunión Nº7 – 28/11/2022 19:00

## Orden del día: 

1. Revisar imputaciones

2. Creación página iteración 2

3. Revisar metodología con respecto al repositorio vpp

4. Corregir en iteración 1, archivo duplicado vpp

5. Terminar la reunión y sacar conclusiones constructivas 

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

## 1. Revisar imputaciones:

Como tenemos puesto en los supuestos, las imputaciones, o el [excel](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Estimaciones%20y%20calendario%20v.1.2.3.xlsx) con las mismas, se actualizará al final de la iteración y se subirá con un commit a la iteración 0. En este podnremos lo que realmente nos ha lllevado, en cuestón de tiempo, cada fase de la iteración y si ha habido algún cambio notorio en la planificación final.

Nos surge la duda de si debemos o no especifiacr que ha psado con esos horarios que no hemos podido cumplir.De momento hemos dejado espacios en blanco en los que se espcifica "Error de planificación.

Queda [concluído](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/72) este punto a las 19:15.

## 2. Creación página iteración 2:

Como hemos empezado oficialmente con la iteración 2, hemos creado su página correspondiente de documentación en la wiki.

Queda este punto [concluído](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/73) a las 19:20

## 3. Revisar metodología con respecto al repositorio vpp:

Hemos estado desde la implementación de la iteración 1, con el repositorio de la app vpp; y nos han surgido dudas qeu resolvemos ahora en la reunión. 

Lo aclarado ha sido:

* Haremos un diagrama, o los artefactos necesarios, por cada aplicación
* Trabajaremos siempre sobre el mismo archivo vpp que se irá sobreescribiendo en el git

Queda concluido este punto a las 19:35

## 4. Corregir en iteración 1, archivo duplicado vpp

Como hemos tenido un cambio de metodología con respecto a los vpp en la iteración 1, se han generado dos vpp, uno siguiendo la metodología actual y otro siguiendo la antigua. No obstante ninguno tiene el nombre que debe, es por ello que borraremos los dos, haremos el commit correspondiente con el archivo correcto y después el merge con la aplicación correspondiente.

Queda [pendiente](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/74) este punto a las 19:30

## 5. Terminar la reunión y sacar conclusiones constructivas 

En esta reunión hemos dado por finalizada del todo la iteración 1, sacado fallos, sacado conclusiones y conseguido experiencia para evitar más improvistos en las iteraciones siguientes. No ha sido una reunión muy larga pues solo teníamos que revisar y poner por escrito lo que hasta ahora habíamos conluído y/o aprendido. 

Queda concluido este punto a las 18:40

## Conformidad con la reunión 

Reunión realizada de 19:00 a 19:35 del 28 de Noviembre, con una duración de 35 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 


#
# **Reunión Nº8 – 05/12/2022 18:00**


## Orden del día:
1. Diagramas, uno para todos o uno por cliente otro por servidor.
2. ¿Sobreescribimos los diagramas o cada diagrama de la iteración es independiente?
3. Un archivo para cada aplicación o uno para todo. (Un vpp para cada aplicación)
4. Pull request iteración 1
5. Añadir un slidebar para ver mejor la wiki
6. Terminar la reunión y sacar conclusiones constructivas 


## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

## 1. Diagramas, uno para todos o uno por cliente otro por servidor.
Nos hemos encontrado con una inconsistencia a la hora de realizar los diagramas, y es que algunas parejas hacían un diagrama por aplicación y otras un diagrama por aplicación y otro por servidor. Hemos resuelto este dilema en la reunión, aclarando que a partir de ahora solo se hará un diagrama por aplicación y servidor.

Queda concluido este punto a las 18:12

## 2. ¿Sobreescribimos los diagramas vpp por iteración, o cada diagrama de la iteración es independiente?
También teníamos este dilema, que ha quedado resuelto pronto, pues hemos decidido que al final lo mejor será tener únicamente un archivo en cada rama de aplicación, que se correspondiente al de la última iteración (que al final involucra al resto)

Queda concluído este punto a las 18:18

## 3. Un archivo para cada aplicación o uno para todo.
Otra decisión a tomar sería al de hacer un archivo vpp por aplicación o tenerlo tal cual lo tenemos ahora mismo, un vpp único para todas las aplicaciones, separado dentro del propio vpp por carpetas, o hacer tres archivos vppp, uno por cada aplicación. 

Esta decisión ha salido a favor de hacer tres archivos, para eso tendremos que actualziar nuestra metodología, seguiremos trabajando en el mismo repositorio de vpp, pues no nos ha resultaod sencillo hacer otros dos repositorios para compartir los esquemas. un avez terminemos cada iteración, scaremos del repositorio de vpp los diagramas correspondientes a la iteración, crearemos un archivo vpp a parte con estos y lo subiremos a github.

Queda concluido este punto a las 18:22

## 4. Pull request iteración 1
En su momento, cuando terminamos  la iteración 1, la estrucutra de ramas era distinta, con lo que hicimos un pull request erróneo, que tal vez ahora habría que cambiar, pero realmente seguimos trabajando con los diagramas de esa iteración sin ningún problema. Queda apuntado como duda a preguntar en la siguiente tutoría que hacemos.

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/95) este punto a las 18:30   

## 5. Añadir un slidebar para ver mejor la wiki
Hemos decido añadir un detalle estético a la wiki, un slidebar sobretodo para guiarnos mejor entre reuniones.

Queda [concluido](https://github.com/RosaMariaFdez/2022-ISO2-BC2/issues/94) este cambio a las 18:32

## 6. Terminar la reunión y sacar conclusiones constructivas 
En esta reunión hemos resuelto dudas lógicas que han surgido durante el desarrollo de iteraciones. Ha sido de mucha utilidad, ya que hemos resuelto todos los problemas correspondientes a lo que sería la continuidad de trabajo. 

Queda concluido este punto a las 18:35

## Conformidad con la reunión 

Reunión realizada de 18:00 a 18:35 del 5 de Diciembre, con una duración de 35 minutos, declaran estar conformes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón 

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 

# **Reunión Nº9 – x/12/2022 18:00**


## Orden del día:
1. Iteración 0 ¿Dónde hacemos el commit?
2. Maven modules, faltan los parents de los modules (puede dar fallos) 
3. Donde subir los archivos de las imputaciones
4. Comprobar las ramas
5. Establecer un plan para unir los componentes de cara a la iteración final
6. Plantear dudas de la iteración final y sus releases.
7. Repasar lo visto en la reunión con Ismael.

## Asistentes: 

* Alejandro Medina Valderas 

* Carlos Fernández-Aparicio Margotón

* Juan Caravantes Algaba  

* Rosa María Fernández-Baíllo Callejas 

* Diego Cordero Contreras 

* Mohamed Essalhi Ahamyan 
