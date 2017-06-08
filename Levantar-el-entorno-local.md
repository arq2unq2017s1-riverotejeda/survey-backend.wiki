Para correr nuestra APP de manera local es necesario el siguiente software instalado:

### Gradle 3
> wget -q https://services.gradle.org/distributions/gradle-3.3-bin.zip \
    && unzip gradle-3.3-bin.zip -d /opt \
    && rm gradle-3.3-bin.zip

> ENV GRADLE_HOME /opt/gradle-3.3

> ENV PATH $PATH:/opt/gradle-3.3/bin


### Java8

>https://www.digitalocean.com/community/tutorials/como-instalar-java-con-apt-get-en-ubuntu-16-04-es


### MongoDB
> apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927

> apt-get update

> apt-get install -y --no-install-recommends software-properties-common

> echo "deb http://repo.mongodb.org/apt/ubuntu $(cat /etc/lsb-release | grep DISTRIB_CODENAME | cut -d= -f2)/mongodb-org/3.2 multiverse" | tee /etc/apt/sources.list.d/mongodb-org-3.2.list

> apt-get update && apt-get install -y mongodb-org

## Correr la APP

Tener MongoDB corriendo.


Clonar desde git: 

> git clone https://github.com/arq2unq2017s1-riverotejeda/survey-backend.git

Desde el directorio de la aplicación, ejecutar:

> gradle stage

para descargar todas las dependencias.

Una vez que termina de trabajar, correr la APP con:

> java -jar -Denv=local -Dnewrelic.environment=development -javaagent:/dir-de-la-app/newrelic/newrelic.jar /dir-de-la-app/build/libs/survey-all.jar

La APP queda corriendo en localhost:9090


## Correr los tests

Siempre corrimos los Tests desde la IDE que usamos. Puede ser Eclipse o IDEA.

Los Tests levantan por su cuenta el entorno y lo bajan cuando terminan de ejercutarse. Solamente tiene que haber un MongoDB corriendo.

Tenemos como TODO encontrar la manera de correrlos con Gradle dentro de nuestro Container.