Esta es la estructura actual de la base de datos. Antes de comenzar a trabajar en lo otro, hay que definir los cambios que se le haran.

* _Comentario_
* **Tabla**
* Campos

-------
_Avisos generales que aparecen en la pagina principal_

* **Aviso**
* avisoID
* fecha
* aviso

_Cuando alguien solicita un nuevo password, se genera un token, se guarda aqui, y se le envia por correo electronico. Si coinciden despues cuando el haga click en el link, si el token es igual a este, entonces si viene de su correo, y procederemos a cambiar al pass. **Agregue una fecha para invalidar reseteos despues de cierto tiempo.**_

* **CambioPass**
* userID
* token
* IP
* fecha

_Concursos que se llevan acabo en el juez. **Agregado Estado actual**_

* **Concurso**
* contestID
* Titulo
* Descripcion
* Estado
* Inicio
* Final
* Owner

_Relacion entre Concursos y los problemas que tiene este_

* *ProblemasConcurso*
* contestID
* problemID


_Estado de todas las ejecuciones. Hay un campo de Concurso, donde es el CID (contestID) si este run fue parte de un concurso, de no ser parte de un concurso tiene un -1._

* **Ejecucion**
* execID
* LANG
* userID
* probID
* status
* tiempo
* remoteIP
* fecha
* Concurso

_Sistema de mensajería dentro del sitio._

* *Mensaje*
* id
* unread
* de
* para
* mensaje
* fecha

_Problemas del juez._

* **Problema**
* probID
* publico
* titulo
* redaccion
* tiempoLimite
* vistas
* aceptados
* intentos

_Usuarios registrados_

* **Usuario**
* userID
* nombre
* pswd
* solved
* tried
* estado
* municipio
* graduacion
* gradoestudiso
* edad
* escuela
* mail
* cuenta
* twitter
* last_check