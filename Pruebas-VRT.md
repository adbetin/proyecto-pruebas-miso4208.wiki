## Dolibarr ERP/CRM WEB
Rafael Medrano
<br>

### Objetivo
Encontrar errores producto de interacciones poco convencionales con la interfaz gráfica de la aplicación utilizando la herramienta CUCUMBER.

### Resultados

1. CUCUMBER --> [Feature](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20BDT/Cucumber/dolibar.feature) / 
[Steps](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20BDT/Cucumber/step-definitions/index.js)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20BDT/Cucumber/cucumber_dolibar.png)

#### Conclusiones y decisiones arquitecturales: 

1. La aplicación responde de manera normal a la mayoría de las interacciones poco convencionales en la interfaz gráfica.
2. Se presentaron fallas en ejecución de las pruebas con Gremlins-webdriver.
3. Los tiempos de respuestas se mantienen (Entre 6 a 10 segundos)

<br>

## Wikipedia para android
### Tester
David Saavedra
<br>


### Objetivo
Encontrar errores en la aplicación dado un conjunto de pasos definidos que provocan cierto comportamiento específico

### Resultados
![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20BDT/Calabash/Pruebas%201.png)

#### Conclusiones y decisiones arquitecturales: 

1. La aplicación responde a los steps definidos, sin embargo hay algunos eventos que no ocurren todas las veces
2. El emulador debe ejecutarse en una  maquina de altas especificaciones para que responda correctamente a la prueba
3. No fue posible seleccionar el boton de menú de la aplicación
4. Muchas veces calabash presentaba timeout o no ejecutaba las tareas y presentaba error

## K9 MAIL
### Tester
David Saavedra
<br>


### Objetivo
Encontrar errores en la aplicación dado un conjunto de pasos definidos que provocan cierto comportamiento específico

### Resultados
![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20BDT/Calabash/Pruebas%202.png)

#### Conclusiones y decisiones arquitecturales: 

1. La aplicación responde a los steps definidos
2. Hay que realizar el login en todas las pruebas
3. En algunos casos las esperas presentaron timeout debido a demoras en la aplicación
4. No se presentaron errores en la ejecución

