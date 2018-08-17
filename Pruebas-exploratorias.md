## Dolibarr ERP/CRM
### Tester
Andres Betin
### Objetivo
Pruebas exploratorias de enfoque funcional y no funcional con el fin de detectar defectos en la aplicación, específicamente módulo de empleados y modulo de facturación.

### Resultados
| Id | Descripción | Comportamiento esperado | Resultado |
|----|-------------|-----------|-----------|
|  1 |Creación de empleado|Crear empleado con todos los datos necesarios|esperado|
|  2 |Listado de empleado|Se listan los empleados a partir de elementos almacenados|esperado|
|  3 |Edición de empleados|Se modifican los datos respecto a los cambios ingresados en el formulario|esperado|
|  4 |Eliminación de empleados|Se elimina el empleado de la lista de activos|esperado|
|  5 |Creación de Facturas|Crear facturas relacionadas a los terceros creados anteriormente|esperado|
|  6 |Edición de Facturas|Modificar valores especificados con anterioridad en alguna de las facturas|esperado|

### Requerimientos no funcionales
#### Usabilidad:
El sistema requiere mucha configuración inicial para que el resto de módulos puedan ser utilizados

#### Rendimiento:
El funcionamiento del sistema en una máquina local, con un solo usuario es óptimo, aunque en algunos momentos el almacenamiento de datos presenta demoras superiores a 1 segundo.

### Anexos
1. Creación de empleados
![Detalle Empleado](https://raw.githubusercontent.com/adbetin/proyecto-pruebas-miso4208/master/imagenes/dolibarr%20(15).PNG)
2. Creación de tercero
![Detalle tercero](https://raw.githubusercontent.com/adbetin/proyecto-pruebas-miso4208/master/imagenes/dolibarr%20(17).PNG)
3. Creación de factura
![Detalle Factura](https://raw.githubusercontent.com/adbetin/proyecto-pruebas-miso4208/master/imagenes/dolibarr%20(22).PNG)

## Wikipedia IOS
### Tester
David Saavedra
### Objetivo
Pruebas exploratorias de enfoque funcional y no funcional con el fin de detectar defectos en la aplicación, específicamente funcionalidad de búsqueda

### Resultados

| Id | descripción                                              | resultado                                                       |
|----|----------------------------------------------------------|-----------------------------------------------------------------|
| 1  | Busqueda con caracteres especiales                       | esperado                                                        |
| 2  | Búsqueda vacia                                           | esperado                                                        |
| 3  | Eliminación de la conexión                               | esperado                                                        |
| 4  | Busqueda de solo letras                                  | esperado                                                        |
| 5  | Uso del botón atrás                                      | esperado                                                        |
| 6  | Mano sobre la pantalla                                   | esperado                                                        |
| 7  | Borrado de historicos                                    | esperado                                                        |
| 8  | Limpieza de caché                                        | No borra los historiales de búsqueda                            |
| 9  | Cambio de colores de pantalla                            | esperado                                                        |
| 10 | Uso de links sobre los articulos                         | esperado                                                        |
| 11 | Busqueda de palabras dentro de articulo                  | esperado                                                        |
| 12 | presión link articulo, cambio de idioma, botón atrás     | esperado                                                        |
| 13 | Agregar más idiomas a las búsquedas                      | esperado                                                        |
| 14 | Eliminar todos los idiomas                               | esperado                                                        |
| 15 | Activación de la localización                            | esperado                                                        |
| 16 | Busqueda por localización e intermitencia en la conexión | esperado                                                        |
| 17 | Ampliación de imágenes de un artículo                    | esperado                                                        |
| 18 | Redirección a wikipedia aplicación web                   | El atrás no se realiza a la aplicación                          |
| 19 | Switch de manejo de idiomas a buscar                     | esperado                                                        |
| 20 | Scrollbar y navegabilidad                                | esperado                                                        |
| 21 | Ampliación de mapas                                      | No se realiza de la manera correcta y quedan pequeńos los mapas |
| 22 | Articulos mas leidos en mapas                            | esperado                                                        |
| 23 | Accesos rapidos a idiomas                                | esperado                                                        |
| 24 | Guardar articulo                                         | esperado                                                        |
| 25 | Consulta de articulo guardado                            | esperado                                                        |
| 26 | Busquedas separadas por coma                             | esperado                                                        |
| 27 | Buscando urls en el navegador                            | esperado                                                        |
| 28 | Busqueda de palabras con errores ortográficos            | esperado                                                        |
| 29 | Uso de l teclado                                         | esperado                                                        |
| 30 | Sugerencias mientras se escribe                          | esperado                                                        |
| 31 | Recuperación de seńal de GPS                             | No es detectada automáticamente                                 |
| 32 | Recuperando articulos guardados sin conexión             | esperado                                                        |
| 33 | Cancelar busqueda                                        | Hay que seleccionar el botón varias veces                       |
| 34 | Uso del boton explorar                                   | esperado                                                        |
| 35 | Uso del boton aleatorio                                  | esperado                                                        |
| 36 | Latencia                                                 | esperado                                                        |
| 37 | Lectura de articulo cargado sin conexión                 | esperado                                                        |
| 38 | Recuperación de conexión a internet                      | No es detectada automáticamente                                 |
| 39 | Calidad de imágenes                                      | esperado                                                        |
| 40 | Latencia de respuesta de botones                         | Algunos botones son demorados en responder                      |

### Requerimientos no funcionales
#### Usabilidad:
El sistema se comporta bien en el dispositivo sin embargo en algunas ocaciones los botones requieren de varios estímulos para funcionar

#### Rendimiento:
El funcionamiento es rápido a pesar de que se encuentra en un dispositivo antiguo(IPAD 2) y no se está trabajando con la ultima versión
Cuando falla la conexión no se presentan latencias

### Anexos
1. Crontol de historial
![Control de historial](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20exploratorias%20wikipedia/1.png)
2. Manejo de mapas
![Manejo de mapas](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20exploratorias%20wikipedia/2.png)
3. Cambios de apariencia
![Cambios de apariencia](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20exploratorias%20wikipedia/3.png)
4. Cambios de idioma
![Cambios de apariencia](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20exploratorias%20wikipedia/4.png)
5. Artículos
![Artículos](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20exploratorias%20wikipedia/6.png)
6. Configuración
![Configuración](https://github.com/adbetin/proyecto-pruebas-miso4208/blob/master/Pruebas%20exploratorias%20wikipedia/7.png)
