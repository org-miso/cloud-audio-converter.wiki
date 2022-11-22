## Arquitectura, conclusiones y consideraciones

## Vista de Despliegue
Para esta iteración se cambio la cola de mensajes que funcionaba con redis y celery al servicio de Publicador/Subscriptor de GCP. Además se incluye un balanceador de carga para el componente Worker y se añade un servicio de backend al balanceador de carga del Webserver el cual ahora apunta a dos grupos de instancias autoescalables, uno en america y el otro en europa.
<img src="https://user-images.githubusercontent.com/3527273/203191327-2d8f35da-dfc4-4a94-a499-6b8de028f6ae.png">


## Vista Funcional
<img src="https://lh3.googleusercontent.com/d/1h_onsf4RZ2_T4vzQ4C8X7XOu5515l0m6">


## Vista de Contexto

<img src="https://lh3.googleusercontent.com/d/1OAaz3rmEW88aeK0iQIuB9339cLIVR9UW">


## Vista de Información

<img src="https://lh3.googleusercontent.com/d/11L4g8OwfYVZyqT84MOFNm6f0ynAXVChc">

## Politicas de autoscaling

### Grupo de instancias de Webserver de la zona us-central-1a (Norte America)
* **Modo de ajuste de escala automático:** Agrega y quita instancias del grupo
* **Número mínimo de instancias:** 1
* **Número máximo de instancias:** 3
* **Tipo de métrica:** Uso de balanceo de cargas HTTP
* **Uso de balanceo de cargas HTTP objeto:** 50%

### Grupo de instancias de Webserver de la zona europe-central2-a (Europa central)
* **Modo de ajuste de escala automático:** Agrega y quita instancias del grupo
* **Número mínimo de instancias:** 1
* **Número máximo de instancias:** 3
* **Tipo de métrica:** Uso de balanceo de cargas HTTP
* **Uso de balanceo de cargas HTTP objeto:** 50%

### Grupo de instancias de Worker de la zona us-central-1a  (Norte America)
* **Modo de ajuste de escala automático:** Agrega y quita instancias del grupo
* **Número mínimo de instancias:** 1
* **Número máximo de instancias:** 3
* **Tipo de métrica:** Fila de Cloud Pub/Sub
* **Cantidad de mensajes para asignar a cada VM:** 3

## Politicas de balanceo de cargas

### Webserver Zona us-central-1a 
* **Números de puerto:** 80
* **Modo de balanceo:** Tasa
* **Máximo de RPS:** 10
* **Alcance:** Por instancia
* **Capcidad:** 80%

### Webserver Zona europe-central2-a 
* **Números de puerto:** 80
* **Modo de balanceo:** Tasa
* **Máximo de RPS:** 10
* **Alcance:** Por instancia
* **Capcidad:** 80%

### Worker Zona us-central-1a 
* **Números de puerto:** 80
* **Modo de balanceo:** Tasa
* **Máximo de RPS:** 10
* **Alcance:** Por instancia
* **Capcidad:** 80%



## Conclusiones

- Para el escenario 1 se puede notar una mejora considerable tanto en los tiempo de respuesta como en la capacidad del servicio, ya que con respecto a la iteración anterior, se puede ver una mejora significativa al tener un porcentaje de éxito de mas del 90%.
- La cola permitía recibir las solicitudes en los tiempos idóneos para el escenario 2, sin embargo el tiempo de respuesta se fue incrementando a medida que el volumen de solicitudes aumento lo cual causo que un gran numero de casos no cumplieran con la restricción de tiempo asignada a dicha prueba, aclarando que la respuesta del servicio fue exitosa pero no dentro de los tiempos esperados.

## Limitaciones

- El token expiraba muy rápido
- El consumo de recursos comienza a incrementarse lo cual implica un aumento de los costos en GCP
- La plataforma de mensajería depende de la capacidad de la maquina virtual

## Pruebas

- Colección de postman documentada https://www.getpostman.com/collections/bd3ff5ba76be9568882b
<img src="https://lh3.googleusercontent.com/d/1RgF6bgEqhs7xYrWRHMFaAU3DFcdKX16Z">



