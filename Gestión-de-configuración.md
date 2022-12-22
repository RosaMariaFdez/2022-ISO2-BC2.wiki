## Índice
- Gestión de Cambios
- Gestión de Versiones
- Proceso de Almacenamiento de Incrementos y Versionado
- Ramificación
- Proceso de Construcción del Sistema
- Proceso de Liberación 

## GESTIÓN DE CAMBIOS
En el caso de que tengamos que realizar algún cambio, se creará un issue que tendrá el formato: “PC <NombreAplicación>_X.Y.Z” indicando para ese archivo o aplicación cual será el cambio que se quiere realizar. La directora del trabajo valorará si es conveniente realizar dicho cambio analizando los costes y beneficios. En el mensaje, se deberá indicar el nuevo nombre que tendrá el artefacto.

## GESTIÓN DE VERSIONES 
### Versionado de las Aplicaciones
Cada aplicación llevará un versionado que dependerá de los requisitos implementados en la misma. El versionado aparecerá representado por X.Y.Z

•	X: mayor: cambios que rompen con la compatibilidad

•	Y: minor: cambios que amplían las funcionalidades de la aplicación

•	Z: patch: cambios para arreglar fallos 

Nota: La versión inicial del patch será la 1.

#### Dueños de negocios
DuenoNegocio V.1.1.0  -> Realización del RF.2

DuenoNegocio V.1.2.0  -> Realización del RF.3

General V.1.3.0  -> Realización del RF.1

DuenoNegocio V.1.4.0  -> Integración de los componentes.

#### Peregrinos
Peregrinos V.1.1.0  -> Realización del RF.4

Peregrinos V.1.2.0  -> Realización del RF.5

Peregrinos V.1.3.0  -> Realización del RF.6

General V.1.4.0  -> Realización del RF.1

Peregrinos V.1.5.0  -> Integración de los componentes.

#### Dueños de Pilgrimfy
DueñoDePilgrimfy V.1.1.0  -> Realización del RF.7

DueñoDePilgrimfy V.1.2.0  -> Realización del RF.8

General V.1.3.0  -> Realización del RF.1

DueñoDePilgrimfy V.1.4.0  -> Integración de los componentes.

Es necesario añadir, que el requisito funcional 1 en su iteración será la versión General 1.X.0, ya que para todos los casos se reutilizan los mismos diagramas y la misma implementación para todas las aplicaciones.

### Versionado de los archivos 
Además de las aplicaciones, los archivos y documentación que generemos llevará un versionado:

#### Archivos de Visual Paradigm

Cada archivo tendrá un nombre con el formato de la versión de la aplicación que esté implementando: "NombreAplicacion"X.Y.Z.vpp

Los valores X.Y.Z corresponderán con la versión documentada de las funcionalidades de la aplicación hasta el momento nombradas anteriormente.

El diagrama de casos de Uso inicial a modo de resumen tendrá el formato: [DiagramaCasosDeUso 1.1.X.vpp](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/DiagramaCasosDeUso%20v.1.1.2.vpp)


#### Archivo Excel

Cada archivo Excel tendrá un nombre con el formato: "Estimaciones y calendario"_V.X.Y.Z.xlsx

[V.1.1.X](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Estimaciones%20y%20calendario%20v.1.2.3.xlsx)  -> Realización de la estimación del tiempo

[V.1.2.X](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Estimaciones%20y%20calendario%20v.1.2.3.xlsx)  -> Realización de la división del trabajo y del calendario de trabajo 

A partir de la versión V.1.3.0 actualizaremos con una tabla de imputaciones sobre el trabajo realizado.

[V.1.3.X](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Estimaciones%20y%20calendario_V.1.3.0.xlsx) -> Actualización con las imputaciones de la iteración 1, 2

[V.1.4.X](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Estimaciones%20y%20calendario_V.1.4.0.xlsx) -> Actualización con las imputaciones de la iteración 3, 4, 5, 6, 7, 8

## PROCESO DE ALMACENAMIENTO DE INCREMENTOS Y VERSIONADO
Para el almacenamiento y el control de versiones de las aplicaciones utilizaremos un repositorio de github. Cuanto mayor sea el numero de la versión, más reciente será. Siempre que queramos incrementar la funcionalidad de un componente de la aplicación, deberemos utilizar la ultima versión almacenada en el repositorio.

Además utilizaremos como repositorio de almacenamiento la herramienta Visual Paradigm Online que nos ofrece una cómoda forma de trabajar en el mismo archivo .vpp, conforme acabemos una iteración se trasladará su versión al repositorio en github.

## RAMIFICACIÓN
Se crearán las siguientes ramas: 
- Ramas de desarrollo
    - Rama principal de desarrollo. Se creará con el formato "itX-Desarrollo".
    - Una rama para cada testing de una iteración. Se creará con el formato "itX-testing".

- Ramas de Aplicaciones:
    - Una rama por cada aplicación:
        - Aplicación-Peregrino
        - Aplicación-Dueño-de-Negocio
        - Aplicación-Dueño-Pilgrimfy

## PROCESO DE CONSTRUCCIÓN DEL SISTEMA
Utilizaremos Maven para la construcción del sistema ejecutable al completo a partir de los distintos componentes generados. Gracias a Maven, podremos integrar estos componentes con la mínima recompilación.


## PLAN DE LIBERALIZACIÓN 
Realizaremos la liberalización de las aplicaciones gracias a la opción que nos ofrece github para crear nuevas releases. El proyecto tendrá un plan de liberalización que constará de tres fases: 

* Release_Alfa_<NombreAplicacion>: Publicada tras alcanzar el producto mínimo vital tras acabar la fase de construcción, el día 13/12.
* Release_Beta_Aplicación_<NombreAplicacion>: Publicada tras analizar y corregir los errores de la versión beta durante la fase de transición, el día 14/12. Los usuarios nos podrán seguir dando feedback sobre errores.
* Release_Final_Aplicación_<NombreAplicacion>: Publicada al acabar la fase de transición donde todos los errores tomados hasta el momento serán arreglados. Lanzada 
  el día 16/12.