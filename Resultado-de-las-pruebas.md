![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Resultados

## Fase 1 (Triviales)


| APK | Feature |Scenario | conclusión |
|---|---|---|---|
|6 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.TextView.setText(java.lang.CharSequence)' on a null object reference |
|705 mutante|Test Fillup Feature | Save without filling fields| failed to verify: com.evancharlton.mileage.dao.Vehicle com.evancharlton.mileage.dao.Vehicle.loadById(android.content.Context, long): [0x4] register v9|
|1055 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: android.view.InflateException: Binary XML file line #5: Binary XML file line #5: Error inflating class com.evancharlton.mileage.views.CursorSpinner|
|1660 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.Mileage}: java.lang.IllegalArgumentException: tag must be non-null|
|2840 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: android.view.InflateException: Binary XML file line #5: Binary XML file line #5: Error inflating class com.evancharlton.mileage.views.CursorSpinner|
|2916 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: android.view.InflateException: Binary XML file line #14: Binary XML file line #14: Error inflating class |
|3523 mutante|Test Fillup Feature | Save without filling fields| failed to verify: void com.evancharlton.mileage.FillupActivity.populateUI(): [0x23] register v3 has type Zero/null but expected Long (Low Half) (declaration of 'com.evancharlton.mileage.FillupActivity' appears in /data/app/com.evancharlton.mileage-wG_vXTfNb54Ix4uQ5lnM0g==/base.apk) |
|3626 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.EditText.setHint(java.lang.CharSequence)' on a null object reference |
|3747 mutante|Test Fillup Feature | Save without filling fields| failed to verify: double com.evancharlton.mileage.math.Calculator.averageEconomy(com.evancharlton.mileage.dao.Vehicle, com.evancharlton.mileage.dao.FillupSeries): [0x9] wide register v2 has type Double (Low Half)/Zero/null (declaration of 'com.evancharlton.mileage.math.Calculator' appears in /data/app/com.evancharlton.mileage-XTCGdkFjU6pPEHXTHjhG0g==/base.apk) |
|4097 mutante|Test Fillup Feature | Save without filling fields|java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.EditText.setHint(java.lang.CharSequence)' on a null object reference |

## Fase 2 (Errores)

| APK | Feature |Scenario | Conclusión |
|---|---|---|---|
|1 | Show all Statistics | Show general statistics | java.lang.NullPointerException |
|95 | Manage all Vehicles | Retrieve "Car" vehicle type | java.lang.NullPointerException |
|121 | Manage all Vehicles| Show vehicle form | java.lang.VerifyError: register index out of range|
|147 | Record fillup events & show history | Record fillup events | (no cumple con oráculo) |
|171 | Show all Statistics | Show "Fuel economy" statistics | android.content.res.Resources$NotFoundException: String resource ID #0x0|
|1003 | Show all Statistics | Show "Distance between fillups" statistics | android.content.res.Resources$NotFoundException: String resource ID #0x0 ||
|1035 | Show all Statistics | Show "Smallest fillup" detailed statistics | (no cumple con oráculo) |
|1375 | Manage all Vehicles | Update "Sedan" vehicle type  | (no cumple con oraculo) |
|2040 | Record fillup events & show history | Show history | (no cumple con oraculo) |
|2058 | Record fillup events & show history | Show history | (no cumple con oraculo) |

## Fase 3 (VRT)

### Resultados

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_1_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
|23|Cross functionality |Show Service Intervals Template|  Se detiene la aplicación |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_2_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 31 | Cross functionality |Show Service Intervals  |  Se detiene la aplicación |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_3_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 26 | Cross functionality |Show Service Intervals Template  |  Se detiene la aplicación |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_4_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 300 |  Cross functionality   | Show import   |  No se importa el back up |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_5_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 25 | Cross functionality   |	Show Service Intervals Template   |  Se detiene la aplicación |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_6_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 24 |  Cross functionality |	Show Service Intervals Template   |  Se detiene la aplicación |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_7_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 9 |  Cross functionality   | Show import   |  Se detiene la aplicación |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_8_new.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 123 | Cross functionality    |  Show Service Intervals   |  No estan los inputs "When to remind" |

![](https://raw.github.com/jssosa10/Practico2/master/common/images/VRT_9.jpeg)

| APK | Feature | Scenario |  Diferencia|
|---| --- | --- | ---|
| 1220 |Record fillup events & show history |Show fillup form|  Se detiene la aplicación |