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
| Presupuesto de recurso de pruebas |$100000                                           |
### Objetivos del proceso de pruebas
Pruebas E2E testing para evaluar la combinación de funcionalidades tiene congruencia con los criterios de aceptación, con el objetivo de encontrar errores
### Funcionalidades a probar
Módulo de empleados y modulo de facturación.
### Tipos y niveles de pruebas a realizar
Niveles: sistema y aceptación.

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Cypress                                                                                  |
| Objetivo de la prueba             | Busqueda de errores en la integración de funcionalidades |
| Fecha de realización de la prueba | 24/08/2018                                                                              |
| Responsable de la prueba          | Andrés Betin                                                                         |
