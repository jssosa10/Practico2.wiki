![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Proceso de ejecución

Para encontrar la mayoría de mutantes en el menor tiempo posible, se realizo la siguiente estrategia:

1. En fase 1 se realizo un script (test) que duraba 9 segundos en cada mutante y paso por todos los mutantes y 
   logro matar todos los mutantes triviales.
2. En fase 2 se creo los scripts crost, fileup, statdistic y vehicule recorrian la aplicacion y se demoraban en promedio 
   5min en cada mutante, se tomo una muestra de mutantes.
3. En fase 3 se realiza vrt y se aplica a los mutantes que sobrevivieron 


# Descripción de los Mutantes

1. Mutante 1:
 + Descripción del caso de pruebas que reproduce el defecto, incluyendo el apk en el que se encontró un defecto

 + Script o código que reproduce el defecto detallando la herramienta/tecnología usada

 + Descripción del error, ej, null pointer exception, timeout, texto inválido, etc.

 + No olvide que es regresión, por lo tanto se debe usar VRT cuando aplique

# Resumen Resultados

## Fase 1

| Total mutantes probados | Total Errores Encontrados |
|---|---|
|4546|363|

## Fase 2

| Total mutantes probados | Total Errores Encontrados |
|---|---|
|1110|703|


