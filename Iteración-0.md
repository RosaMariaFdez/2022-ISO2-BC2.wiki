# COMPONENTES Y ROLES
* Directora: Rosa María Fernández-Baíllo Callejas.

* Secretario: Diego Cordero Contreras.

* Desarolladores: 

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

# Requisitos Funcionales (Pendientes de revisión):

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

# CASOS DE USO (CdU)

Se han hecho 8 casos de uso

| CdU | Requisitos | it | Prioridad | Nombre | [Versión](https://github.com/RosaMariaFdez/2022-ISO2-BC2/wiki/Control-de-Versiones) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | it6 | 4 | Log in | 1.1 |
| 2 | 2,3,6 | it1 | 1 | Gestión de datos| 1.1 |
| 3 | 5 | it4 | 3 | Realizar ofertas | 1.1 |
| 4 | 17 | it7 | 4 | Promoción negocios | 1.1 |
| 5 | 14, 15 | it2 | 2 | Información de uso | 1.1 |
| 6 | 13 | it5 | 3 | Consultar descuentos propuestos | 1.1 |
| 7 | 7, 8, 9, 10, 11 | it3 | 3 | Consultar rutas y lugares | 1.1 |
| 8 | 4, 12, 16 | it8 | 4 | Visualización valoraciones | 1.1 |

# DIAGRAMAS

* ## Cliente Dueño Negocio

![image](https://user-images.githubusercontent.com/91323384/200409892-77a7b0be-9d2c-42bf-8900-23cae5f5b850.png)

* ## Cliente Dueño Pingrify

![image](https://user-images.githubusercontent.com/91323384/200410014-99b18f7e-d591-4d64-b398-efd423633119.png)

* ## Cliente Peregrino

![image](https://user-images.githubusercontent.com/91323384/200410113-7631451d-b012-4ea2-ba7c-0936586ebc01.png)


* ## Server

![image](https://user-images.githubusercontent.com/91323384/200410181-94bb45d5-8b81-4e2e-82b2-5577ff94b8b6.png)



# Anotaciones conforme a la forma de trabajo

* Añadir los issues en las reuniones
* Puede pasar que algunas tareas nos ocupen menos/mas horas que lo planificado, apuntarlo en los issues