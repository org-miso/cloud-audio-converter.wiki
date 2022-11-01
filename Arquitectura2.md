## Arquitectura, conclusiones y consideraciones

## Vista de Contexto

<img src="https://lh3.googleusercontent.com/d/1OAaz3rmEW88aeK0iQIuB9339cLIVR9UW">



## Vista de Información

<img src="https://lh3.googleusercontent.com/d/11L4g8OwfYVZyqT84MOFNm6f0ynAXVChc">



## Vista Funcional

<img src="https://lh3.googleusercontent.com/d/1f4Po-K9NCEs_9ACgUe-VxROLmJDZUWFp">


## Vista de Despliegue

<img src="https://lh3.googleusercontent.com/d/1BvnbBT9k9HKN_-1i7q_EiK5n6kcO7Ea3">

## Conclusiones

- La capacidad en disco es critica para la correcta respuesta, el servidor que tiene la VM que se creo apenas se tenia un espacio de 10GB por lo cual habia un limite para la cantidad de archivos, se debe encontrar una mejor forma de mejorar este punto, debido a que se llenaría rápido, una forma de escalar es pensar en un volumen externo al servidor donde se guarden estos archivos de manera escalable
- La cola permitia recibir las solicitudes en los tiempos idoneos, sin embargo hubo un porcentaje de error porque los tiempos superaban la expectativa, cuando se tenia una cantidad de solicitudes considerables, sin embargo la cola recibia y respondio todas las solitudes correctamente solo que le tomo más tiempo en algunas.

## Limitaciones

- El token expiraba muy rápido
- El ambiente aunque eran servicios desacoplados estaban en una misma maquina virtual por lo que compartian recursos
- La capacidad del disco ya que la maquina virtual era muy pequeña

## Pruebas

- Colección de postman documentada https://www.getpostman.com/collections/bd3ff5ba76be9568882b
- Variables de ambiente (Se encuentra configurado en la maquina virtual)
<img src="https://lh3.googleusercontent.com/d/1RgF6bgEqhs7xYrWRHMFaAU3DFcdKX16Z">



