## Escenario y Pruebas de Estrés API REST y Batch

### 1.  ¿Cuál es su entorno de prueba?
La aplicación se esta ejecutando en GCP utilizando dos Maquinas virtuales (Api y Worker) con las siguientes características:
* Sistema Operativo: Ubuntu 18.04.6
* Ram: 614 MiB
* Almacenamiento: 10 GB
* CPU: 1 vCPU

Para el manejo de archivos se esta usando una instancia de File Bucket utilizando el servicio de cloud storage de GCP.

### 2.  ¿Cuáles son los criterios de aceptación?
- #### Objetivos
> - Validar el tiempo de respuesta del servicio en condiciones extremas

- #### Limitaciones de tiempo
> - El token de autorización tiene un tiempo de expiración de apenas 15 min

- #### Criterios
> - Tiempo de respuesta máximo de 1.500 ms
> - Cantidad de hilos concurrentes de usuarios

### 3.  ¿Cuáles son los escenarios de prueba?

- Consultar tareas: Obtener las tareas registradas en el sistema
- Crear tarea: Enviar un archivo de 5.7 Mb a convertir y tener una respuesta de que la solicitud fue recibida


### 4.  ¿Cuáles son los parámetros de configuración?

- Hilos concurrentes de 10 a 30 hilos
- Tiempo en que se espera la respuesta 1500ms para el primer escenario a 5000ms para el segundo escenario
- Tiempo de crecimiento: 50 segundos para ir creciendo
- Máximo número de elementos en el cache: 2000
- Retarde de hilo: 5000ms

### Escenario 1
En este escenario se prueba el servicio api/task, que nos devuelve la lista de tareas que existen actualmente, con la finalidad de validar la máxima cantidad de peticiones HTTP por minuto que soporta el API. Para esta prueba se esta utilizando JMeter, el cual fue instalado en una nueva maquina virtual dentro del mismo segmento de red de la aplicación para evitar introducir latencia en la prueba. El tiempo de respuesta promedio de la
página debe ser de máximo 1.500 ms para ser considerada exitosa.

A continuación se puede descargar el archivo JMX con el primer escenario:

[Escenario 1](https://drive.google.com/file/d/1416h4YnSYW0i2ojggJUoeIc0WMk-b1LP/view?usp=share_link)

* #### Restricciones del escenario
- Tiempo de respuesta promedio 1.500 ms
- 1% o menos de errores

#### Resultados
Los resultados muestran que con la capacidad actual el porcentaje de falla es del 8.33% lo cual mejoro significativamente con respecto a la anterior iteración.

<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/203186984-ab3488dd-974c-4dc1-a1c5-bd566897694e.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/203187020-0ae97471-0d45-43ab-a1b9-5424cd4f2c52.png">
<img width="860" alt="image" src="https://user-images.githubusercontent.com/3527273/203187060-f359f7ea-1670-4fa7-82f8-a04134604e1f.png">
<img width="884" alt="image" src="https://user-images.githubusercontent.com/3527273/203187107-c59e31f7-c691-4774-9fbc-65231604ac36.png">
<img width="878" alt="image" src="https://user-images.githubusercontent.com/3527273/203187158-27367d9e-740c-49ca-9b9b-70b754e8c4c9.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/203187261-3fe6aa44-a2e6-40a6-89ea-e3c12ba629fb.png">
<img width="880" alt="image" src="https://user-images.githubusercontent.com/3527273/203187322-d7d4ae18-e4bd-45b4-a81f-42533d030c3c.png">




### Escenario 2
En este escenario se pone a prueba el servicio para convertir archivos, enviando solicitudes a través de 30 hilos con un periodo de subida de 50 segundos, con un tiempo de respuesta de solicitud de máximo 5000 ms. Se espera el mensaje de éxito para que la prueba sea exitosa.

A continuación se puede descargar el archivo JMX con el segundo escenario:

[Escenario 2](https://drive.google.com/file/d/14Df0XHLOwZW7UYrWapbSpj0z_JnU9c_D/view?usp=share_link)

* #### Restricciones del escenario
- El archivo enviado es de 5.7 MB
- El login de autenticación, debido a que el token expiraba muy rápido

* #### Resultados
A pesar de algunos ajustes en el servicio, no se obtuvo el resultado esperado, si bien esta vez se logro pasar del 5.26% de éxito al 70.18% aun se puede mejorar el servicio para mejorar los tiempos de respuesta, el servicio en todo caso respondió de manera exitosa pero no el los tiempos esperados.

<img width="885" alt="image" src="https://user-images.githubusercontent.com/3527273/203183472-7b5f2ad2-95e2-4374-818d-5b7fb8fae7cf.png">
<img width="878" alt="image" src="https://user-images.githubusercontent.com/3527273/203183566-258f8ee6-5784-4a30-843c-af71e90d1587.png">
<img width="859" alt="image" src="https://user-images.githubusercontent.com/3527273/203183645-dc9d343f-df60-465f-81af-5af0d4a50775.png">
<img width="879" alt="image" src="https://user-images.githubusercontent.com/3527273/203183707-f907e887-6a8c-462d-be90-d1881cae175f.png">
<img width="880" alt="image" src="https://user-images.githubusercontent.com/3527273/203183759-966b3bc8-7700-4d4d-baca-35ecb87afacb.png">
<img width="884" alt="image" src="https://user-images.githubusercontent.com/3527273/203183820-b448acfc-663a-4fe3-bc55-8f4f30aa5c3d.png">
<img width="879" alt="image" src="https://user-images.githubusercontent.com/3527273/203183894-c955a2e6-e45d-43ea-8544-dbe6c84c3028.png">

