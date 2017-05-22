Entre las herramientas que consideramos para realizar los tests de Performance nos cruzamos con AB, JMetter y Locust.

## Locust
Decidimos enfocarnos en esta por la simpleza del código (Python) y por la herramienta visual que brinda para mostrar los resultados.

Hasta el momento contamos con un test (que le pega muchas veces al servicio de la versión de nuestra APP).

En nuestra rama: feature/performanceTest agregamos una carpeta con los tests de Locust.

## Instalar Locust

> pip install locustio

O seguir las instrucciones en: 

> http://docs.locust.io/en/latest/installation.html

## Correr los tests
Con la app corriendo (ya sea local, o con Docker -levantando el docker-compose) acceder a nuestra carpeta: 'locust' desde la consola.

Luego tipear (asumiendo que nuestra APP está corriendo en localhost:9090/):

>  locust --host=http://localhost:9090/


Ahí es cuando nuestro locust está levantado. 

Acceder por navegador a:

> http://127.0.0.1:8089

Completar con cuántos usuarios en total y cuántos usuarios por segundo se quiere correr la app.

Esto es en caso de que el archivo que contenga nuestro test se llame locustfile.py. Más adelante vamos a tener que crear tests con diferentes nombres (uno para cada operación que quedamos medir). En ese caso, habría que especificar en la línea de comandos el archivo que queremos que corra nuestro test con '-f'.

