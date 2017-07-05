## Levantar la aplicación
Desde la home de nuestra APP, se levanta la app con Docker: 

> docker-compose up

La app queda corriendo en http://localhost:80



## Headers
### Para Heroku:
> **X-App-Name** = heroku

> **X-Secure-Key** = p81lS7JOYsovb41zV41492q6AtKTHfey

#### Token para la seguridad (dependiendo del caso: estudiante o director)
Para el director:
> **X-Director-Token** = estaesmiclave

Para el estudiante:
> **X-Student-Token** = [B@32490071


### Para dev local:
> **X-App-Name** = dev-test

> **X-Secure-Key** = y9Y4mw9v5HK5kMp5PaFn4NrAztGlP9rt


### Para docker:
> **X-App-Name** = docker

> **X-Secure-Key** = rtidn2sDxg1U2u0xGWR9vkPPP33lGflu


**Para docker y dev-test, deberán guardar un director con su clave para poder realizar otras operaciones.

## Requests comunes

#### Sin ningun header, podemos pedir la versión de la APP en:

> /private/version

#### Ver las materias para cierto año (headers de la app (dev-tes, docker o heroku)):

> /public/subjects/201301

#### Guardar un director

> /private/director

Utilizar los headers correspondientes (heroku, dev-test o docker), y agregar al header un JSON con los siguientes datos:

`{`

`  "name": "Gabriela",`

`  "last_name": "Arevalo",`

`  "email": "ga@unq.com",`

`  "token": "estaesmiclave"`

`}`

El *X-Director-Token* será en este caso: estaesmiclave.

Con el token del director se pueden guardar materias, alumnos, entre otros. Ver las requests disponibles en nuestra API.