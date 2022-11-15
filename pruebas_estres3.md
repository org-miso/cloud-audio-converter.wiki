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

<img width="860" alt="image" src="https://user-images.githubusercontent.com/3527273/201819795-45fa6209-3e38-4041-9c76-3bd94ea00b0f.png">
<img width="551" alt="image" src="https://user-images.githubusercontent.com/3527273/201819864-a9e40246-47ca-4e57-8e0e-34d663e091b5.png">
<img width="898" alt="image" src="https://user-images.githubusercontent.com/3527273/201819916-f8530977-af00-4d97-8263-aa39945b79f0.png">
<img width="875" alt="image" src="https://user-images.githubusercontent.com/3527273/201820075-9f4c7408-2b4d-4a74-92e4-6d48c1b10db9.png">
<img width="914" alt="image" src="https://user-images.githubusercontent.com/3527273/201820199-be6bb57e-f71f-4062-bad9-0b1f715c2b9e.png">
<img width="902" alt="image" src="https://user-images.githubusercontent.com/3527273/201820249-19dc858c-caa1-475a-bd40-b21101bb923e.png">
<img width="902" alt="image" src="https://user-images.githubusercontent.com/3527273/201820351-45b129e0-8567-4ccb-92da-c62d241552e2.png">



### Escenario 2
En este escenario se pone a prueba el servicio para convertir archivos, enviando solicitudes a través de 30 hilos con un periodo de subida de 50 segundos, con un tiempo de respuesta de solicitud de máximo 5000 ms. Se espera el mensaje de éxito para que la prueba sea exitosa.

A continuación se puede descargar el archivo JMX con el segundo escenario:

[Escenario 2](https://drive.google.com/file/d/14Df0XHLOwZW7UYrWapbSpj0z_JnU9c_D/view?usp=share_link)

* #### Restricciones del escenario
- El archivo enviado es de 5.7 MB
- El login de autenticación, debido a que el token expiraba muy rápido

* #### Resultados
No se obtuvo el resultado esperado, debido a que los tiempos de respuesta del servicio se incrementaban a medida que aumentaba el volumen de solicitudes, el servicio en todo caso respondió de manera exitosa pero no el los tiempos esperados.

<img width="434" alt="image" src="https://user-images.githubusercontent.com/3527273/201825569-5303f93f-6d26-4bd4-b6b9-2943e4409ac2.png">
<img width="437" alt="image" src="https://user-images.githubusercontent.com/3527273/201825656-79ecbd80-5cc5-44d4-972e-3a6316c57b08.png">
<img width="874" alt="image" src="https://user-images.githubusercontent.com/3527273/201825699-942e2c9c-f8f8-4e69-b7a1-c7b66f1d14b7.png">
<img width="866" alt="image" src="https://user-images.githubusercontent.com/3527273/201825762-f89e98ca-752c-46c5-82e2-e063848ec7fe.png">
<img width="881" alt="image" src="https://user-images.githubusercontent.com/3527273/201826148-3678d0ca-4fbc-42a0-91ce-5c624b4dc624.png">
<img width="887" alt="image" src="https://user-images.githubusercontent.com/3527273/201826241-e02da0f3-dc2d-4a86-8c36-29b57703f9a7.png">
<img width="883" alt="image" src="https://user-images.githubusercontent.com/3527273/201826302-d967fdef-e860-433b-8b2f-dff3d0ee4ed6.png">
<img width="884" alt="image" src="https://user-images.githubusercontent.com/3527273/201826535-269c88af-0ebe-45fd-88f5-b4b3344a0ade.png">



