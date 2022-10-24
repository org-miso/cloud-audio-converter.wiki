## Escenario y Pruebas de Estrés API REST y Batch

### 1.  ¿Cuál es su entorno de prueba?
La aplicación se esta ejecutando en un Marquina virtual con las siguientes características:
* Sistema Operativo: Ubuntu 18.04.6
* Ram: 4 GB
* Almacenamiento: 20 GB
* CPU: 1 vCPU

### 2.  ¿Cuáles son los criterios de aceptación?



### 3.  ¿Cuáles son los escenarios de prueba?

### 4.  ¿Cuáles son los parámetros de configuración?

### Escenario 1
* #### Restricciones del escenario

### Escenario 2
En este escenario se pone a prueba el servicio para convertir archivos, enviando solicitudes a través de 30 hilos con un periodo de subida de 50 segundos, con un tiempo de respuesta de solicitud de máximo 5000 ms. Se espera el mensaje de éxito para que la prueba sea exitosa.

* #### Restricciones del escenario
- El archivo enviado es de 5.7 MB
- El login de autenticación, debido a que el token expiraba muy rápido

* #### Resultados
