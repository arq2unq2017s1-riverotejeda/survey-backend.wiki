En el header debemos incluir siempre el app-name y el hash para el mismo.


Para Heroku:

> **X-App-Name** = heroku

> **X-Secure-Key** = p81lS7JOYsovb41zV41492q6AtKTHfey

Para dev local:

> **X-App-Name** = dev-test

> **X-Secure-Key** = y9Y4mw9v5HK5kMp5PaFn4NrAztGlP9rt

Luego, dependiendo del usuario debemos incluir un token:

En Heroku, para el director:

> **X-Director-Token** = estaesmiclave

(Para dev local deben guardar uno)

 En Heroku,  para el estudiante:

> **X-Student-Token** = [B@32490071

(Para dev local deben guardar uno y la respuesta de la request será el token generado)
