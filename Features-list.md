#Features list
## Version 1
## Revisión 10
**Deadline: Finales de Abril**

**Objetivo: Tener corriendo mínimo básico para correr y evaluar concursos.**

### Prioridades
Cada feature tiene una prioridad indicada con *Px*, entre menor sea *x*, mayor prioridad tiene el feature. Lo ideal es hacer mini-releases cubriendo todas las prioridades correspondientes al número del mini-release. Por ejemplo, la versión 0.0, cubre todas las P0, la versión 0.1 cubre todas las P.1 y así.

* P0: Mínimo indispensable
  * Enfocarnos en lo mínimo posible para que el usuario pueda enviar soluciones a un problema. Implica crear usuarios, loggearse y subir problemas.
* P1: Concursos
  * Enfocarnos a que todo lo relacionado a concursos funcione. Crear, registrar y correr concursos.
* P2: Usabilidad básica.
  * Upgrades de usabilidad. Listas, estadísticas, perfiles, etc. 
* P3: Profesores (tengo pendiente trabajar en un featurelist completo de esto).
* P4: Ghost mode 
* P5: Badges 
* P6: Otros embellishments de prioridad baja
  * Traducciones
  * Noticifaciones chrome http://www.210computing.com/google/chrome_notifications.html


### Checklist
* **Anónimo** puede:
  * P0, Ver página principal informativa. (Ver [[Index Mock-up]]).
    * P2, Ranking a-la-topcoder
    * P6, El coder del mes
    * P2, Últimos concursos
  * P0, **Pendiente BDD: Crear una nueva cuenta usando Facebook Connect, Google Signin u OpenID**
  * P0, Loggearse al sistema (convertirse de Anónimo a Concursante).

* **Concursante** puede:
  * P0, Una vez loggeado, aterrizar en una página que muestre información útil (Ver [[Index Mock-up]]). 
    * P2, Ver mensajes y noticias (notificaciones)
    * P6,  **Pendiente BDD: Ver sólo notificaciones que no haya visto previamente en la página principal.**
  * P2, Buscar por problema, usuario o escuela, sin que el usuario tenga que especificar qué es lo que está buscando.
  * P1, Ver un listado de concursos en los que puede participar (abiertos + cerrados que lo incluyan).
    * P1, Posibilidad de registrarse si el concurso es abierto (abierto=>registrable).
  * P2, Ver una lista de los últimos 5 problemas que se han resuelto.
  * P2, Ver una lista de los últimos 5 concursos con enlace a los resultados finales
  * P0, Editar datos personales de su perfil, incluyendo poder ligar otra dirección de correo y elegir su dirección de correo primaria (para que Gravatar la muestre).
  * P2, Enviar una solución a través de una página donde escriba el ID y adjunte su código, sin tener que ir a buscar el problema manualmente.
  * P2, Ver el perfil de cualquier otro usuario.
    * P2 Ver los problemas que ha resuelto ese usuario.
    * P2 Ver los concursos en donde el usuario en cuestión ha participado y sus resultados.
    * P5 Ver los badges que ha resuelto ese usuario.
  * P1, Crear concursos con los problemas ya existentes.
    * P1, Seleccionar si el concurso es *abierto* o *cerrado*.
      * P1, Seleccionar a los usuarios que pueden entrar a los concursos cerrados.
      * P1, Generar un password y una URL específica para el concurso cerrado. Enviar datos por mail.
      * P2  Posibilidad de crear una ventana para el concurso tipo USACO. Es decir, concurso.inicio y concurso.final se vuelve un intervalo de fechas en las que puede entrar, pero una vez adentro, solo tendrá concurso.window_length tiempo para enviar soluciones el concurso.
  * P4, Dado un concurso pasado (sea abierto o cerrado), crear una repetición abierta estilo "ghost mode" donde los envíos oficiales del concurso se vayan produciendo "en tiempo real" junto con los envíos de la repetición.
  * P0, **Modo entrenamiento perpetuo**
    * P0, Ver listado de problemas. (Ver [[Problemas mock-up]] ).
      * P0, El concursante podrá ver los problemas de los jueces:
         * Local (_lhchavez: qué codename les gusta? omega?_)
         * UVa
         * TJU
         * UVa Live Archive
         * P2, PKU (_en construcción_)
         * P2, spoj.pl (_en construcción_)
         * Teddy   (_lhchavez: teddy seguirá existiendo como juez independiente? o haremos merge? yo planeo hacer merge de mi juez para jubilarlo :P_)
      * P2, Filtrar los problemas por
         * No resueltos
         * Agregados recientemente
         * Por dificultad
         * Interesantes para mí
         * Favoritos
      * P2, *Ver gráfica de envíos*
    * P0, Abrir y leer un problema.
       * P6, Seleccionar un idioma
       * P0, Marcar problema como favorito
       * P0, Ver clarificaciones previamente publicadas
       * P0, Escribir una nueva clarificación que le llegará al problemsetter, de preferencia también por email
    * P0, Seleccionar el lenguaje de su solución
       * P0, Será la intersección entre lenguajes soportados por OpenJuan y el evaluador externo. Los lenguajes soportados son:
         * C, C++, Java - esos son los lenguajes "universales", porque también todas las páginas externas los aguantan
         * Python, Ruby, Perl, Pascal
         * P2, C# ya está soportado, pero me gustaría ver si se puede hacer un workaround a todos los malignísimos hacks que tuve que hacer para que corriera.
    * P0, Enviar una solución al problema.
    * P0, Recibir los resultados de su envíos.
    * P0, Ver historial de envios **de todos los concursantes** para el problema. 
      * P0, Sólo puede ver códigos ajenos si el concursante tiene una mejor solución. 
      * P6 Pendiente BDD: Link la 'entrada' (tipo foro) sobre la discusión a el problema en cuestión.
  * P1 **Modo concurso live**
    * P1 Si el concurso es privado y el usuario no está registrado en la lista del concurso, pedirle el password.
    * P2 Guardar la hora a la que accesa el usuario por primera vez (horaPrimerLogin)
    * P2 Validar que el usuario aun este en la ventana del concurso (horaPrimerLogin, horaPrimerLogin+window_length) para que pueda ver y enviar soluciones a los problemas. 
    * P1 Ver listado de problemas del concurso.
      * P1 Abrir y leer un problema del concurso.
        * P1 Seleccionar un idioma.
        * P1 Ver clarificaciones previamente publicadas y las propias que no sean públicas. Es crucial que pueda verlas sin presionar F5.
        * P1 Escribir una nueva clarificación que le llegará al problemsetter, de preferencia también por email
      * P1 Enviar una solución al problema del concurso.
      * P1 Recibir retroalimentación de la solución enviada.
      * P1 Ver historial de envios **sólo del concursante actual** y su código 
      * P1 Ver scoreboard del concurso.
        * P6 Animar el concurso tipo ICPC World Finals con últimos n submits 
  * P5 Ver una lista de todos los badges que se pueden sacar.
    * P5 Para cada badge no desbloqueado, mostrar un tip cuando se ponga el mouse encima, si se da click mostrar la descripción corta.
    * P5 Para cada badge desbloqueado, mostrar la descripción y el último problema que se resolvió para desbloquearlo.

