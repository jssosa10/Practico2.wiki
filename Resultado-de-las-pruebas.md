![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Resultados

## Fase 1 (Triviales)


| APK | Feature |Scenario | conclusión |
|---|---|---|---|
|6 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.TextView.setText(java.lang.CharSequence)' on a null object reference |
|705 mutante|Test Fillup Feature | Save without filling fields| failed to verify: com.evancharlton.mileage.dao.Vehicle com.evancharlton.mileage.dao.Vehicle.loadById(android.content.Context, long): [0x4] register v9|
|1055 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: android.view.InflateException: Binary XML file line #5: Binary XML file line #5: Error inflating class com.evancharlton.mileage.views.CursorSpinner|
|2840 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: android.view.InflateException: Binary XML file line #5: Binary XML file line #5: Error inflating class com.evancharlton.mileage.views.CursorSpinner|
|2916 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: android.view.InflateException: Binary XML file line #14: Binary XML file line #14: Error inflating class |
|3523 mutante|Test Fillup Feature | Save without filling fields| failed to verify: void com.evancharlton.mileage.FillupActivity.populateUI(): [0x23] register v3 has type Zero/null but expected Long (Low Half) (declaration of 'com.evancharlton.mileage.FillupActivity' appears in /data/app/com.evancharlton.mileage-wG_vXTfNb54Ix4uQ5lnM0g==/base.apk) |
|3626 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.EditText.setHint(java.lang.CharSequence)' on a null object reference |
|3747 mutante|Test Fillup Feature | Save without filling fields| failed to verify: double com.evancharlton.mileage.math.Calculator.averageEconomy(com.evancharlton.mileage.dao.Vehicle, com.evancharlton.mileage.dao.FillupSeries): [0x9] wide register v2 has type Double (Low Half)/Zero/null (declaration of 'com.evancharlton.mileage.math.Calculator' appears in /data/app/com.evancharlton.mileage-XTCGdkFjU6pPEHXTHjhG0g==/base.apk) |
|4097 mutante|Test Fillup Feature | Save without filling fields|java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.EditText.setHint(java.lang.CharSequence)' on a null object reference |

## Fase 2 (Errores)|
|1660 mutante|Test Fillup Feature | Save without filling fields| java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.Mileage}: java.lang.IllegalArgumentException: tag must be non-null|

| APK | Feature |Scenario | conclusión |
|---|---|---|---|
|9 mutante EJEMPLO| |  | java.lang.NullPointerException ||