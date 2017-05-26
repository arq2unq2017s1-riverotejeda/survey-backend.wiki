
# Docker Compose
Con las dos imágenes de Docker (app y db) armamos un docker-compose para no tener que buildear ninguna imagen a mano.

Para ello tuvimos que subir ambas imágenes a DockerHub (https://hub.docker.com/u/mtejeda/).
Luego, el docker-compose queda así:


     version: '2'

     services:

     app:

        image: mtejeda/survey4
    
        environment:
    
          MONGO_URL: "mongodb://db/unq"
    
        depends_on:
    
          - db
    
        ports:
    
          - "9090:9090"


     db:

         image: mtejeda/mongo_survey


## Correr nuestro compose

Para correr nuestra app sin descargar ningún repo o buildear ninguna imagen, simplemente copiamos el código de detallado arriba en un archivo que se llame docker-compose.yml. 

Luego, con la consola en el directorio en que creamos el archivo, ejecutamos:

> docker-compose up

La app estará en localhost:9090

Las requests que se hagan a la APP funcionarán bajo la configuración de Docker (usar los headers correspondientes)


## Nuestra Dockerfile
Para Dockerizar la app primero tenemos que encontrar la manera de compilar y correr nuestro programa.
* Corremos el gradle stage  que nos creará nuestras clases compiladas y un .jar. 
* Ahora podemos correr en nuestra consola el .jar para tener la app funcionando.



> FROM java:8

Armamos una imagen que tenga java8.

> RUN wget -q https://services.gradle.org/distributions/gradle-3.3-bin.zip \
>    && unzip gradle-3.3-bin.zip -d /opt \
>    && rm gradle-3.3-bin.zip

Instalamos Gradle

> ENV GRADLE_HOME /opt/gradle-3.3

> ENV PATH $PATH:/opt/gradle-3.3/bin

Y seteamos sus variables de entorno



> COPY [".", "/usr/src/survey"]

> WORKDIR /usr/src/survey

Copiamos nuestro código y accedemos a la carpeta.
 
> RUN gradle stage

Compilamos nuestro proyecto
> EXPOSE 9090

Exponemos el puerto al cual vamos a acceder

> CMD java -jar -Denv=prod /usr/src/survey/build/libs/survey-all.jar

Detallamos el comando que hay que correr cuando levantemos la imagen de Docker.

### Correr la imagen
1. Hacer checkout del proyecto (en un principio de la rama feature/dockering)
2. Desde la raíz del proyecto y con el servicio de Docker corriendo, ejecutar en consola:
> docker build . --tag 'survey'

3. Una vez que termina de buildear, ejecutamos en consola:
> docker images

esto nos muestra las imágenes disponibles. La que tenga el tag 'survey' será la de nuestro proyecto. El ID de esa imagen (id_img) es el que va a identificarla.

4. Para levantar la imagen, corremos:
> docker run -p 9090:9090 id_img

Con '-p 9090:9090' estamos bindeando nuestro puerto 9090 al 9090 de la imagen de docker (donde nosotras exponemos nuestros servicios, tanto en la Dockerfile como en nuestra application.conf).

Con estos pasos la app estará corriendo en localhost:9090. 

## Dockerfile para Mongo

Creamos también una Dockerfile para MongoDB. 
Para levantarla es lo mismo que con la imagen de la aplicación: (desde la carpeta docker_mongo en la raíz de nuestra app)

> docker build . --tag 'mdb'

> docker run -p 27017:27017 id_img

Con estos pasos el mongo estará corriendo en localhost:27017. 




## Links útiles
* http://rick-hightower.blogspot.com.ar/2015/05/using-docker-gradle-to-create-java.html
* http://thediscoblog.com/blog/2014/06/13/docker-containers-with-gradle-in-4-steps/
* https://hub.docker.com/_/java/
* https://zeroturnaround.com/rebellabs/docker-for-java-developers-how-to-sandbox-your-app-in-a-clean-environment/
* https://gordonlesti.com/building-a-gradle-docker-image/
* https://docs.docker.com/get-started/part2/#dockerfile
* https://www.digitalocean.com/community/tutorials/docker-explained-using-dockerfiles-to-automate-building-of-images