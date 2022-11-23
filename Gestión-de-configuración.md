# GESTIÓN DE LA CONFIGURACIÓN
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

#### Dueños de negocios
V.1.1.0  -> Realización del RF.2

V.1.2.0  -> Realización del RF.3

V.1.3.0  -> Realización del RF.1

#### Peregrinos
V.1.1.0  -> Realización del RF.4

V.1.2.0  -> Realización del RF.5

V.1.3.0  -> Realización del RF.1 y RF.6

#### Dueños de Pilgrimfy
V.1.1.0  -> Realización del RF.7

V.1.2.0  -> Realización del RF.1 y RF.8

#### Servidor

V.1.1.0  -> Realización del RF.2

V.1.2.0  -> Realización del RF.4

V.1.3.0  -> Realización del RF.3, RF.5 y RF.7

### Versionado de los archivos 
Además de las aplicaciones, los archivos y documentación que generemos llevará un versionado:

#### Archivos de Visual Paradigm

Cada archivo tendrá un nombre con el formato de la versión de la aplicación que esté implementando: "NombreAplicacion"X.Y.Z.vpp

Los valores X.Y.Z corresponderán con la versión documentada de las funcionalidades de la aplicación hasta el momento nombradas anteriormente.

El diagrama de casos de Uso tendrá el formato: Artefactos_X.Y.Z.vpp

#### Archivo Excel

Cada archivo Excel tendrá un nombre con el formato: "Estimaciones y calendario"_V.X.Y.Z.xlsx

V.1.1.0  -> Realización de la estimación del tiempo

V.1.2.0  -> Realización de la división del trabajo y del calendario de trabajo 

A partir de la versión V.1.3.0 actualizaremos con una tabla de imputaciones sobre el trabajo realizado.

V.1.3.0 -> Actualización con las imputaciones de la iteración 1

V.1.4.0 -> Actualización con las imputaciones de la iteración 2

V.1.5.0 -> Actualización con las imputaciones de la iteración 3, 4, 5

V.1.6.0 -> Actualización con las imputaciones de la iteración 6, 7, 8

#### Documentación

Cada archivo de la documentación con respecto a la aplicación tendrá un nombre con el formato: Documentación "NombreAplicacion"_X.Y.Z.xlsx 

Los valores X.Y.Z corresponderán con la versión documentada de las funcionalidades de la aplicación hasta el momento nombradas anteriormente.

## PROCESO DE ALMACENAMIENTO DE INCREMENTOS Y VERSIONADO
Para el almacenamiento y el control de versiones de las aplicaciones utilizaremos un repositorio de github. Cuanto mayor sea el numero de la versión, más reciente será. Siempre que queramos incrementar la funcionalidad de un componente de la aplicación, deberemos utilizar la ultima versión almacenada en el repositorio.

## RAMIFICACIÓN
Se crearán las siguientes ramas: 
- Ramas de desarrollo
    - Rama principal (Desarrollo) con la revisión de la aplicación durante el desarrollo o mantenimiento. Se corregirán los defectos no urgentes. 
    - Una rama por cada iteración por cada aplicación. Se creará con el formato “itX”-"NombreAplicacion"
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
- Rama Hotfix: Corrección de los defectos graves encontrados en producción 

## PROCESO DE CONSTRUCCIÓN DEL SISTEMA
Utilizaremos Maven para la construcción del sistema ejecutable al completo a partir de los distintos componentes generados. Gracias a Maven, podremos integrar estos componentes con la mínima recompilación.


## PLAN DE LIBERALIZACIÓN 
El proyecto tendrá un plan de liberalización que constará de tres fases: 

* Versión Alfa: Publicada tras alcanzar el producto mínimo vital tras acabar la fase de construcción, el día 13/12.
* Versión Beta: Publicada tras analizar y corregir los errores de la versión beta durante la fase de transición, el día 14/12. Los usuarios nos podrán 
  seguir dando feedback sobre errores.
* Versión Final: Publicada al acabar la fase de transición donde todos los errores tomados hasta el momento serán arreglados. Lanzada el día 16/12.

Éste se puede consultar [aquí](https://github.com/RosaMariaFdez/2022-ISO2-BC2/blob/main/Iteraci%C3%B3n%200/Planificacion%20v.2.2.1.pdf)



