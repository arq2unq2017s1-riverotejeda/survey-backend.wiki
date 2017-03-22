# Tecnologías

Para esta aplicación decidimos utilizar Java 8 como lenguaje principal, Gradle como framework para manejar dependencias, Java Spark como framework web (servicios REST). En cuanto a la persistencia, decidimos utilizar MongoDB, para conectarnos a la base y hacer queries desde java, utilizamos mongo-connector

## Por qué elegimos Java?

Utilizamos Java porque en principio es el lenguaje en el que más hemos trabajado durante nuestra experiencia laboral, pero a su vez nunca habíamos usado java 8, y aprovechamos la oportunidad para usar los nuevos features que provee esta nueva versión de java, un poco más funcional. Por otro lado, sabemos que es un lenguaje que tiene muchísima documentación, que hay muchos ejemplos, frameworks, librerías para poder desarrollar cualquier aplicación web con cierta libertad de opción.

## Por qué elegimos Mongo?

Elegimos Mongo porque no queríamos utilizar una base de datos relacional y ambas teníamos un poco de experiencia de otras materias utilizando Mongo y nos quedo una buena sensación. Además de eso, pensamos el modelo de la aplicación de una forma muy objetosa y no tanto de forma relacional. Además, desde el principio no sentimos que hubiera que hacer muchas entidades relacionadas, lo cual perdía el sentido utilizar por que si, un modelo relacional. El volumen de queries que tenemos es casi despreciable, tenemos pocas entidades y para eso Mongo nos parecía la mejor opción.

### Desafíos

Muchas de las tecnologías que elegimos (Spark, Gradle) eran completamente nuevas para las dos, lo cual implicaba un gap de aprendizaje sobre la marcha, asumimos ese desafío y creímos que no nos iba a retrasar el hecho de no saber manejar en su totalidad todas las tecnologías. Tanto Gradle como Spark no presentaron mayor complejidad, hay bastante documentación en ambos casos y varios ejemplos en la web. Además, otro de los desafíos que tuvimos, fue configurar una aplicación desde cero, deployable en algun ambiente (Heroku) para poder ser visualizada desde la web. Configurar una base de datos también en algun servidor (Mlab), generar properties por environment (prod o local), tener en cuenta todos esos factores de configuración fue un gran aprendizaje.

### Problemas

Tuvimos problemas al principio con el web server, quisimos usar Tomcat, quedó funcionando, pero tuvimos que empezar a excluir ciertas dependencias que ya venían con Spark, como Jetty. Entonces, nos surgió la duda, por que no usar Jetty? entonces quisimos configurarlo, eso nos costó un poco porque no habían ejemplos claros del uso de Jetty que viene embebido en Spark. Finalmente lo pudimos solucionar y vimos que la aplicación levantaba muchísimo mas rápido que con Tomcat.

Tambien nos peleamos un poco con el deploy en Heroku, dado que teníamos que usar el build de Gradle, y también de alguna forma, combinar con Heroku para que deploye la aplicación de la manera que nosotros quisiéramos. Eso nos llevo un tiempo de investigación, al final quedo fácil de entender, pero para llegar a eso hubieron varias etapas.

### Soluciones

Para el deploy en Heroku, pasamos por dos etapas: primero crear un jar con todas las dependencias, utilizando el build de Gradle. Luego de que esto funcionara de forma local, integrarlo a Heroku fue otra segunda etapa. Heroku utiliza un archivo llamado Procfile para ejecutar el jar, y además de eso, solamente ejecuta una tarea llamada stage que hay que declarar y definir en el build.gralde de la aplicación.

### Conclusiones

Hacer una aplicación desde cero, no solamente implica un diseño a nivel modelado de datos, sino que hay muchas cuestiones de configuración (environment, base de datos, logs, servidores) que no hacen a la aplicación en si, con esto me refiero que el usuario no lo ve, pero es fundamental para poder manejarla y hacer que funcione bien. Todo esto también depende de las tecnologías que se elijan para desarrollar, hay que elegir a consciencia, de que el hecho de no saber como funciona bien algo, puede que retrase el proyecto. Llegamos a la conclusión de que hay que llegar a un punto medio, en que esta bueno utilizar frameworks/lenguajes nuevos, pero dependiendo la criticada del proyecto,en cuanto a fechas de entrega por ejemplo, que quizás no permita jugar mucho con estas cosas y obligue a tener que ir a lo seguro.