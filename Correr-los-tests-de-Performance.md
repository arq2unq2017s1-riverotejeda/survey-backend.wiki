#### Para correr los tests de performance habrá que seguir los siguientes pasos:

* Hacer checkout de nuestro proyecto (este repositorio de GIT).
* Ejecutar `docker-compose up` desde nuestro directorio raíz.
* Desde nuestra carpeta 'locust', hay que seguir los siguientes pasos: (asumimos que se elige el test 'save-survey' -cambiar por el nombre del test que quiera correr en ese momento)
    * Ejecutar desde consola `python initialdata_save-survey.py` (esto guarda los datos iniciales necesarios para poder correr el test.
    * Luego, ejecutar: ` locust --host=http://localhost:9090/ -f save-survey.py` (esto ejecuta el test)
    * Acceder a través de un browser a: http://localhost:8089.
    * Completar los campos con la cantidad de usuarios con los que se quiere ejecutar el test.