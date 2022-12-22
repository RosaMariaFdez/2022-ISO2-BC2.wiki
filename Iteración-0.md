# Metodología de trabajo (PUD)
Los pasos para abordar un problema con PUD son:

1. Identificar los Requisitos Funcionales que el sistema debe satisfacer.
2. Mapear los Requisitos Funcionales a Casos de Uso (CdU).
3. Priorizar los CdU teniendo en cuenta los criterios establecidos, en nuestro caso, por dependencias entre ellos.
4. Mapear los CdU a iteraciones.
5. Diagrama general de los servicios a implementar
6. Estimar los esfuerzos para cada una de las disciplinas para cada uno de los CdU identificados.
7. Planificar las secuencias de las iteraciones.
8. Estimar el coste, duración y fecha final del proyecto.

## Condiciones de trabajo
* Solo contamos horas enteras
* Se trabajan 8 horas al día
* Se trabaja de Lunes a Viernes
* Solo contamos días enteros
* Si no se están solapando iteraciones, el día que termina una no se puede empezar otra

**Actualización**. Debido a un fallo en la planificación, se ha cambiado los días de trabajo y por tanto, 
* Se trabaja de Lunes a Viernes y los Sábados necesarios para ajustarnos a la fecha de entrega.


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

| CdU | Requisitos | It | Prioridad | Nombre |
| :---: | :---: | :---: | :---: | :---: |
| 1 | RF.1 | It6 | 4 | Log in |
| 2 | RF.2 | It1 | 1 | Gestión de datos|
| 3 | RF.3 | It3 | 3 | Realizar ofertas |
| 4 | RF.4 | It2 | 2 | Gestionar rutas y sitios de interés |
| 5 | RF.5 | It4 | 3 | Valorar rutas y sitios de interés |
| 6 | RF.6 | It7 | 4 | Consultar descuentos |
| 7 | RF.7 | It5 | 3 | Consultar estadísticas |
| 8 | RF.8 | It8 | 4 | Promocionar negocios |

# DIAGRAMAS

* ## Aplicación Dueño Negocio

![DN](https://user-images.githubusercontent.com/115668275/202847074-3165cc80-9d14-4c47-91b1-e10840bd330b.png)


* ## Aplicación Dueño Pilgrimfy

![image](https://user-images.githubusercontent.com/115668275/202847126-95bb6c3f-5c6c-48ca-b8a5-3e6c388ad4d5.png)


* ## Aplicación Peregrino

![image](https://user-images.githubusercontent.com/115668275/202847156-dca4c0bd-1c2c-467b-824b-98a2c214790c.png)


* ## Servidor

![image](https://user-images.githubusercontent.com/115668275/202847186-7dff1482-4bc9-4e18-8841-210c35017636.png)


# Estimación de esfuerzos 
Hemos realizado la siguiente estimación de tiempo. Se mostrarán varias tablas, una por cada aplicación y una para el servidor. Además, tendremos una tabla con el tiempo total agrupado por cada caso de uso, que será la que utilicemos para crear nuestra división de trabajo y el calendario.

[Archivo Excel con la estimación](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Estimaciones%20y%20calendario%20v.1.2.3.xlsx)


## Dueño Negocio
![DueñoNegocio](https://user-images.githubusercontent.com/92224831/203604993-a8779c7a-5c62-4f90-83c2-addf5511b6f4.png)

## Dueño Pilgrimfy
![DueñoPilgrimfy](https://user-images.githubusercontent.com/92224831/203605309-4aa18d86-af94-4f36-b128-6ef6b8f3ae96.png)

## Peregrino 
![Peregrino](https://user-images.githubusercontent.com/92224831/203605515-edaa4399-9fc5-40b4-8191-6df6c2299e78.png)

## Servidor
![Servidor](https://user-images.githubusercontent.com/92224831/203605653-89ffee01-17ab-496a-bb6e-83568c4ca405.png)

## Diagrama general 
![image](https://user-images.githubusercontent.com/92224831/203605828-26a7b864-3163-4215-b4ce-e8ffc362c203.png)

# Planificación

Las parejas de trabajo serán los siguientes:

* Rosa María y Juan (Azul)
* Carlos y Mohamed (Rojo)
* Alejandro y Diego (Verde)


# Calendario y costes

Se ha realizado una planificación donde los costes de los trabajadores son los siguientes:
- Analistas: 50$
- Diseñadores: 40$
- Programadores: 30$
- Testers: 25$

Los costes de los trabajadores son los siguientes:

![image](https://user-images.githubusercontent.com/92224831/203610196-213e710f-28d6-4339-a886-3a70f6f86211.png)

El coste por iteraciones es el siguiente:

![image](https://user-images.githubusercontent.com/92224831/203612783-19b1bdf8-78bd-4a8e-8720-e15dfac8e3a5.png)

**Por tanto, el coste del proyecto es de: 16230$**

El calendario de trabajo y su reparto en el tiempo es el siguiente:

![1](https://user-images.githubusercontent.com/92224831/209115482-457aa08a-bdc7-42eb-8347-31dc371acbc0.jpg)


![image](https://user-images.githubusercontent.com/92224831/203613355-869d04f9-688e-4757-ac38-87236b3599ac.png)
![image](https://user-images.githubusercontent.com/92224831/203613428-96dbe393-ab28-417e-ba1f-6f408f394190.png)

# Planificación actualizada
Debido a la naturaleza cambiante del proyecto, aunque hemos intentado ajustarnos al plan inicial, este ha sufrido algunas desviaciones que se detallan a continuación

[Archivo Excel con la nueva planificación](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Estimaciones%20y%20calendario_V.1.4.0.xlsx)

Quedando el calendario de la siguiente manera 

![2](https://user-images.githubusercontent.com/92224831/209115807-00c619bd-5b89-409c-a903-88978f4fd2f1.jpg)

![image](https://user-images.githubusercontent.com/92224831/209115939-cd752706-2be1-4a79-9675-8760c107d477.png)
![image](https://user-images.githubusercontent.com/92224831/209115986-f6128798-3039-4ccd-9105-49d231038ad2.png)

Debido a que el error estuvo en la planificación de la iteración 0 lo cual nos retrasó varios días y el cual no depende de los trabajadores que han implementado el programa, no se ha supuesto ningún coste adicional








