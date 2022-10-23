## Maquina Virtual

### Instrucciones de Ejecución

Video de instrucciones https://drive.google.com/file/d/156bCa1D2IVF3_APAazjtZB9FaDQL8ifJ/view?usp=sharing

Maquina virtual https://drive.google.com/file/d/15t3Mz-vf4DVb7hbbdRyHO2m89U6RJDNQ/view?usp=sharing

1. Abrir el visual studio
2. Iniciar el API
- export FLASK_APP=api/app.py
- flask run
3. Iniciar el componente convertes
- export FLASK_APP=converter/app.py
- flask run --port=5001
4. Iniciar celery
- REDIS ya se encuentra corriendo
- celery -A broker.tareas worker -l info
5. Probar proyecto postman

