## Introducción
Este apartado lo vamos a dedicar a hacer una recopilación de las cosas que hemos ido aprendiendo a lo largo de realizar este proyecto. 

## Aprendizaje de los Requisitos Funcionales
* A la hora de crear los requisitos hemos visto que es mejor crear pocos y extendernos en sus iteraciones con esos que tener muchos casos de uso diferentes y no centrarnos tanto en cada uno.

**Hemos pasado de los siguientes casos de uso:**

GENERAL:

1. Log in mediante autenticación

DUEÑOS DE NEGOCIOS: 

2. Dar de alta/baja un sitio de interés (empresario) 

3. Editar un sitio de interés sin problema de uso (empresario) 

4. Consultar valoraciones de rutas/sitios de interés (empresario) 

5. Realizar ofertas autenticadas a peregrinos en la red (empresario) 

PEREGRINOS: 

6. Planificar rutas de forma segura

7. Consultar rutas del peregrino 

8. Consultar sitios de interés oficiales (filtrar por la posición) 

9. Consultar rutas predefinidas oficiales y/o usuarios verificados

10. Cuaderno de bitácora de la ruta 

11. Compartir cuaderno de bitácora en la red con huella digital

12. Realizar valoraciones/comentarios de rutas/sitios de interés 

13. Consultar descuentos realizados por los negocios acreditados

DUEÑOS DE PILMGRIFY: 

14. Consultar número de negocios oficiales

15. Consultar número de peregrinos totales y activos registrados

16. Consultar peregrinos satisfechos con los servicios (4/5 estrellas) 

17. Promocionar negocios oficiales por valoraciones de usuarios registrados

**A los siguientes requisitos funcionales:**

GENERAL:

RF1. Log in

DUEÑOS DE NEGOCIOS:

RF2. Gestionar negocio

RF3. Realizar ofertas

PEREGRINOS:

RF4. Gestionar rutas y sitios de interés

RF5. Valorar rutas y sitios de interés 

RF6. Consultar descuentos 

DUEÑOS DE PILGRIMFY:

RF7. Consultar estadísticas

RF8. Promocionar negocios 


## Aprendizaje de las reuniones
En las primeras reuniones no habíamos creado una trazabilidad con respecto a los aspectos que estamos realizando. 
A partir de la reunión 4 empezamos a crear y asignar issues con respecto a las tareas de las reuniones para así saber el estado del proyecto y si se realizo en la reunión. Por este motivo, los issues de las anteriores versiones tendrán la etiqueta "bug"

## Aprendizaje de las iteraciones
Problemas con los que nos hemos ido encontrando al seguir la planificación de los que hemos ido aprendiendo:
* 1: Empezamos haciendo un pull request por fase. A la fuerza descubrimos que solo se hace un pull request por iteración, y que además no tiene porqué haber tres ramas, si no que con tener una rama para el desarrollo y otra para eltesting sería suficiente.

* 2: No debemos tener distintos archivos de visual paradigm por cada fase, si no que debemos tener el mismo archivo que ir compartiendo y editando para todas las aplicaciones (En este caso con distintas carpetas dentro del mismo archivo). Para ello, hemos creado un repositorio de Visual Paradigm compartido entre los miembros del proyecto. 

* 3: Debemos tener tres ramas main, una por cada aplicación. Hasta el momento de terminar la iteración 1 lo estábamos haciendo únicamente con un main

## Aprendizaje de las ramas

Hemos cometido errores en la planificación de la creación de ramas. Inicialmente teníamos:
* Una rama por iteración.
* Una rama para el desarrollo de todo el proyecto.
* Una rama por iteración para el testing.
* Una rama por aplicación.
* Una rama hotfix.
* Una rama para cada release. 

Hemos eliminado la rama de desarrollo para todo el proyecto y las de iteraciones. Finalmente hemos aprendido que la rama de desarrollo es donde se desarrolla el proyecto por cada iteración y donde se realizarán los commits. Por tanto finalmente las ramas quedan así:

* Una rama de desarrollo por cada iteración.
* Una rama por iteración para el testing.
* Una rama por aplicación.
* Una rama hotfix.
* Una rama para cada release. 

## Aprendizaje de pull request

Al inicio de la iteración 1, no hacíamos commits para subir archivos al proyecto, si no que realizábamos pull request a la rama de la iteración. Hemos aprendido que solo se realizan pull request a la rama de la aplicación correspondiente cuando se termina la iteración y que las modificaciones a las ramas de iteraciones se realizan mediante commits.  

## Aprendizaje sobre las inconsistencias

AL haber estado trabajando todos de forma solapada, hemos tenido algunos problemas conel nombre del versionado de los archivos, sobretodo de los .vpp. Esto es algo lógico, porque al hacer todas las iteraciones de una forma ágil y rápida, nombrábamos a nuestro archivo de formas distintas, y hacíamos el pull request sin darnos cuenta de que no estaba estandarizado nada más que la versión. Un ejemplo es por ejemplo en la iteración tres teníamos iteración3 v1.1.0.vpp, mientras que en la iteración 4 teníamos Peregrinos v1.1.0.vpp. Para solucionar esto hicimos el [apartado de la wiki](
![image](https://user-images.githubusercontent.com/92685068/207299821-a78b7b1e-f54e-4467-94b0-7fe45ec7ad41.png)
) que estandariza el nombre que poner a cada archivo por iteración.
