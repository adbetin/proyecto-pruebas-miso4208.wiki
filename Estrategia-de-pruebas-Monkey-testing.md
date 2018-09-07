# Estrategia de pruebas
## Dolibarr
### Descripción de la app bajo pruebas:
Es una aplicación ERP CRM que maneja contactos, proveedores, facturas, ordenes, inventarios agenda entre otros. Es de código abierto y esta desarrollada en php, con una base de datos ya sea en mariaDB, Postgres,MySql. La versión de php sobre la cual está realizada la aplicación es la 5.3
### Contexto de ejecución del proceso de pruebas
| Concepto                          |Valor                                             |
|-----------------------------------|--------------------------------------------------|
| Horas persona                     | 2.5                                              |
| Horas máquina                     | 2.5                                              |
| Infraestructura                   | Local o máquinas de aws en caso de ser requerido |
| Presupuesto de recurso de pruebas |$250000 por persona                                           |
### Objetivos del proceso de pruebas
Pruebas Monkey  testing para evaluar el comportamiento de la interfaz gráfica y encontrar errores en la misma
### Módulos a probar 
1. Módulo de Recursos Humanos (RH).<br>
2. Módulo facturación.<br>
3. Módulo CRM

### Casos de prueba
| Herramienta       | Funcionalidad |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Cypress  |01 clicks aleatorios |
| Cypress  |02 llenar campos aleatoriamente|
| Webdriver.io gremlins.js | 01  clicks en botones y links  |
| Webdriver.io gremlins.js | 02  Llenar campos habilitados para esta acción |
| Webdriver.io gremlins.js | 03 Utilizar scroller |

### Tipos y niveles de pruebas a realizar
Niveles: sistema 

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Cypress y webdriver.io                                                                                  |
| Objetivo de la prueba             | Búsqueda de errores de UI |
| Fecha de realización de la prueba | 06/09/2018                                                                              |
| Responsable de la prueba          | Rafael Medrano                                                                        |


