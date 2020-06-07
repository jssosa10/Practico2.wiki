![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Resultados

## Fase 1 (Triviales)


| APK | Feature |Scenario | conclusión |
|---|---|---|---|
|6 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.TextView.setText(java.lang.CharSequence)' on a null object reference |
|705 mutante|Test Fillup Feature | Save without filling fields| failed to verify: com.evancharlton.mileage.dao.Vehicle com.evancharlton.mileage.dao.Vehicle.loadById(android.content.Context, long): [0x4] register v9|

## Fase 2 (Errores)


| APK | Feature |Scenario | conclusión |
|---|---|---|---|
|9 mutante EJEMPLO| |  | java.lang.NullPointerException ||