#### Para correr los tests de performance habrá que seguir los siguientes pasos:

* Hacer checkout de nuestro proyecto (este repositorio de GIT).
* Ejecutar `docker-compose up` desde nuestro directorio raíz.
* Desde nuestra carpeta 'locust', hay que seguir los siguientes pasos: (asumimos que se elige el test 'save-survey' -cambiar por el nombre del test que quiera correr en ese momento)
    * Ingresar a la carpeta "save-survey_test"
    * Ejecutar desde consola el bash `save-survey_test_bash.sh` (esto guarda los datos iniciales necesarios para 
poder correr el test y levanta locust con nuestro test corriendo).
    * Acceder a través de un browser a: http://localhost:8089.
    * Completar los campos con la cantidad de usuarios con los que se quiere ejecutar el test.