* **Problemsetter** puede:
  * P0 Ser problemsetter por invitación de un admin (*con la intención de abrirlo más conforme vaya evolucionando esto*).
  * P0 Crear y redactar problema
    * P0 Taggear el problema por temas 
    * P0 Crear nuevos tags para los problemas 
    * P0 Subir casos de prueba.
    * P0 Escribir la descripción de casos de prueba, a bajo nivel procurando que digan qué habilidad mide si se resuelve.
    * P0 Escribir el texto explicativo de la solución oficial.
    * P0 Escribir la fuente del problema si el problema no es suyo originalmente.
  * P0 Editar redacción del problema
  * P6 Agregar traducciones del problema (hay que ver si es posible que otra persona colabore una traducción)
  * P6 Editar casos de prueba (que ocasionará un rejueceo de todas las ejecuciones)
    * P6 En caso de que un problema sea rejueceado, avisar a toda la banda.
  * P0 Ver clarificaciones pendientes a contestar.
  * P0 Contestar clarificaciones y seleccionar si se publican o no.
  * P0 Editar clarificaciones previamente escritas.
  * P0 Ver estadisticas por problema creado.
  * P0 Ver código de soluciones enviadas por participante.

* **Admin** puede:
  * P0 Ver status del sitio.
  * P0 Ver y Editar todas las submits del sitio.
  * P0 Asignar roles (un usuario puede ser concursante, problemsetter y juez al mismo tiempo)
  * P1 Crear concursos
    * P1 Seleccionar si el concurso es *abierto* o *cerrado*.
      * P1 Seleccionar a los usuarios que pueden entrar a los concursos cerrados.
      * P1, Generar un password y una URL específica para el concurso cerrado. Enviar datos por mail.
      * P2  Posibilidad de crear una ventana para el concurso tipo USACO. Es decir, concurso.inicio y concurso.final se vuelve un intervalo de fechas en las que puede entrar, pero una vez adentro, solo tendrá concurso.window_length tiempo para enviar soluciones el concurso.
  * P5 Crear badges
    * P5 Configurar datos del badge (nombre, subir img, descripción corta, tip).
    * P5 Seleccionar los problemas necesarios para que se desbloquee el badge (AND entre todos ellos).
  * P5 Ver estadísticas de los badges
    * P5 Ver cuántos han desbloqueado cada badge
    * P5 Ver quiénes han desbloqueado los badges
