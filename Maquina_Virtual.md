## Maquina Virtual

### Prerequisitos

- Tener instalado la última versión de virtual box https://www.virtualbox.org/wiki/Downloads#VirtualBox7.0.2platformpackages
- (Opcional) Si quiere poder tener la resolución del computador necesita instalar el VBox Extension Tool e instalarlo https://www.virtualbox.org/wiki/Downloads#VirtualBox7.0.2OracleVMVirtualBoxExtensionPack

### Instrucciones de Ejecución

Video de instrucciones https://drive.google.com/file/d/156bCa1D2IVF3_APAazjtZB9FaDQL8ifJ/view?usp=sharing

Maquina virtual https://drive.google.com/file/d/15t3Mz-vf4DVb7hbbdRyHO2m89U6RJDNQ/view?usp=sharing
- Importar appliance/recurso virutal y seleccionar el archivo.ova
- Clave de la maquina virtual 0123456789

#### Comandos para iniciar la aplicación
1. Abrir el visual studio code
2. Para iniciar el API, abrir una terminal dentro de Visual Studio Code y ejecutar los comandos:
- export FLASK_APP=api/app.py
- flask run
3. Iniciar el componente converter en una nueva terminal con los siguientes comandos:
- export FLASK_APP=converter/app.py
- flask run --port=5001
4. Iniciar celery en una nueva terminal con el siguiente comando:
- celery -A broker.tareas worker -l info
5. REDIS ya se encuentra corriendo en la maquina, así que no hay necesidad de iniciarlo.

6. La maquina virtual ya cuenta con un Postman que contiene todos los servicios de la aplicación, se debe utilizar el servicio login con los datos existentes para obtener el token y luego actualizarlo en las variables de entorno para ejecutar los otros servicios.

