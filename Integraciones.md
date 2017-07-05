## Monitoreo
### Librato
El semestre pasado instalamos Librato como agente de monitoreo de nuestra APP (para monitoreo en Heroku), por lo que quisimos seguir usándolo para esta nueva etapa. 
Pudimos integrar el monitoreo de nuestros containers de Docker pero no encontramos una manera de medir el los tiempos de respuesta, las rpm, etc. de la aplicación. Además de encontrarnos con que no tenía oficialmente soporte para Java.

### New Relic
Instalamos el agente Java de New Relic que monitorea toda nuestra aplicación. 
También instalamos el monitoreo de New Relic a nuestras PCs, lo que muestra la actividad de nuestros Containers de Docker corriendo.

## Logs
Al igual que el semestre pasado, para loguear nuestra aplicacion, lo hacemos tanto en un archivo local, ya que es mas facil de manipular para cuando se hacen pruebas locales, y en el servidor de loggly. Para loguear desde Java utilizamos Simple Logger Facade for Java ([SLFJ](https://www.slf4j.org/manual.html)), para configurar el log por environment, utilizamos Logback.

### Logback
Para configurar logback tenemos un archivo llamado logback.xml en el directorio /main/resources de nuestro proyecto. Creamos una configuración distinta por environment, esta configuración esta dada por un parámetro al levantar la aplicación. En todos los environments que manejamos (local, prod y docker), logueamos en un archivo y ademas en loggly. Creamos otro parámetro de configuración (-Dlogger=loggly) para habilitar y deshabilitar el log en loggly, dado que muchas veces, cuando hacemos pruebas de forma local, quizás no queremos loguear en loggly porque podría ser innecesario dada la situación.

### Loggly
Loggly nos permite loguear nuestra aplicacion en un servidor, hoy en día tenemos 2 cuentas de log, una para prod (en heroku) y otra para local o docker.
Estos son los links de loggly:
(Heroku) -> [Loggly](https://survey.loggly.com/search#terms=&from=2017-07-05T11%3A49%3A56.932Z&until=2017-07-05T11%3A59%3A56.932Z&source_group=)
(Local/Docker) -> [Loggly](https://surveyunq.loggly.com/search#terms=&from=2017-07-05T11%3A25%3A33.814Z&until=2017-07-05T12%3A25%3A33.814Z&source_group=)