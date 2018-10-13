## Dolibarr ERP/CRM WEB
Rafael Medrano
<br>

### Objetivo
Encontrar diferencias en las interfaces de la aplicación gráficas de la aplicación utilizando las herramientas Cypress.io y RsembleJS.


### Resultados
1. Cypress : Imagen Base --> [Script](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/monkey_cypress_click.js)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Prueba_vrt/listaTerceros.png)

<br>

Imagen Modificada 
<br>

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Prueba_vrt/listaterceros(1).png)

<br>

2. ResembleJS : Diferencias --> [Script](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20Proyecto%20ramdom/anexos_cypress/monkey_cypress_llenar_campos.js)

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Prueba_vrt/diff_listaterceros.png)

### Aplicación Testing

1. Cypress

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Arquitectura_VRT/interfaz_02.png)

2. ResembleJS

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Arquitectura_VRT/interfaz_03.png)

<br>

![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Arquitectura_VRT/interfaz_04.png)


#### Conclusiones y decisiones arquitecturales: 

1. Las comparaciones de interfaz mostraron diferencias luego de realizar modificaciones en la aplicacion de dolibarr subido a heroku
2. Los tiempos de respuestas se mantienen (Entre 6 a 10 segundos)

<br>
