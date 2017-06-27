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
El instructivo para correr los tests se encuentra [aquí](https://github.com/arq2unq2017s1-riverotejeda/survey-backend/wiki/Correr-los-tests-de-Performance)


## Ver los resultados
Los tests se ejecutan desde el browser en la URL: http://localhost:8089. Allí se elige cuántos usuarios concurrentes queremos. 

Una vez que el test inicia, se pueden ver los resultados en runtime de lo que va ocurriendo: requests, fails, Median,	Average, Min, Max, Content Size, reqs/sec para cada request que realiza nuestro test.
Desde esa misma URL se detiene el test con un botón que dice "STOP". 

En las diferentes pestañas de la web se pueden ver los errores o excepciones y se pueden descargar informes en CSV con la info del test que corrimos.

La pantalla se ve así: [https://drive.google.com/open?id=0Bz8oA87grYiycmw0N0ZCaVhjQlk](https://drive.google.com/open?id=0Bz8oA87grYiycmw0N0ZCaVhjQlk)
