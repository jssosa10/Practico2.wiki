![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción

El objetivo principal es encontrar el mayor número posible de defectos en un conjunto de versiones modificadas de un Aplicación móvil.

# Contexto

* Presupuesto

   * Se cuenta con una semana para lograr el objetivo principal
   * Se cuenta con 12 horas hombre para desarrollar los scripts de pruebas, ajustar una herramienta de automatización a las necesidades requeridas y crear un reporte de los resultados.
   * Se dispone con un maximo de 168 horas por lo que de ser necesario se debe aumentar el numero de maquinas disponibles.
   * No se dipone de recursos economicos adicionales.  

* Herramientas a usar

   * Se utilizarna scripts que permitan correr grandes cantidades de pruebas en difrentes equipos de computo.
   * Se hara uso de la herramineta calabash-android para correr pruebas basadas en BDD.

# Objetivos

+ Realizar Pruebas exploratorias sobre la aplicación movil
+ Encontrar defectos en los mutantes de la aplicación baseline.
+ Evaluar la calidad de la suite de pruebas usando un proceso de Mutation Testing.
+ Construir una aplicación(scripts) que automatice la prueba sobre los mutantes

# AUT:

   * Mileage

# Tipos y niveles de pruebas

A este corte las pruebas serán de tipo automáticas desde un nivel de pruebas aceptación / sistema

|                             | Aceptación | Sistema | Integración | Unitaria |
|-----------------------------|:----------:|:-------:|:-----------:|:--------:|
| Smoke(Exploratorias)        |            |   ✔️   |              |          |
| End2End(Calabash-android)   |     ✔️     |   ✔️   |             |          |
