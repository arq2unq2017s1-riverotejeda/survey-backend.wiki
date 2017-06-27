## Monitoreo
### Librato
El semestre pasado instalamos Librato como agente de monitoreo de nuestra APP (para monitoreo en Heroku), por lo que quisimos seguir usándolo para esta nueva etapa. 
Pudimos integrar el monitoreo de nuestros containers de Docker pero no encontramos una manera de medir el los tiempos de respuesta, las rpm, etc. de la aplicación. Además de encontrarnos con que no tenía oficialmente soporte para Java.

### New Relic
Instalamos el agente Java de New Relic que monitorea toda nuestra aplicación. 
También instalamos el monitoreo de New Relic a nuestras PCs, lo que muestra la actividad de nuestros Containers de Docker corriendo.

## Logs

### Logback

### Loggly