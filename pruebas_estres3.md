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

A continuación la configuración del escenario

<img src="https://lh3.googleusercontent.com/d/15Pmh-U2Oycf7di8C1GtGU8T7_FEvgP_K"> 
<img src="https://lh3.googleusercontent.com/d/15kV9ZZ8CK4hLYLOhB4OJHW6K5F8z3S9R"> 
<img src="https://lh3.googleusercontent.com/d/18D7UA2NHFgijZHJ-KKI9fMh7lbNV_p7q"> 
<img src="https://lh3.googleusercontent.com/d/1bJmLSrjDkryK2dXRtLyrcIwMFxo3A6VB">  <img src="https://lh3.googleusercontent.com/d/1ftF_XdNsn8RbE4M_DQLeTClm8xsw7kSF"> <img src="https://lh3.googleusercontent.com/d/1n_uumpLPONrEBjS59NOzknw7Nn2wgPok">   <img src="https://lh3.googleusercontent.com/d/1y_eQOYje3OFSdVdbMQ8Pk3EzPAxwDINY">
<img src="https://lh3.googleusercontent.com/d/1sEBpCEPMo5sSMpsw8rTlczarqrVIkCqL">

- [test.csv](https://drive.google.com/file/d/1UTM208QU9j0M6imLyZG83J5MRX3GejEu/view?usp=sharing)
- [summary-report.csv](https://drive.google.com/file/d/1NlXKHJKL1uEyv9S1zZ4dkmay7MEFhJy7/view?usp=sharing)
- [test_results.csv](https://drive.google.com/file/d/1J1vPASTsLzeUDnBP3gII197AAR4-97Pq/view?usp=sharing)
- [jmeter-escenario-1-cloud.jmx](https://drive.google.com/file/d/14Df0XHLOwZW7UYrWapbSpj0z_JnU9c_D/view?usp=sharing)

* #### Restricciones del escenario
- El archivo enviado es de 5.7 MB
- El login de autenticación, debido a que el token expiraba muy rápido

* #### Resultados
Se obtuvo el resultado esperado, teniendo en cuenta las limitaciones de espacio de almacenamiento y memoria, se enviaron 1000 muestras de las cuales se crearon 865 registros con un error del 20.5%.

<img src="https://lh3.googleusercontent.com/d/1ebcMuBx4nsLyiP21FuPhkGZmnh0y-9OI">
<img src="https://lh3.googleusercontent.com/d/1qebOEjettwoNlCSiVlobGYkJEsiu8ZpD">
