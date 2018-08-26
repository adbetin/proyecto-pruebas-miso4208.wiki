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
Pruebas E2E testing para evaluar la combinación de funcionalidades tiene congruencia con los criterios de aceptación, con el objetivo de encontrar errores
### Módulos a probar 
1. Módulo de Recursos Humanos (RH).<br>
2. Módulo financiero.<br>
3. Módulo CRM

### Casos de prueba
| Herramienta       | Funcionalidad |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Cypress  | 1. Login fallido (Módulo RH)<br>2. Login correcto (Módulo RH)<br>3. Creación de Terceros (Módulo CRM)<br>4. Creación de borrador de factura (Módulo Financiero)  |
| Webdriver.io |  5. Listado de terceros. (Módulo CRM)<br> 6. Ver listado de borradores de factura. (Módulo Financiero)<br> 7. Ver detalle de tercero. (Módulo CRM)

### Tipos y niveles de pruebas a realizar
Niveles: sistema y aceptación.

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Cypress                                                                                  |
| Objetivo de la prueba             | Búsqueda de errores en la integración de funcionalidades |
| Fecha de realización de la prueba | 24/08/2018                                                                              |
| Responsable de la prueba          | Andrés Betin                                                                         |

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Cypress                                                                                  |
| Objetivo de la prueba             | Búsqueda de errores en la integración de funcionalidades |
| Fecha de realización de la prueba | 25/08/2018                                                                              |
| Responsable de la prueba          | David Saavedra                                                                         |
