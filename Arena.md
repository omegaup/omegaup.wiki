Arena es un servicio web al que Frontend tiene que llamar para todo lo relacionado con concursos (y un poco de administración de ellos, como modificación de problemas, etc.). Arena va a ser parte de Frontend durante la v1, y será un componente aparte a partir de la v2.

# Generalidades

* La mayoría de las llamadas al API necesitan un parámetro `auth_token`, que se puede obtener llamando a `/arena/login/`
* El manejo de sesiones será a través de cookies, permitiéndonos usar `GET` en llamadas que necesitan autenticación.
* El envío de parámetros será a través de *JSON*.

# Errores

* Todas las respuestas tienen un campo llamado `status`, que en llamadas exitosas tendrán el valor literal `ok`, pero cuando exista algún error leerán `error` y habrá un campo llamado `error` que contendrá una descripción legible (en inglés) del error, y un campo `errorcode` que tendrá un identificador de error que después se puede buscar en una lista de traducciones para entender el problema.

* Además,  el servidor establecerá el status HTTP al valor apropiado en los siguientes casos:

  * `200 OK` - No hubo ningún problema y la petición es exitosa.
  * `400 BAD REQUEST` - La petición (incluyendo el mensaje JSON) está malformada.
  * `401 AUTHENTICATION REQUIRED` - La petición carece de el campo `auth_token`, ya sea mediante un Cookie o mediante la petición JSON.
  * `403 FORBIDDEN` - Se encontró el recurso buscado, pero no se tienen los privilegios necesarios para accederlos, o modificarlos (como un usuario queriendo leer los runs ajenos, o entrar al panel de administración del concurso)
  * `404 NOT FOUND` - No se encontró el recurso buscado (un usuario, un problema, un concurso, un run, etc.), o se encontró pero está deliberadamente escondido (como el caso de los concursos privados).
  * `500 INTERNAL SERVER ERROR` - La petición terminó de manera inesperada. Puede que la respuesta incluso esté vacía, o la descripción sea ambigua. Esperemos que en los logs haya más información al respecto de este error.

# Authentication

## POST `/auth/login`
## POST `/auth/logout`

# Contest
## GET `/contests/`
## GET `/contests/show/:id`
## GET `/contests/ranking/:id`

# Problems
## GET `/contests/:id/problem/:id`

# Runs
## POST `/runs/new`
## GET `/runs/show/:id`
## GET `/runs/problem/:id`

# Clarifications
## POST `/clarifications/new`
## GET `/clarifications/problem/:id`
## GET `/clarifications/show/:id`

# Notifications
# GET `/noticitacions/contest/:id`

# Regresan HTML:
## GET `/arena/`
## GET `/arena/:contest_alias`
## GET `/arena/:contest_alias/scoreboard`