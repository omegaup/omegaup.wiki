_Arena_ es un servicio web al que _Frontend_ tiene que llamar para todo lo relacionado con concursos (y un poco de administración de ellos, como modificación de problemas, etc.). _Arena_ va a ser parte de _Frontend_ durante la v1, y será un componente aparte a partir de la v2.

Toda la comunicación con _Arena_ se realizará a partir del API mostrado a continuación. Todas las llamadas serán a través de JSON.

# Generalidades
La mayoría de las llamadas al API necesitan un parámetro `auth_token`, que se puede obtener llamando a `/arena/login/` o a uno de los métodos de autenticación más fancies de _Frontend_ (como la autenticación a través de Facebook o Google). Para hacerle la vida más fácil a todos, este `auth_token` se puede enviar también por medio de las Cookies. Eso quiere decir que en la primera implementación de _Frontend_, si al `PHPSESSID` se le cambia el nombre por `auth_token`, será transparente al usuario.

Todas las llamadas pueden fallar por múltiples razones. Por eso, todas las respuestas tienen un campo llamado 'status', que en llamadas exitosas tendrán el valor literal 'ok', pero cuando exista algún error leerán 'error', y habrá un campo llamado 'error' que contendrá una descripción legible (en inglés) del error, y un campo 'errorcode' que tendrá un identificador de error que después se puede buscar en una lista de traducciones para entender el problema.

Además de las descripciones de error, el servidor establecerá el status HTTP al valor apropiado en los siguientes casos:

* `200 OK` - No hubo ningún problema y la petición es exitosa.
* `400 BAD REQUEST` - La petición (incluyendo el mensaje JSON) está malformada.
* `401 AUTHENTICATION REQUIRED` - La petición carece de el campo `auth_token`, ya sea mediante un Cookie o mediante la petición JSON.
* `403 FORBIDDEN` - Se encontró el recurso buscado, pero no se tienen los privilegios necesarios para accederlos, o modificarlos (como un usuario queriendo leer los runs ajenos, o entrar al panel de administración del concurso)
* `404 NOT FOUND` - No se encontró el recurso buscado (un usuario, un problema, un concurso, un run, etc.), o se encontró pero está deliberadamente escondido (como el caso de los concursos privados).
* `500 INTERNAL SERVER ERROR` - La petición terminó de manera inesperada. Puede que la respuesta incluso esté vacía, o la descripción sea ambigua. Esperemos que en los logs haya más información al respecto de este error.

# Autenticación

## Login
`/arena/auth/login/`

Obtiene un `auth_token`. Únicamente soporta autenticación de username/password. Si se desean otros tipos de autenticación, referirse a _Frontend_.

### Parámetros
    {
        'username': string,
        'password': string
    }
### Salida
    {
        'auth_token': string
    }

## Logout
`/arena/auth/logout/`

Destruye el `auth_token`, terminando la sesión.

### Parámetros
    {
        'auth_token': string
    }
### Salida
    {
    }

# Concursos
## Lista de concursos
`/arena/contest/list/`

Obtiene una lista de concursos. Únicamente regresa 50 concursos, así que se puede enviar un parámetro extra para solicitar un inicio de registro. Por default, regresa los 50 concursos más nuevos.

Muestra los concursos ocultos únicamente si eres un invitado de dicho concurso. También los muestra si tienes el privilegio `show_all_hidden_contests` o el privilegio `show_hidden_contest_{id}`.

### Parámetros
    {
        'auth_token': string, // opcional
        'start': int // opcional
    }
### Salida
    [
        {
            'title': string,
            'description': string,
            'start_time': date,
            'finish_time': date,
            'window_length': int, // minutos
            'director_id': int,
            'director_username': string,
            'token': string
        }, ...
    ]

## Información de un concurso
`/arena/contest/info/`

Obtiene la información de un concurso mediante su token. El concurso puede que esté oculto, en cuyo caso no aparecerá en la lista de concursos obtenida por `/arena/contest/list/`, pero si tienes el token, puedes entrar. Hay concursos privados que aunque tengas el token, no podrás acceder a menos que seas invitado manualmente.

### Parámetros
    {
        'auth_token': string, // opcional
        'token': string
    }
