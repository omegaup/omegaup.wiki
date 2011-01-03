#Features list
## Version 1
## Revisión 2.01
**Deadline: Finales de Abril**

**Objetivo: Tener corriendo mínimo básico para correr y evaluar concursos.**

### Pending issues
* Limitamos el número de participantes por concurso?
    * _Joe: Podríamos empezar con 50/concurso y ver cómo se comporta :) de ahí vemos si le subimos o le bajamos para la posteridad. Y claro, ir creciendo la infraestructura._

### Checklist
* **Anónimo** puede:
  * Ver página principal informativa. (Ver [[Index Mock-up]]).
  * Crear una nueva cuenta usando Facebook Connect, Google Signin u OpenID
    * <s>Ligar su Gravatar a su perfil.</s> (_lhchavez: en realidad no ligas el gravatar, solo haces una llamada a su api con el correo electrónico principal de un dude y te regresa su gravatar_)
  * Loggearse al sistema.

* **Concursante** puede:
  * Una vez loggeado, aterrizar en una página que muestre información útil (Ver [[Index Mock-up]]). 
    * Ver mensajes y noticias (notificaciones) que no haya visto previamente en la página principal.
  * Buscar por problema, usuario o escuela, sin que el usuario tenga que especificar qué es lo que está buscando.
  * Ver un listado de concursos en los que puede participar.
    *  Posibilidad de registrarse si el concurso es abierto (abierto=>registrable).
  * Ver una lista de los últimos 5 problemas que se han resuelto.
  * *Ver una lista de los últimos 5 concursos con enlace a los resultados finales*
  * Editar datos personales de su perfil, incluyendo poder ligar otra dirección de correo y elegir su dirección de corre primaria (para que Gravatar la muestre).
    * <s>Ligar su Gravatar a su perfil.</s> (_lhchavez: en realidad no ligas el gravatar, solo haces una llamada a su api con el correo electrónico principal de un dude y te regresa su gravatar_)
  * Enviar una solución a través de una página donde escriba el ID y adjunte su código, sin tener que ir a buscar el problema manualmente.
  * Ver el perfil de cualquier otro usuario.
  * *Crear concursos con los problemas ya existentes* 
  * _Dado un concurso pasado (sea abierto o cerrado), crear una repetición abierta estilo "ghost mode" donde los envíos oficiales del concurso se vayan produciendo "en tiempo real" junto con los envíos de la repetición._
  * **Modo entrenamiento perpetuo**
    * Ver listado de problemas. (Ver [[Problemas mock-up]] ).
      * El concursante podrá ver los problemas de los jueces externos:
         * UVa
         * TJU
         * UVa Live Archive
         * PKU (_en construcción_)
         * spoj.pl (_en construcción_)
         * Teddy   (_lhchavez: teddy seguirá existiendo como juez independiente? o haremos merge? yo planeo hacer merge de mi juez para jubilarlo :P_)
      * Filtrar los problemas por
         * No resueltos
         * Agregados recientemente
         * Por dificultad
         * Interesantes para mí
         * Favoritos
      * *Ver gráfica de envíos*
    * Abrir y leer un problema.
       * Seleccionar un idioma
       * Marcar problema como favorito
    * Seleccionar el lenguaje de su solución
       * Será la intersección entre lenguajes soportados por OpenJuan y el evaluador externo. Los lenguajes soportados son:
         * C, C++, Java - esos son los lenguajes "universales", porque también todas las páginas externas los aguantan
         * Python, Ruby, Perl, Pascal
         * C# ya está soportado, pero me gustaría ver si se puede hacer un workaround a todos los malignísimos hacks que tuve que hacer para que corriera.
    * Enviar una solución al problema.
    * Recibir los resultados de su envíos.
    * Ver historial de envios **de todos los concursantes** para el problema. 
      * Sólo puede ver códigos ajenos si el concursante tiene una mejor solución. 
    * Link la 'entrada' (tipo foro) sobre la discusión a el problema en cuestión.
 * **Modo concurso live**
    * Ver listado de problemas del concurso.
    * Abrir y leer un problema del concurso.
       *  Seleccionar un idioma.
    * Enviar una solución al problema del concurso.
    * Recibir retroalimentación de la solución enviada.
    * Ver historial de envios **sólo del concursante actual** y su código 
    * Ver scoreboard del concurso.

* **Problemsetter** puede:
  * Ser problemsetter por invitación de un admin (*con la intención de abrirlo más conforme vaya evolucionando esto*).
  * Crear y redactar problema
    * Taggear el problema por temas 
    * Crear nuevos tags para los problemas 
    * Subir casos de prueba.
    * Escribir la descripción de casos de prueba, a bajo nivel procurando que digan qué habilidad mide si se resuelve.
    * Escribir el texto explicativo de la solución oficial.
  * _Editar redacción del problema_
  * _Agregar traducciones del problema (hay que ver si es posible que otra persona colabore una traducción)_
  * _Editar casos de prueba (que ocasionará un rejueceo de todas las ejecuciones)_
  * Ver estadisticas por problema creado.
  * Ver código de soluciones enviadas por participante.

* **Admin** puede:
  * Ver status del sitio.
  * Ver y Editar todas las submits del sitio.
  * Asignar roles (un usuario puede ser concursante, problemsetter y juez al mismo tiempo)
  * Crear concursos
    * Seleccionar si el concurso es *abierto* o *cerrado*.
      * Seleccionar a los usuarios que pueden entrar a los concursos cerrados.
      * *Seleccionar el límite de participantes si el concurso es abierto*