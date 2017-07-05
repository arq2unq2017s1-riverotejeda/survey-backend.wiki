## Nuevo docker-compose

Para trabajar con HA, agregamos una imagen de Docker de HAProxy en nuestro docker-compose. Eso se encarga de balancear la carga de la app.

```json
version: '2'

services:
  app1:
    image: mtejeda/survey4
    environment:
      MONGO_URL: "mongodb://db/unq"
    depends_on:
      - db
  db:
    image: mtejeda/mongo_survey
  lb:
    image: dockercloud/haproxy
    links:
      - app1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - 80:80
```

En el compose usamos un sólo servicio de nuestra aplicación porque después vamos a escalarla desde Docker directamente, sin necesidad de crear varias aplicaciones.

## Levantar la app con HAProxy en Docker-compose

Desde la home de nuestra app ejecutar

> docker-compose scale app1=n

siendo n= cantidad de instancias de la app1 (survey en este caso) queremos levantar.

Después de eso, con 

>docker-compose up 

vamos a levantar la app con todas sus instancias corriendo en localhost:80




### Links Útiles
https://github.com/docker/dockercloud-haproxy

https://stackoverflow.com/questions/35110146/can-anyone-explain-docker-sock/35110344

https://medium.com/lucjuggery/about-var-run-docker-sock-3bfd276e12fd
