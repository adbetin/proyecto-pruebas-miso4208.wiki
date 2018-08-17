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