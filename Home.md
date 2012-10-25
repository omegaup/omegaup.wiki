# Home

## Nuevo en omeagup?
* [[Setup Dev Environment]]
* [[Coding guidelines]]

## Se te ocurrió algo nuevo?
Véase [[Ideas]]

##Features 
Véase [[Features list]]

## Base de datos
Véase [[Base de datos]]

## Decisiones de diseño
Estas son propuestas a consideración de todos:

* Encripción para todo: TODA la comunicación con OmegaUp y sus subsistemas debe ir encriptada: cliente a servidor y comunicación entre componentes. Nada de peros. La razón para esto es minimizar la probabilidad de trampas en concursos (en algún concurso de programación, alguien se puso a sniffear el tráfico). Además, con eso del firesheep y ataques similares, esto es trivial.
* Facebook Connect / OAuth / OpenID: minimicemos la cantidad de passwords en el sistema! Usando _cualquier_ sistema de federación de identidad haremos del internet un lugar más feliz para todos. Pero también hay que tomar en cuenta que debemos de soportar varias identidades para la misma persona (caso de uso básico: dude25 se registra en OmegaUp con dude25@hotmail.com usando OpenID. Después, un profe lo agrega a OmegaUp por motivos de una clase como a00888888@itesm.mx. Debe haber un mecanismo mediante el cual confirme que es el dueño de esa otra cuenta y ambas direcciones y _dude25_ son aliases para la misma persona).
* Desacoplamiento de componentes: La razón de eso es que hay un plan de migración de parte de la funcionalidad de _Frontend_ hacia _Arena_ en un futuro y necesitamos que sea lo más fácil posible. Además, para ofrecer la opción de _HappyMeal_ también es necesario.
* Lenguajes de programación: Todos los backends (_Grader_, _Runner_, _Arena_, _HappyMeal_) estarán escritos en Scala, _Frontend_ estará en PHP+MySQL, _UX_ estará en HTML+JavaScript/jQuery.

## Arquitectura
Estos son los componentes de OmegaUp y cómo se conectan entre sí _(los nombres son codenames temporales)_:

* [[UX]]: Hay dos componentes de la interfaz de usuario: _UX_, que es la interfaz de _Arena_ / _HappyMeal_, y el resto de la página. El resto de la página, lo genera directamente _Frontend_. HTML+JS.
* [[Frontend]]: También conocido como _Alanboy's domain_. En la versión 1.0, el frontend hará toda la chamba de _Arena_, pero la idea es que eventualmente eso se convierta en un sistema separado. _Frontend_ manejará _todo_ lo que no se refiera a concursos: administración de problemas y concursos, usuarios, rankings, problemas resueltos y faltantes, los "achievements", el scoreboard, etc. _Frontend_ hará uso de _Runner_ para compilar y ejecutar programas en la primera versión, y servirá como frontend para _Arena_ en las versiones posteriores. PHP+MySQL.
* [[Arena]]: Es el sistema de concursos propiamente a partir de la versión 2. _Arena_ se encargará de toda la lógica de concursos y de comunicarse con _Grader_. _Arena_ debe poder tener un backend MySQL o H2, para el caso de la versión para llevar. Scala+{MySQL,H2}.
* [[Grader]]: El encargado de mantener la cola de envíos y enviarlos a el/los _Runner_, recibir la respuesta y establecer un veredicto. También se encarga de comunicarse con los servidores externos (UVa, PKU, TJU, spoj.pl, LiveArchive) en caso de que el problema no esté localmente. Scala.
* [[Runner]]: _Runner_ es un sistema des-centralizado y asíncrono de compilación y ejecución de programas. Los demás sistemas se pueden comunicar con _Runner_ mediante un API RESTful. Runner sabe cómo compilar, ejecutar y pasarle el _input_ a los programas que envíe el usuario, pero no sabe cómo verificar si están bien o no (eso es trabajo de _Grader_). Es básicamente un frontend bonito para _Sandbox_. Scala.
* [[Sandbox]]: Es una versión adaptada y mejorada de MOE-eval, cortesía de la IOI. Puede (hasta ahorita) ejecutar código en C, C++, Mono (+hacks), Perl, Python, Ruby, Java, Scala. C.
* [[HappyMeal]]: _HappyMeal_ (o _CajitaFeliz_) es una versión standalone minimalista de OmegaUp que únicamente sirve para montar concursos, monitorear el jueceo y administrar problemas. En otras palabras, si juntas _HappyMeal_ con _Arena_, _Grader_, _Runner_ y _UX_ en el mismo .jar, tendrás un Judge-in-a-box. Este componente es _la_ razón por la cual _Arena_, _Runner_ y _UX_ deben estar lo más des-centralizados posibles. Esto se hará en la versión 2 ó 3. Scala.

[[ https://github.com/omegaup/omegaup/raw/master/stuff/docs/omegaup.png ]]

## Mision
Elevar la cota inferior del nivel nacional en algoritmos. 