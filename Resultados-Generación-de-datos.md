## Generación de datos
David Saavedra
<br>

### Objetivo
Generar datos de SQL que sean realistas y puedan ser aplicados directamente en la base de datos para probar capacidad de la misma


### Resultados
1. Consumo desde el API : ![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Arquitectura%20Generacio%CC%81n%20automatica%20de%20datos/Captura%20de%20pantalla%202018-10-13%20a%20la(s)%2011.15.36%20a.%20m..png)

2. Consumo desde aplicación:![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Arquitectura%20Generacio%CC%81n%20automatica%20de%20datos/Captura%20de%20pantalla%202018-10-13%20a%20la(s)%2011.16.05%20a.%20m..png)

3. Resultados: ![](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Arquitectura%20Generacio%CC%81n%20automatica%20de%20datos/Captura%20de%20pantalla%202018-10-13%20a%20la(s)%2011.16.19%20a.%20m..png)



#### Conclusiones y decisiones arquitecturales: 

1. La arquitetura funciona, se generan los datos en la interfaz y en la API
2. Los tiempos de respuesta son dependientes de la cantidad de filas
3. La arquitectura se puede extenser para exportar los datos en otros formatos