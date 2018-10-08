## Dolibarr ERP/CRM WEB
Rafael Medrano
<br>

### Objetivo
Encontrar errores producto de interacciones poco convencionales con la interfaz gráfica de la aplicación utilizando las herramientas Cypress.io y Gremlins-webdriver.


### Resultados
1. Cypress : clicks aleatorios --> [Script](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/monkey_cypress_click.js)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/click_cualquierlado.png)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/clickEnCualquierSitio.png)

<br>

2. Cypress : LLenar campos aleatorios --> [Script](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/monkey_cypress_llenar_campos.js)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/llenarCamposAleatorios.png)

<br>

3. Gremlins-webdriver: Click,Scroller,LLneado de datos --> [Script](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexosgremlins-test/dolibarr_gremlins-test.js)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexosgremlins-test/pruebaGremLinsDolibar.png)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexosgremlins-test/prueba_Final_dolibar.png)
<br>

### **Falla presentada**

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexosgremlins-test/falladetectadawebdriver.png)
<br>
#### Conclusiones y decisiones arquitecturales: 

1. La aplicación responde de manera normal a la mayoría de las interacciones poco convencionales en la interfaz gráfica.
2. Se presentaron fallas en ejecución de las pruebas con Gremlins-webdriver.
3. Los tiempos de respuestas se mantienen (Entre 6 a 10 segundos)

<br>
