Arena es un servicio web al que Frontend tiene que llamar para todo lo relacionado con concursos (y un poco de administración de ellos, como modificación de problemas, etc.). Arena va a ser parte de Frontend durante la v1, y será un componente aparte a partir de la v2.

# Generalidades

* Dado que sólo tenemos SSL en www.omegaup.com, la API estara bajo el path *www.omegaup.com/arena/*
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

### POST `/login`
Se envía user name y password, se recibe auth token. Lost auth tokens seran validos por 24 horas y sera una cadena de no mas de 128 caracteres.

* Params
  * `username` Plain text username or email.  
  * `password` Plain text password . 
* Returns
  * `auth_token` Token for this session.

### POST `/logout`
Se envía auth token para terminar la sesión.

# Contest
### GET `/contests/`
Lista (por default de los últimos 10 concursos) que el usuario "puede ver".

#### Parámetros
    {
        'auth_token': string, // opcional
        'count': int // Número de records a regresar. El default es 10.
        'offset': int // Fija el inicio de los records.
    }

#### Salida
    [
        {
            'id': int // ID del concurso
            'title': string // Título de cada concurso
            'description': string // Descripción de cada concurso
            'start_time': datetime // Hora de inicio
            'finish_time': datetime // Hora de terminación del concurso
            'public': bool // Indica si el concurso es público o no.
            'token': string // Almacenará el token necesario para acceder al concurso
            'director_id':int // ID del director/creador del concurso             
        },
        ....
    ]
### POST `/contests/new`
Si el usuario tiene permisos de juez o admin, crea un nuevo concurso, sin problemas asociados.

#### Parámetros
    {
         'title' : string // Título del contest
         'description' : string
         'start_time' : datetime // Hora de inicio del concurso
         'finish_time' : datetime // Hora de final del concurso
         'window_length' : int // Opcional
         'rerun_id' : int // Opcional (Not yet implemented)
         'public' : bool // Concurso público o no
         'token' : string // AlmacenarÃ¡ el token necesario para acceder al concurso
         'scoreboard' : int (0,100) // Porcentaje de tiempo durante el cual el scoreboard es visible
         'points_decay_factor : double (0,1)
         'partial_score' : bool Verdadero si el usuario recibirÃ¡ puntaje parcial para problemas no resueltos en todos los casos
         'submissions_gap' : int (0, finish_time - start_time) Tiempo mÃ­nimo en segundos que debe de esperar un usuario despues de realizar un envÃ­o para hacer otro
         'feedback' : enum (no, yes, partial) 
         'penalty' : int (0, INF) Entero indicando el nÃºmero de minutos con que se penaliza por recibir un no-accepted
         'time_start' : enum (contest, problem) Indica el momento cuando se inicia a contar el timpo: cuando inicia el concurso o cuando se abre el problema
         'private_users' : array Requerido si el concurso es privado. Incluye una lista de los usuarios que tienen acceso al concurso.
    }

### GET `/contests/:id/`
Si el usuario puede verlos, muestra los detalles del concurso :id ( info mínima de los problemas, tiempo restante, mini-ranking… un query sencillito, carismático y cacheable).

#### Parámetros


#### Salida
    {       
        'title': string // Título de cada concurso
        'description': string // Descripción de cada concurso
        'start_time': datetime // Hora de inicio
        'finish_time': datetime // Hora de terminación del concurso
        'window_length' : int // Indica el tiempo que tiene el usuario para envÃ­ar soluciÃ³n, si es NULL entonces serÃ¡ durante todo el tiempo del concurso
        'token': string // AlmacenarÃ¡ el token necesario para acceder al concurso
        'scoreboard': int // Entero del 0 al 100, indicando el porcentaje de tiempo que el scoreboard serÃ¡ visible
        'points_decay_factor': int // El factor de decaimiento de los puntos de este concurso. El default es 0 (no decae). TopCoder es 0.7
        'partial_score' : bool // Verdadero si el usuario recibirÃ¡ puntaje parcial para problemas no resueltos en todos los casos
        'sumbissions_gap : int // Tiempo mÃ­nimo en segundos que debe de esperar un usuario despues de realizar un envÃ­o para hacer otro
        'feedback' : enum
        'penalty' : int // Entero indicando el nÃºmero de minutos con que se penaliza por recibir un no-accepted
        'time_start' : int // Indica el momento cuando se inicia a contar el timpo: cuando inicia el concurso o cuando se abre el problema
        {
             aquí van los problemas del contest
        }
        {
             aquí va el mini rankig si es que se puede ver aun OMG
        }


    }


### GET `/contests/:id/ranking/`
Si el usuario puede verlo, Muestra el ranking completo del contest ID.

# Problems
### GET `/contests/:id/problem/:id/`
Si el usuario puede verlo, muestra el contenido del problema y referencias a las soluciones que ha enviado ese problema. Por el momento, propongo diferenciar los problemas que se esten usando en un concurso en vivo de los que son "estáticos" por la URI. Es decir, un problema en vivo siempre estará dentro de un concurso, es por eso que requiere su concurso/:id/... En cambio, un problema estático podrá ser accesado en un futuro solamente por /problems/:id, 

#### Parámetros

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
        'source' : string, el autor o concurso original del problema
        'order' : enum('normal','inverse')
        'runs' : [
                  'run_id' : int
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


### POST `/contests/:id/problem/new`
Si el usuario tiene permisos de juez o admin, crea un nuevo problema asociado al concurso :id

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

### GET `/runs/:id`
Si el usuario tiene permiso, puede ver su solución y el estado de la misma  (pending… grading… done… y la calificación). 

### GET `/runs/problem/:id`
Si el usuario tiene permiso, regresa las referencias a las últimas 5 soluciones a un problema en particular que el mismo usuario ha enviado, y su estado y calificación.

# Clarifications
### POST `/clarifications/new`
Si el usuario tiene permiso, envía una clarificación sobre un problema en particular.  En los parámetros se envía el ID del problema. La API regresa un ID para trackearla de alguna forma.

#### Parámetros entrada
    {
        'problem_id' : int
        'contest_id' : int (opcional si el problema no está dentro de un concurso)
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

# Notifications
### GET `/noticitacions/contest/:id`
Si el usuario tiene permiso, la API regresa la lista de notificaciones que los jueces han mandado sobre un concurso :id en particular.

### POST `/notifications/new``
Si el usuario tiene permisos de juez o admin, crea una nueva notificación.


# Regresan HTML:
### GET `/arena/`
Regresa el HTML de la arena. Si el usuario no esta loggeado, muestra el login. Si está loggeado, por el momento muestra la lista de concursos obtenida por /contests/
### GET `/arena/:contest_alias`
Si el usuario puede verlo, regresa el HTML asociado a un concurso, /contests/:id
### GET `/arena/:contest_alias/scoreboard`
Si el usuario puede verlo, regresa el HTML asociado a un concurso, arreglando de forma bonita los contenidos de /contests/ranking/:id