![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Proceso de ejecución

Para encontrar la mayoría de mutantes en el menor tiempo posible, se realizo la siguiente estrategia:

1. En fase 1 se realizo un script (test) que duraba 9 segundos en cada mutante y paso por todos los mutantes y 
   logro matar todos los mutantes triviales.
2. En fase 2 se creo los scripts crost, fileup, statdistic y vehicule recorrian la aplicacion y se demoraban en promedio 
   5min en cada mutante, se tomo una muestra de mutantes.
3. En fase 3 se realiza vrt y se aplica a los mutantes que sobrevivieron 

# Resumen Resultados

## Fase 1

| Total mutantes probados | Total Errores Encontrados |
|---|---|
|4546|363|

## Fase 2

| Total mutantes probados | Total Errores Encontrados |
|---|---|
|1110|703|

## Fase 3

| Total mutantes probados | Total Errores Encontrados |
|---|---|
|50|9|

# Resultados

* Una descripción detallada de los resultados se encuentra en
[Detalle](https://github.com/jssosa10/Practico2/wiki/Resultado-de-las-pruebas)
* Los datos originales de la muestra estan disponibles en 
[Datos Muestra](https://github.com/jssosa10/Resultados-Practico2) 
* Los datos completos de los resultados se encuentran en [Datos](https://uniandes-my.sharepoint.com/:u:/g/personal/js_sosa10_uniandes_edu_co/Eb-jVe4zo-RDg2I6AiGHJtABMqAI2ur7ho5amp_6f7svBg?e=VtmqkJ)


