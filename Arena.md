Arena es un servicio web al que Frontend tiene que llamar para todo lo relacionado con concursos (y un poco de administración de ellos, como modificación de problemas, etc.). Arena va a ser parte de Frontend durante la v1, y será un componente aparte a partir de la v2.

# Generalidades

* Dado que sólo tenemos SSL en omegaup.com, la API estara bajo el path *omegaup.com/arena/*
* La mayoría de las llamadas al API necesitan un parámetro `auth_token`, que se puede obtener llamando a `/arena/login/` o haciendo login en la página normal.
* El manejo de sesiones será a través de `POST`, pero también se pueden usar cookies para que las llamadas que son `GET` puedan usar autenticación.
* El envío de parámetros será a través de *JSON*.
* Se necesita enviar el parámetro `auth_token` con un token válido para todas las llamadas que requieran autenticación.

# Errores

* Todas las respuestas tienen un campo llamado `status`, que en llamadas exitosas tendrán el valor literal `ok`, pero cuando exista algún error leerán `error` y habrá un campo llamado `error` que contendrá una descripción legible (en inglés) del error, y un campo `errorcode` que tendrá un identificador de error que después se puede buscar en una lista de traducciones para entender el problema.

* Además,  el servidor establecerá el status HTTP al valor apropiado en los siguientes casos:

  * `200 OK` - No hubo ningún problema y la petición es exitosa.
  * `400 BAD REQUEST` - La petición (incluyendo el mensaje JSON) está malformada.
  * `401 AUTHENTICATION REQUIRED` - La petición carece de el campo `auth_token`, ya sea mediante un Cookie o mediante la petición JSON.
  * `403 FORBIDDEN` - Se encontró el recurso buscado, pero no se tienen los privilegios necesarios para accederlos, o modificarlos (como un usuario queriendo leer los runs ajenos, o entrar al panel de administración del concurso)
  * `404 NOT FOUND` - No se encontró el recurso buscado (un usuario, un problema, un concurso, un run, etc.), o se encontró pero está deliberadamente escondido (como el caso de los concursos privados).
  * `500 INTERNAL SERVER ERROR` - La petición terminó de manera inesperada. Puede que la respuesta incluso esté vacía, o la descripción sea ambigua. Esperemos que en los logs haya más información al respecto de este error.

# Varios

### GET `/time`
No necesita autenticación ni parámetros. Regresa el tiempo en el servidor, como un unix timestamp.

#### Parámetros

#### Regresa
  * `time` Server's unix timestamp.

# Authentication

### POST `/login`
Se envía user name y password, se recibe auth token. Lost auth tokens seran validos por 24 horas y sera una cadena de no mas de 128 caracteres.

#### Parámetros
  * `username` Plain text username or email.  
  * `password` Plain text password . 

#### Regresa
  * `auth_token` Token for this session.

### GET `/logout`
Se envía `auth_token` para terminar la sesión.

### GET `/authenticated`
Usado para saber si se está autenticado.

#### Regresa
  * `login_url` Si no está autenticado, regresa un url al cual redirigir al usuario para que pueda hacer login.

# Contest
### GET `/contests/`

Lista (por default de los últimos 10 concursos) que el usuario "puede ver".

#### Parámetros

#### Salida
    {
        'contests': [
            {
                'alias': string // Alias del concurso, necesario para acceder
                'title': string // Título de cada concurso
                'description': string // Descripción de cada concurso
                'start_time': datetime // Hora de inicio
                'finish_time': datetime // Hora de terminación del concurso
                'public': bool // Indica si el concurso es público o no.
                'director_id':int // ID del director/creador del concurso             
            },
            ...
        ]
    }

### POST `/contests/new`
Si el usuario tiene permisos de juez o admin, crea un nuevo concurso, sin problemas asociados.

#### Parámetros
    {
         'alias' : string(32) // AlmacenarÃ¡ el alias necesario para acceder al concurso
         'title' : string // Título del contest
         'description' : string
         'start_time' : datetime // Hora de inicio del concurso
         'finish_time' : datetime // Hora de final del concurso
         'window_length' : int // Opcional
         'public' : bool // Concurso público o no
         'scoreboard' : int (0,100) // Porcentaje de tiempo durante el cual el scoreboard es visible
         'points_decay_factor : double (0,1)
         'partial_score' : bool Verdadero si el usuario recibirÃ¡ puntaje parcial para problemas no resueltos en todos los casos
         'submissions_gap' : int (0, finish_time - start_time) Tiempo mÃ­nimo en segundos que debe de esperar un usuario despues de realizar un envÃ­o para hacer otro
         'feedback' : enum (no, yes, partial) 
         'penalty' : int (0, INF) Entero indicando el nÃºmero de minutos con que se penaliza por recibir un no-accepted
         'penalty_time_start' : enum (contest, problem) Indica el momento cuando se inicia a contar el timpo: cuando inicia el concurso o cuando se abre el problema
         'penalty_calc_policy' : enum (sum, max) Indica cómo se calculará el penalty
         'private_users' : array (Optional) Requerido si el concurso es privado. Incluye una lista de los user_id de usuarios que tienen acceso al concurso, en formato JSON.
    }

### GET `/contests/:contest_alias/`
Si el usuario puede verlos, muestra los detalles del concurso :contest_alias ( info mínima de los problemas, tiempo restante, mini-ranking… un query sencillito, carismático y cacheable).

#### Parámetros


#### Salida
    {       
        'alias': string // AlmacenarÃ¡ el alias necesario para acceder al concurso
        'title': string // Título de cada concurso
        'description': string // Descripción de cada concurso
        'start_time': datetime // Hora de inicio
        'finish_time': datetime // Hora de terminación del concurso
        'window_length' : int // Indica el tiempo que tiene el usuario para envÃ­ar soluciÃ³n, si es NULL entonces serÃ¡ durante todo el tiempo del concurso
        'scoreboard': int // Entero del 0 al 100, indicando el porcentaje de tiempo que el scoreboard serÃ¡ visible
        'points_decay_factor': int // El factor de decaimiento de los puntos de este concurso. El default es 0 (no decae). TopCoder es 0.7
        'partial_score' : bool // Verdadero si el usuario recibirÃ¡ puntaje parcial para problemas no resueltos en todos los casos
        'sumbissions_gap : int // Tiempo mÃ­nimo en segundos que debe de esperar un usuario despues de realizar un envÃ­o para hacer otro
        'feedback' : enum
        'penalty' : int // Entero indicando el nÃºmero de minutos con que se penaliza por recibir un no-accepted
        'penalty_time_start' : int // Indica el momento cuando se inicia a contar el timpo: cuando inicia el concurso o cuando se abre el problema
        'penalty_calc_policy' : enum ('sum', 'max')
        'problems' : [ //Lista de problemas del concurso            
                     'alias' : string
                     'title' : string
                     'validator' : string
                     'time_limit' : int
                     'memory_limit' : int
                     'visits' : int
                     'submissions' : int
                     'accepted' : int
                     'order' : int
                     'points' : int  
                    ]
    }

### GET `/contests/:contest_alias/ranking/`

Si el usuario puede verlo, Muestra el ranking completo del concurso con ese alias.

#### Salida

    {
         'ranking' : [
             {
                 'username': string, // El nombre de usuario
                 'name': string, // El nombre a desplegar en el ranking
                 'total': {
                     'points': double, // La cantidad total de puntos del usuario
                     'penalty': double // El penalty total acumulado
                 }
                 'problems': {
                     'problem_alias_1' : {
                         'points': double, // La cantidad total de puntos del usuario para ese problema
                         'penalty': double // El penalty que ese usuario acumuló para ese problema
                     },
                     ...
                 }
             },
             ...
         ]
    }

### GET `/contests/:contest_alias/ranking/events/`

Si el usuario puede verlo, regresa una lista de todos los eventos que causaron el puntaje de alguien cambiara.

#### Salida

    {
         'events' : [
             {
                 'username': string, // El nombre de usuario
                 'name': string, // El nombre a desplegar en el ranking
                 'delta': int, // El número de segundos a partir del inicio del concurso en el cual ocurrió este evento
                 'total': {
                     'points': double, // La cantidad total de puntos del usuario
                     'penalty': double // El penalty total acumulado
                 }
                 'problem': {
                     'alias': string, // El nombre del problema con el que ocurrió 
                     'points': double, // La cantidad total de puntos del usuario para ese problema
                     'penalty': double // El penalty que ese usuario acumuló para ese problema
                  }
             },
             ...
         ]
    }   

# Problems
### GET `/contests/:contest_alias/problem/:problem_alias/`
Si el usuario puede verlo, muestra el contenido del problema y referencias a las soluciones que ha enviado ese problema. Por el momento, propongo diferenciar los problemas que se esten usando en un concurso en vivo de los que son "estáticos" por la URI. Es decir, un problema en vivo siempre estará dentro de un concurso, es por eso que requiere su concurso/:id/... En cambio, un problema estático podrá ser accesado en un futuro solamente por /problems/:id, 

#### Parámetros

    {
        'lang' : string(2) // Opcional. Idioma del problema. El default es ES.
    }

#### Salida

    {
        'title' : string 
        'author_id' : int
        'alias' : string 
        'validator' : enum('remote','literal','token','token-caseless','token-numeric')
        'time_limit' : int
        'memory_limit' : int
        'visits' : int
        'submissions' : int 
        'accepted' : int
        'difficulty' : double
        'creation_date' : datetime
        'source' : string //El autor o concurso original del problema
        'order' : enum('normal','inverse')
        'problem_statement' : string 
        'runs' : [
                  'guid' : string // Identificador del run
                  'language' : enum('c','cpp','java','py','rb','pl','cs','p')
                  'status' : enum('new','waiting','compiling','running','ready')
                  'veredict' : enum('AC','PA','PE','WA','TLE','OLE','MLE','RTE','RFE','CE','JE')
                  'runtime' : int
                  'memory' : int
                  'score' : double
                  'contest_score' : double
                  'ip': string
                  'time' : datetime
                  'submit_delay' : int // es el numero de minutos desde que se abrio el probblema hasta que lo mando.
                 ]
    }

### POST `/contests/:contest_alias/problem/new`
Si el usuario tiene permisos de juez o admin, crea un nuevo problema asociado al concurso :contest_alias

    {
        'author_id' : int 
        'title' : string
        'alias' : string - opcional
        'validator' : enum ( 'remote','literal','token','token-caseless','token-numeric' ),
        'time_limit' : int  (ms) 
       ' memory_limit : int (KB)
        'source' : el autor o concurso original del problema
        'order' : string enum('normal','inverse')       
    }

# Runs
### POST `/runs/new`
Si el usuario tiene permiso, El usuario envía una solución.  En los parámetros se envía el ID del problema y del concurso.

### GET `/runs/:run_alias`
Si el usuario tiene permiso, puede ver su solución y el estado de la misma  (pending… grading… done… y la calificación). 

### GET `/runs/problem/:problem_alias`
Si el usuario tiene permiso, regresa las referencias a las últimas 5 soluciones a un problema en particular que el mismo usuario ha enviado, y su estado y calificación.

# Clarifications
### POST `/clarifications/new`
Si el usuario tiene permiso, envía una clarificación sobre un problema en particular.  En los parámetros se envía el ID del problema. La API regresa un ID para trackearla de alguna forma.

#### Parámetros entrada
    {
        'problem_alias' : int
        'contest_alias' : int (opcional si el problema no está dentro de un concurso)
        'message': string
    }

#### Parámetros salida
    {
        'clarification_id': id de la clarificación recién enviada
    }

### GET `/clarifications/problem/:id`
Regresa TODAS las clarificaciones de un problema en particular, a las cuales el usuario puede ver (equivale a las que el personalmente mandó más todas las clarificaciones del problema marcadas como globales)

### GET `/clarifications/show/:id`
Si el usuario tiene permiso, la API regresa la pregunta y la respuesta asociada con la clarifiación :id.


# Regresan HTML:
### GET `/arena/`
Regresa el HTML de la arena. Si el usuario no esta loggeado, muestra el login. Si está loggeado, por el momento muestra la lista de concursos obtenida por /contests/. Esto cargará `arena.html`.
### GET `/arena/:contest_alias`
Si el usuario puede verlo, regresa el HTML asociado a un concurso, /contests/:id. Esto cargará `contest.html`.
### GET `/arena/:contest_alias/scoreboard`
Si el usuario puede verlo, regresa el HTML asociado a un concurso, arreglando de forma bonita los contenidos de /contests/ranking/:id.  Esto cargará `scoreboard.html`.