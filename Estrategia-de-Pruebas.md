![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción

El objetivo principal es encontrar el mayor número posible de defectos en un conjunto de versiones modificadas de un Aplicación móvil.

# Contexto

* Presupuesto

   * Se cuenta con una semana para lograr el objetivo principal
   * Se cuenta con 12 horas hombre para desarrollar los scripts de pruebas, ajustar una herramienta de automatización a las necesidades requeridas y crear un reporte de los resultados.
   * Se dispone con un máximo de 168 horas por lo que de ser necesario se debe aumentar el numero de maquinas disponibles.
   * No se dispone de recursos económicos adicionales.  

* Herramientas a usar

   * Se utilizara una suite de scripts que permitan correr grandes cantidades de pruebas en diferentes equipos de computo.
   * Se hará uso de la herramienta calabash-android para correr pruebas basadas en BDT.

# Objetivos

+ Desarrollar una suite de pruebas E2E de amplia cobertura funcional sobre la aplicación móvil.
+ Evaluar la calidad de la suite de pruebas E2E usando un proceso de Mutation Testing.
+ Encontrar defectos en los mutantes contrastados con la suite de pruebas E2E que ejecuta exitosamente en la aplicación base.
+ Construir una aplicación (scripts python / bash) que automatice la ejecución de la suite de pruebas E2E sobre los mutantes.

# Funcionalidad:

Se realizan unas pruebas exploratorias (smoke) donde se detectan las siguientes funcionalidades:

* Trazabilidad de tanqueo de combustible
* Histórico de tanqueo (calculando rendimiento entre tanqueos)
* Estadísticas de precios, consumos, promedios, etc.
* Administración de vehículos por si se cuenta con varios vehículos a tanquear
* Otras funcionalidades transversales como la creación de intervalos de servicio, importación / exportación y configuraciones

Del producto de esta exploracion se desarrolla una suite de pruebas E2E con las siguientes características:

* 4 _Features_ a probar con 77 _Scenarios_
* Mas de 750 _Steps_ de interacción exitosos

Se puede ver la suite de pruebas E2E en el siguiente enlace: [https://github.com/jssosa10/Practico2/tree/master/features](https://github.com/jssosa10/Practico2/tree/master/features)

# AUT:

   * Mileage

# Tipos y niveles de pruebas

A este corte las pruebas serán de tipo automáticas desde un nivel de pruebas aceptación / sistema

|                             | Aceptación | Sistema | Integración | Unitaria |
|-----------------------------|:----------:|:-------:|:-----------:|:--------:|
| Smoke(Exploratorias)        |            |   ✔️   |              |          |
| End2End(Calabash-android)   |     ✔️     |   ✔️   |             |          |
