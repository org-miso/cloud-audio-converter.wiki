## Escenario y Pruebas de Estrés API REST y Batch

### 1.  ¿Cuál es su entorno de prueba?
La aplicación se esta ejecutando en GCP App Engine Flexible con con las siguientes características:
* Auto Scaling (% de utilizacion de cpu 0.5)
* Minimo de Instancias 2, Maximo 5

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
En este escenario se prueba el servicio api/task, que nos devuelve la lista de tareas que existen actualmente, con la finalidad de validar la máxima cantidad de peticiones HTTP por minuto que soporta el API. Para esta prueba se esta utilizando JMeter. El tiempo de respuesta promedio de la
página debe ser de máximo 1.500 ms para ser considerada exitosa.

A continuación se puede descargar el archivo JMX con el primer escenario:

[Escenario 1](https://drive.google.com/file/d/1ALIUcTReHzXoCBNs4lxW88Z080SzS8n8/view?usp=share_link)

* #### Restricciones del escenario
- Tiempo de respuesta promedio 1.500 ms
- 1% o menos de errores

#### Resultados
Los resultados muestran que con la capacidad actual el porcentaje de falla es del 93.33% con un porcentaje de éxito del 6.67%, esto se debe a que la aplicación no esta respondiendo en los tiempos esperados, a pesar de ser solicitudes exitosas.

<img width="884" alt="image" src="https://user-images.githubusercontent.com/3527273/204696706-362979a2-d094-4ee5-9e2c-e7ebfcc994bf.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/204696757-abdd03ba-abcd-4ac9-8d85-58991c882611.png">
<img width="855" alt="image" src="https://user-images.githubusercontent.com/3527273/204696797-2dcbbf1c-c3b3-48c9-a2b5-e2278a77ad21.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/204696915-99822637-9658-4a55-9efd-08e32b243ad3.png">
<img width="884" alt="image" src="https://user-images.githubusercontent.com/3527273/204696998-30f20303-841d-4116-80e0-438f40e440eb.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/204697414-fd9c3aab-e14c-4371-9957-e4c7d2a9ce72.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/204697638-a803db8a-0549-449f-9132-84d66aad917f.png">


### Escenario 2
En este escenario se pone a prueba el servicio para convertir archivos, enviando solicitudes a través de 30 hilos con un periodo de subida de 50 segundos, con un tiempo de respuesta de solicitud de máximo 5000 ms. Se espera el mensaje de éxito para que la prueba sea exitosa.

A continuación se puede descargar el archivo JMX con el segundo escenario:

[Escenario 2](https://drive.google.com/file/d/14Df0XHLOwZW7UYrWapbSpj0z_JnU9c_D/view?usp=share_link)

* #### Restricciones del escenario
- El archivo enviado es de 5.7 MB
- El login de autenticación, debido a que el token expiraba muy rápido

* #### Resultados
A pesar de algunos ajustes en el servicio, no se obtuvo el resultado esperado, si bien esta vez se logro pasar del 5.26% de éxito al 70.18% aun se puede mejorar el servicio para mejorar los tiempos de respuesta, el servicio en todo caso respondió de manera exitosa pero no el los tiempos esperados.



