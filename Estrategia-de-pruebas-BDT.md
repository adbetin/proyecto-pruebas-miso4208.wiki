# Estrategia de pruebas BDT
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
Pruebas BDT testing para evaluar el comportamiento de la interfaz gráfica y encontrar errores en la misma
### Módulos a probar 
1. Módulo de Recursos Humanos (RH).<br>
2. Módulo facturación.<br>
3. Módulo CRM

### Escenarios de prueba
| Herramienta       | Funcionalidad |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Cucumber  | Login fallido (Módulo RH)  |
| Cucumber | Login correcto (Módulo RH)|
| Cucumber | Creación de Terceros (Módulo CRM)|

### Tipos y niveles de pruebas a realizar
Niveles: sistema 

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Cucumber / webdriver.io                                                                                  |
| Objetivo de la prueba             | Búsqueda de errores de UI |
| Fecha de realización de la prueba | 11/09/2018                                                                              |
| Responsable de la prueba          | Rafael Medrano                                                                        |


## Wikipedia Android
### Descripción de la app bajo pruebas:
Aplicación móvil para sistema operativo android de la popular enciclopedia libre, desarrollada utilizando JDK 8 y android studio
### Contexto de ejecución del proceso de pruebas
| Concepto                          |Valor                                             |
|-----------------------------------|--------------------------------------------------|
| Horas persona                     | 2.5                                              |
| Horas máquina                     | 2.5                                              |
| Infraestructura                   | Local  |
| Presupuesto de recurso de pruebas |$250000 por persona                                           |
### Objetivos del proceso de pruebas
Pruebas BDT para evaluar el comportamiento de la aplicación y encontrar errores en la misma
### Módulos a probar 
Aplicación móvil android

### Casos de prueba
| Herramienta       | Funcionalidad |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Calabash  | Login correcto |
| Calabash  | Buscar contenido |


### Tipos y niveles de pruebas a realizar
Niveles: sistema 

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Android studio                                                                                 |
| Objetivo de la prueba             | Búsqueda de errores de UI |
| Fecha de realización de la prueba | 10/09/2018                                                                              |
| Responsable de la prueba          | David Saavedra                                                                       |

## k9-mail Android
### Descripción de la app bajo pruebas:
Cliente de correco electronico móvil para android de código abierto escrita en Java junto con el SDK de Android Los requerimientos solicitados son por la aplicación son: Android SDK Build-tools 24.0.3 SDK Platform 24 Android Support Repository Android Support Library
### Contexto de ejecución del proceso de pruebas
| Concepto                          |Valor                                             |
|-----------------------------------|--------------------------------------------------|
| Horas persona                     | 2.5                                              |
| Horas máquina                     | 2.5                                              |
| Infraestructura                   | Local  |
| Presupuesto de recurso de pruebas |$250000 por persona                              |
### Objetivos del proceso de pruebas
Pruebas BDT para evaluar el comportamiento de la aplicación y encontrar errores en la misma
### Módulos a probar 
Aplicación móvil android

### Casos de prueba
| Herramienta       | Funcionalidad |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Calabash | Bandeja de mensajes |
| Calabash  | Envío de correo |


### Tipos y niveles de pruebas a realizar
Niveles: sistema 

Tipo de prueba:

| Concepto                          | Valor                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|
| Método de prueba                  | Computarizada utilizando Android studio                                                                                 |
| Objetivo de la prueba             | Búsqueda de errores en la aplicación|
| Fecha de realización de la prueba | 11/09/2018                                                                              |
| Responsable de la prueba          | Andrés Betin                                                                       |