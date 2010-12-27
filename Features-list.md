#Features list
## Version 1
**Deadline: Finales de Abril**

**Objetivo: Tener corriendo mínimo básico para correr y evaluar concursos.**

### Pending issues
* Qué lenguajes vamos a soportar al inicio?
    * C, C++, Java - esos son los lenguajes "universales", porque también todas las páginas externas los aguantan
    * Python, Ruby, Perl, Pascal
    * C# ya está soportado, pero me gustaría ver si se puede hacer un workaround a todos los malignísimos hacks que tuve que hacer para que corriera.
* Manejaremos problemas de jueces externos?

### Wish list
* **Concursante** puede:
  * Registrarse al sistema.
  * Editar datos personales de su perfil.
  * Ver listado de concursos.
    *  Si es un concurso abierto, poder registrarse.
        * _lhchavez: por qué no simplemente en los concursos abiertos le caes y listo? así le hacen todos los demás, excepto TopCoder_
  * **Modo concurso live**
    * Ver listado de problemas del concurso.
    * Abrir y leer un problema del concurso.
       *  _seleccionar un idioma_
    * Enviar una solución al problema del concurso.
    * Recibir retroalimentación del problema.
    * Ver historial de envios y su código 
    * Ver scoreboard del concurso.
  * **Modo entrenamiento perpetuo**
    * Ver listado de problemas.
    * Abrir y leer un problema.
       *  _seleccionar un idioma_
    * Enviar una solución al problema.
    * Recibir retroalimentación del problema.
    * Ver historial de envios y sus código. (*me gustó mucho el feature de teddy de poder ver códigos ajenos sólo que tengas mejor solución*).
    * Ver scoreboard del concurso.    
    * Ver texto-solución (explicación de la solución oficial) si ya resolvió el problema.
        * _lhchavez: propongo también/en vez de que mejor se haga un thread estilo ProjectEuler, donde todos puedan discutir sus soluciones_

* **Problemsetter** puede:
  * Ser problemsetter por invitación de un admin (*con la intención de abrirlo más conforme vaya evolucionando esto*).
  * Crear y redactar problema
    * Taggear temas (*podemos dejarlo para versiones posteriores*).
    * Seleccionar tipo de evaluación para el problema
       * ACM (1 casote).
       * OMI-ANPA (muchos casitos).
           * _lhchavez: yo creo que esto no tiene mucho sentido, pues ACM es un tipo-de OMI-ANPA._
    * Subir casos de prueba.
    * Escribir la descripción de casos de prueba, a bajo nivel procurando que digan qué habilidad mide si se resuelve. (*esto conviene hacerlo desde el 
principio... supongo. Puede ser doloroso hacerlo después*).
    * Escribir el texto explicativo de la solución oficial.
  * Ver estadisticas por problema creado.
  * Ver código de soluciones enviadas por participante.

* **Admin** puede:
  * Ver status del sitio.
  * Ver y Editar todas las submits del sitio.
  *  Asignar roles (un usuario puede ser concursante, problemsetter y juez al mismo tiempo)
    * antes era _Promover usuarios de Concursante=>Problemsetter_
  * Crear concursos
    * Seleccionar si el concurso es *abierto* o *cerrado*.
      * Seleccionar a los usuarios que pueden entrar a los concursos cerrados.