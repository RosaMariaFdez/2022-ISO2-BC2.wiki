# COMPONENTES Y ROLES
* Directora: Rosa María Fernández-Baíllo Callejas.

* Secretario: Diego Cordero Contreras.

* Desarrolladores: 

   * Juan Caravantes Algaba. (Capacidad de edición y creación de apartados en wiki e issues otorgada por Directora)

   * Alejandro Medina Valderas.

   * Carlos Fernández-Aparicio Margotón.

   * Mohamed Essalhi Ahamyan.


Las parejas de trabajo serán los siguientes:

* Rosa María y Juan
* Carlos y Mohamed
* Alejandro y Diego

# Metodología de trabajo (PUD)
Los pasos para abordar un problema con PUD son:

1. Identificar los Requisitos Funcionales que el sistema debe satisfacer.
2. Mapear los Requisitos Funcionales a Casos de Uso (CdU).
3. Priorizar los CdU teniendo en cuenta los criterios establecidos, en nuestro caso, por dependencias entre ellos.
4. Mapear los CdU a iteraciones.
5. Estimar los esfuerzos para cada una de las disciplinas para cada uno de los CdU identificados.
6. Planificar las secuencias de las iteraciones.
7. Estimar el coste, duración y fecha final del proyecto.
8. Ejecutar la ejecución del proyecto.

# Requisitos Funcionales:

GENERAL:
   * RF1. Log in

DUEÑOS DE NEGOCIOS:
   * RF2. Gestionar negocio
   * RF3. Realizar ofertas

PEREGRINOS:
   * RF4. Gestionar rutas y sitios de interés
   * RF5. Valorar rutas y sitios de interés
   * RF6. Consultar descuentos

DUEÑOS DE PILGRIMFY:
   * RF7. Consultar estadísticas
   * RF8. Promocionar negocios 

# CASOS DE USO (CdU)

Debido a la implementación de un programa cliente servidor, realizaremos 3 aplicaciones, una por cada uno de los clientes y además una aplicación para el
servidor al que se conectaran los mismos.
Hemos mapeado los requisitos a los siguientes casos de uso. Cada uno tiene una prioridad. La prioridad se ha establecido principalmente por la necesidad de tener funcionalidades para poder implementar otras que dependan de ellos.
Aunque también dependen del grado de importancia que establezcamos que tenga ese caso de uso con respecto al uso y funcionamiento principal de la aplicación.

# PRIORIDAD

RF.2. Gestionar negocio. Es el más prioritario ya que necesitamos de sitios de interés, entre los cuales están los negocios que subirán a la aplicación los dueños y a partir de la cual quedará definida la línea base de la arquitectura. No depende de ningún requisito.

RF4. Gestionar rutas y sitios de interés. Los peregrinos podrán planificar rutas, consultar las rutas y los sitios de interés oficiales, ofreciéndoles un servicio para filtrado por localización. También podrán crear un cuaderno de bitácora y compartirlo. Depende de RF2.

RF3. Realizar ofertas. Los dueños de los negocios podrán realizar ofertas a los peregrinos. Depende de: RF2

RF5. Valorar rutas y sitios de interés. Los peregrinos podrán realizar valoraciones y comentarios sobre las rutas y los sitios de interés. Depende de: RF2 y RF4.

RF1. Log in. Común a todos los clientes. No depende de ningún requisito.
RF6. Consultar descuentos. Los peregrinos podrán consultar los descuentos que les ofrecen los dueños de negocios. Depende de RF3.

RF7. Consultar estadísticas. Los dueños de Pilgrimfy podrán consultar las estadísticas de la aplicación, como puede ser el número de negocios oficiales, el número de usuarios registrados y activos en la aplicación, valoraciones sobre el servicio. Depende de RF2 y RF5.

RF8. Promocionar negocios. Los dueños de Pilgrimfy podrán realizar promociones a los negocios que consideren, ya sea por buenas valoraciones, más visitados…Depende de: RF7. 

| CdU | Requisitos | It | Prioridad | Nombre | [Versión](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Control-de-Versiones) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | RF.1 | It6 | 4 | Log in | |
| 2 | RF.2 | It1 | 1 | Gestión de datos| |
| 3 | RF.3 | It4 | 3 | Realizar ofertas | |
| 4 | RF.4 | It7 | 2 | Gestionar rutas y sitios de interés | |
| 5 | RF.5 | It2 | 3 | Valorar rutas y sitios de interés | |
| 6 | RF.6 | It5 | 4 | Consultar descuentos | |
| 7 | RF.7 | It3 | 3 | Consultar estadísticas | |
| 8 | RF.8 | It8 | 4 | Promocionar negocios | |

