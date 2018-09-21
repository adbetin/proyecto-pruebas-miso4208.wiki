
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
Pruebas VRT para encontrar regresiones en términos de la interfaz de usuario entre la versión anterior de Dolibar y la versión Alfa
### Módulos a probar 
1. Módulo de Recursos Humanos (RH).<br>
2. Módulo facturación.<br>
3. Módulo CRM

### Escenarios de prueba
| Herramienta       | Funcionalidad |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Resemble.js  | Login correcto (Módulo RH)  |
| Resemble.js | Listado de Terceros (Módulo CRM) |
| Resemble.js | Ver detalle de Tercero (Módulo CRM)|

### Tipos y niveles de pruebas a realizar
Niveles: sistema 

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Cypress y Resemble.js                                                                                 |
| Objetivo de la prueba             | Búsqueda de regresiones UI |
| Fecha de realización de la prueba | 21/09/2018                                                                              |
| Responsable de la prueba          | Rafael medrano                                                                        |


