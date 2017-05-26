En el header debemos incluir siempre el app-name y el hash para el mismo.
## Requests comunes

#### Sin ningun header, podemos pedir la versión de la APP en:

> /private/version

#### Ver las materias para cierto año (headers de la app (dev-tes, docker o heroku)):

> /public/subjects/201301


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