# DIAGRAMAS

* ## Aplicación Dueño Negocio

![DN](https://user-images.githubusercontent.com/115668275/202847074-3165cc80-9d14-4c47-91b1-e10840bd330b.png)


* ## Aplicación Dueño Pilgrimfy

![image](https://user-images.githubusercontent.com/115668275/202847126-95bb6c3f-5c6c-48ca-b8a5-3e6c388ad4d5.png)


* ## Aplicación Peregrino

![image](https://user-images.githubusercontent.com/115668275/202847156-dca4c0bd-1c2c-467b-824b-98a2c214790c.png)


* ## Aplicación Servidor

![image](https://user-images.githubusercontent.com/115668275/202847186-7dff1482-4bc9-4e18-8841-210c35017636.png)


# Estimación de tiempo
Hemos realizado la siguiente estimación de tiempo. Se mostrarán varias tablas, una por cada aplicación y una para el servidor. Además, tendremos una tabla con el tiempo total agrupado por cada caso de uso, que será la que utilicemos para crear nuestra división de trabajo y el calendario.

([En la página de estimación de tiempo en Excel](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Estimaciones%20y%20calendario%20v.1.2.3.xlsx))

# GESTIÓN DE LA CONFIGURACIÓN
- Gestión de Cambios
- Proceso de Almacenamiento de Incrementos y Versionado
- Ramificación
- Proceso de Construcción del Sistema
- Proceso de Liberación 

## GESTIÓN DE CAMBIOS
En el caso de que tengamos que realizar algún cambio, se creará un issue que tendrá el formato: “PC <NombreAplicación>_X.Y.Z” indicando para ese archivo o aplicación cual será el cambio que se quiere realizar. La directora del trabajo valorará si es conveniente realizar dicho cambio analizando los costes y beneficios. En el mensaje, se deberá indicar el nuevo nombre que tendrá el artefacto.

## PROCESO DE ALMACENAMIENTO DE INCREMENTOS Y VERSIONADO
Para el almacenamiento y el control de versiones de las aplicaciones utilizaremos un repositorio de github. Cuanto mayor sea el numero de la versión, más reciente será. Siempre que queramos incrementar la funcionalidad de un componente de la aplicación, deberemos utilizar la ultima versión almacenada en el repositorio.

## RAMIFICACIÓN
Se crearán las siguientes ramas: 
- Ramas de desarrollo
    - Rama principal (Desarrollo) con la revisión de la aplicación durante el desarrollo o mantenimiento. Se corregirán los defectos no urgentes. 
    - Una rama por cada iteración. Se creará con el formato “itX”
    - Una rama para cada testing de una iteración. Se creará con el formato "itX-testing"
- Ramas de release
    - Una rama para cada fase del plan de liberalización. Se creará con el formato “Release <NombreFase>”
        - Release Alfa
        - Release Beta
        - Release Final
- Ramas de Aplicaciones:
    - Una rama por cada aplicación a desarrollar:
        - Aplicación-Peregrino
        - Aplicación-DueñoNegocio
        - Aplicación-DueñoPilgrimfy
        - Aplicación-Servidor
- Rama Hotfix: Corrección de los defectos graves encontrados en producción 

## PROCESO DE CONSTRUCCIÓN DEL SISTEMA
Utilizaremos Maven para la construcción del sistema ejecutable al completo a partir de los distintos componentes generados. Gracias a Maven, podremos integrar estos componentes con la mínima recompilación.


# PLAN DE LIBERALIZACIÓN 
El proyecto tendrá un plan de liberalización que constará de tres fases: 

* Versión Alfa: Publicada tras alcanzar el producto mínimo vital tras acabar la fase de construcción, el día 13/12.
* Versión Beta: Publicada tras analizar y corregir los errores de la versión beta durante la fase de transición, el día 14/12. Los usuarios nos podrán 
  seguir dando feedback sobre errores.
* Versión Final: Publicada al acabar la fase de transición donde todos los errores tomados hasta el momento serán arreglados. Lanzada el día 19/12.

Éste se puede consultar [aquí](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Planificacion%20v.2.2.1.pdf)

# Anotaciones conforme a la forma de trabajo

* Añadir los issues en las reuniones
* Puede pasar que algunas tareas nos ocupen menos/mas horas que lo planificado, apuntarlo en los issues.