## Dolibarr ERP/CRM
### Tester
Andres Betin
David Saavedra

### Objetivo
Pruebas E2E de enfoque funcional con el fin de detectar defectos en la aplicación, específicamente módulo de recursos humanos (RH), módulo financiero y módulo CRM.

### Resultados
| Id | Módulo | Herramienta | Descripción | Comportamiento esperado | Resultado |
|----|-------------|-------------|-------------|-----------|-----------|
|  1 | RH | Cypress | Login fallido | No poder acceder a la plataforma con un usuario no registrado |esperado|
|  2 | RH | Cypress | Login correcto| Acceder a la plataforma con un usuario registrado |esperado|
|  3 | CRM | Cypress | Creación de terceros | Poder crear un cliente en la plataforma |esperado|
|  4 | Financiero | Cypress | Creación borrador de factura | Poder crear un borrador de factura |esperado|
|  5 | CRM| WEB DRIVER | Visualizar el listado de terceros registrados en la plataforma crm |esperado|
|  6 | Financiero | WEB DRIVER | Ver listado de borradores de factura |esperado|
|  7 | CRM | WEB DRIVER | Ver detalle de un cliente o tercero de la plataforma |esperado|

#### Usabilidad:
El sistema requiere mucha configuración inicial para que el resto de módulos puedan ser utilizados, adicional dicha configuración fue realizada en la plataform HEROKU lo cual aumentó la complejidad de instalación y publicación de la plataforma. 

#### Rendimiento:
El funcionamiento del sistema en la nube con la plataforma heroku, genera grados de latencia entre pruebas de cada funcionalidad, aunque en algunos momentos el almacenamiento de datos presenta demoras superiores a 3 segundos.

### Anexos

1. Login fallido

2. Login correcto

3. Creación de terceros

4. Creación borrador de factura

5. Visualizar listado de terceros

6. Ver listado de borradores de factura

7. Ver detalle de un cliente o tercero