### Salida
    {
        'title': string,
        'description': string,
        'start_time': date,
        'finish_time': date,
        'window_length': int, // minutos
        'director_id': int,
        'director_username': string,
        'rerun_token': string, // puede ser null
        'scoreboard': int, // Entero del 0 al 100, indicando el porcentaje de tiempo que el scoreboard será visible
        'partial_score': boolean, // Verdadero si el usuario recibirá puntaje parcial para problemas no resueltos en todos los casos
        'submissions_gap': int, // tiempo en minutos que debe de esperar un usuario despues de realizar un envío para hacer otro
        'feedback': string, // yes, no, partial. Indica si habrá feedback o no.
        'penalty': int, // tiempo en minutos con que se penaliza por recibir un no-accepted
        'time_start': string, // contest, problem. Indica el momento cuando se inicia a contar el timpo: cuando inicia el concurso o cuando se abre el problema
    }

## Problemas de un concurso
`/arena/contest/problems/`

Devuelve la lista de problemas de un concurso. Si el concurso aún no empieza y no tienes el privilegio `show_all_contest_problems` o `show_contest_problems_{id}`, regresará error `403 FORBIDDEN`.

### Parámetros
    {
        'auth_token': string, // opcional
        'token': string
    }

### Salida
    [
        {
            'title': string,
            'alias': string,
            'points': float,
            'time_limit': int, // tiempo límite, en milisegundos
            'memory_limit': int, // memoria límite, en megabytes
        }, ...
    ]

## Ranking de un concurso
`/arena/contest/ranking/`

### Parámetros
    {
        'auth_token': string, // opcional
        'token': string
    }
### Salida
    [
        {
            'username': string,
            'submissions': int,
            'points': double, // según las reglas del concurso, este valor puede dejar de actualizarse después de cierto punto
            'penalty': double, // según las reglas del concurso, este valor puede dejar de actualizarse después de cierto punto
            'details': [
                {
                    'problem': string, // el alias del problema
                    'submissions': int,
                    'points': double, // según las reglas del concurso, este valor puede dejar de actualizarse después de cierto punto
                    'penalty': double, // según las reglas del concurso, este valor puede dejar de actualizarse después de cierto punto
                }
            ]
        }
    ]

# APIs por documentar

Los que te regresan algún tipo de HTML:

* `/arena/` - Regresa el HTML de la arena. Muestra una ventanita de login o lista de concursos.
* `/arena/res/` - Recursos que se servirán tal-cual para la arena. jQuery, imágenes, CSS, etc.
* `/arena/{token}/` - Regresa el HTML del concurso, aunque {token} sea inválido. JS tiene que verificarlo. Token no puede ser `res`, `auth`, `contest`, `run`, `problem`, `clarification`, `notification` o `events`.
* `/arena/{token}/scoreboard/` - Regresa el HTML del scoreboard, aunque {token} sea inválido. JS tiene que verificarlo. Puede que no necesite auth.
* `/arena/{token}/admin/` - Regresa el HTML del panel de administración, aunque {token} sea inválido. JS tiene que verificarlo.

Los que no: 

* `/arena/contest/create/` - Crea un nuevo concurso
* `/arena/contest/update_problems/` - Actualiza la lista de problemas de un concurso
* `/arena/contest/runs/` - Ve tus envíos para un concurso (o los de todos, si tienes los privilegios)
* `/arena/run/submit/` - Envía una solución
* `/arena/run/status/` - Ve el status de tu solución
* `/arena/run/source/` - Ve el código de tu solución (o de cualquier persona, si tienes los privilegios)
* `/arena/run/view/` - Ve el informe detallado de un envío
* `/arena/run/update/` - Corrige manualmente un envío (si tienes los privilegios)
* `/arena/problem/open/` - Ve el código de un problema
* `/arena/problem/update/` - Actualiza la información básica de un problema (tiempo límite, nombre, etc.)
* `/arena/problem/update_statement/` - Corrige manualmente el problem statement de un problema (si tienes los privilegios)
* `/arena/problem/update_cases/` - Envía los casos al servidor y re-juecea.
* `/arena/problem/create/` - Crea un nuevo problema
* `/arena/notification/send/` - Envía una notificación
* `/arena/notification/receive/` - Recibe notificaciones
* `/arena/clarification/send/` - Envía una clarificación
* `/arena/clarification/answer/` - Contesta una clarificación
* `/arena/clarification/receive/` - Lee todas las clarificaciones
* `/arena/events/` - Comet-related