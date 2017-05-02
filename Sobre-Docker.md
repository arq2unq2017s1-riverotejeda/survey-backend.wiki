Para Dockerizar la app primero tenemos que encontrar la manera de compilar y correr nuestro programa.
* Corremos el gradle stage  que nos creará nuestras clases compiladas y un .jar. 
* Ahora podemos correr en nuestra consola el .jar para tener la app funcionando.

## Nuestra Dockerfile
> FROM java:8
Armamos una imagen que tenga java8.

> RUN wget -q https://services.gradle.org/distributions/gradle-3.3-bin.zip \
>    && unzip gradle-3.3-bin.zip -d /opt \
>    && rm gradle-3.3-bin.zip

Instalamos Gradle

> ENV GRADLE_HOME /opt/gradle-3.3
> ENV PATH $PATH:/opt/gradle-3.3/bin

Y seteamos sus variables de entorno

MAINTAINER unq 

> COPY [".", "/usr/src/survey"]
> WORKDIR /usr/src/survey

Copiamos nuestro código y accedemos a la carpeta.
 
> RUN gradle stage

Compilamos nuestro proyecto
> EXPOSE 9090

Exponemos el puerto al cual vamos a acceder

> CMD java -jar -Denv=prod /usr/src/survey/build/libs/survey-all.jar

Detallamos el comando que hay que correr cuando levantemos la imagen de Docker.


## Links útiles
* http://rick-hightower.blogspot.com.ar/2015/05/using-docker-gradle-to-create-java.html
* http://thediscoblog.com/blog/2014/06/13/docker-containers-with-gradle-in-4-steps/
* https://hub.docker.com/_/java/
* https://zeroturnaround.com/rebellabs/docker-for-java-developers-how-to-sandbox-your-app-in-a-clean-environment/
* https://gordonlesti.com/building-a-gradle-docker-image/
* https://docs.docker.com/get-started/part2/#dockerfile