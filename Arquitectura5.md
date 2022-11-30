## Arquitectura, conclusiones y consideraciones

## Vista de Despliegue
Para esta iteración se migro a App Engine los componentes de API y WORKER. Los dos servicios se desplegaron en un ambiente flexible con el fin de utilizar Docker como runtime de despliegue y de esta forma poder instalar las librerias de terceros, necesarias para el correcto funcionamiento de los servicios como es el caso de la libreria "ffmpeg" necesaria para la conversión de archivos. 
<img src="https://lh3.googleusercontent.com/d/1yHjnpkMkErnrWbEAY_Wl3Q2HcD8TdMZ7">



## Vista Funcional
<img src="https://lh3.googleusercontent.com/d/1h_onsf4RZ2_T4vzQ4C8X7XOu5515l0m6">


## Vista de Contexto

<img src="https://lh3.googleusercontent.com/d/1OAaz3rmEW88aeK0iQIuB9339cLIVR9UW">


## Vista de Información

<img src="https://lh3.googleusercontent.com/d/11L4g8OwfYVZyqT84MOFNm6f0ynAXVChc">

## Conclusiones

- Para el escenario 1 se puede notar que no se cumplen los tiempos esperados de respuesta, solo el 6.67% de las peticiones fue exitoso dentro de los parámetros de las pruebas, probablemente a configuraciones y características en app engine.
- El porcentaje de exito en el segundo escenario fue del 52.63%, la cola permitía recibir las solicitudes en los tiempos idóneos, sin embargo el tiempo de respuesta se fue incrementando a medida que el volumen de solicitudes aumento lo cual causo que un gran numero de casos no cumplieran con la restricción de tiempo asignada a dicha prueba, aclarando que la respuesta del servicio fue exitosa pero no dentro de los tiempos esperados.

## Limitaciones

- El token expiraba muy rápido
- El consumo de recursos comienza a incrementarse lo cual implica un aumento de los costos en GCP


## Pruebas

- Colección de postman documentada https://www.getpostman.com/collections/bd3ff5ba76be9568882b
<img src="https://lh3.googleusercontent.com/d/1RgF6bgEqhs7xYrWRHMFaAU3DFcdKX16Z">



