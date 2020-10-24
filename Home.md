# ¡Bienvenido a omegaUp!

## ¿Quieres hacer un concurso?

* [[Cómo escribir problemas para omegaUp]]
* [[Corre un concurso en tu escuela]]

## ¿Quieres ayudar a desarrollar?

* [[Cómo empezar a desarrollar]] ([Also available in English](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)))
* [[Coding guidelines]] ([Also available in English](https://github.com/omegaup/omegaup/wiki/Coding-Guidelines-(English)))

## Decisiones de diseño

* Encriptación para todo: TODA la comunicación con OmegaUp y sus subsistemas debe ir encriptada: cliente a servidor y comunicación entre componentes. Nada de peros. La razón para esto es minimizar la probabilidad de trampas en concursos (en algún concurso de programación, alguien se puso a sniffear el tráfico). Además, con eso del firesheep y ataques similares, hacer esto es trivial.
* Facebook Connect / OAuth / OpenID: ¡minimicemos la cantidad de passwords en el sistema! Usando _cualquier_ sistema de federación de identidad haremos del internet un lugar más feliz para todos. Pero también hay que tomar en cuenta que debemos de soportar varias identidades para la misma persona (caso de uso básico: dude25 se registra en OmegaUp con dude25@hotmail.com usando OpenID. Después, un profe lo agrega a OmegaUp por motivos de una clase como a00888888@itesm.mx. Debe haber un mecanismo mediante el cual confirme que es el dueño de esa otra cuenta y ambas direcciones y _dude25_ son aliases para la misma persona).
* Desacoplamiento de componentes: La razón de eso es que hay un plan de migración de parte de la funcionalidad de _Frontend_ hacia _Arena_ en un futuro y necesitamos que sea lo más fácil posible.
* Lenguajes de programación: Todo el backend está escrito en Go/C, _Frontend_ está en PHP+MySQL, _UX_ está en HTML+JavaScript.

## Arquitectura
Estos son los componentes de OmegaUp y cómo se conectan entre sí _(los nombres son codenames temporales)_:

* [[UX]]: Hay dos componentes de la interfaz de usuario: _UX_, que es la interfaz de _Arena_, y el resto de la página. El resto de la página, lo genera directamente _Frontend_. JS.
* [[Frontend]]: _Frontend_ es una colección de controladores (del modelo MVC) que manejan toda la interacción con el sitio: administración de problemas y concursos, usuarios, rankings, problemas resueltos y faltantes, el scoreboard, etc. _Frontend_ se comunica con _Backend_ para compilar y ejecutar programas. PHP+MySQL.
* [[Backend]]: El subsistema de evaluación. Escrito en Go.
  * [[Grader]]: El encargado de mantener la cola de envíos y enviarlos a el/los _Runner_, recibir la respuesta y establecer un veredicto.
  * [[Runner]]: _Runner_ es un sistema des-centralizado y asíncrono de compilación y ejecución de programas. Los demás sistemas se pueden comunicar con _Runner_ mediante un API RESTful. Runner sabe cómo compilar, ejecutar y pasarle el _input_ a los programas que envíe el usuario, así como verificar si están bien o no. Es básicamente un frontend bonito y distribuido para _Minijail_.
  * [[Minijail]]: Es un fork del sandbox de Linux de Chrome OS. Puede ejecutar código en C, C++, Perl, Python, Ruby, Java, Karel. Escrito en C.

Para más detalles, puedes consultar los dos papers que han sido publicados en el journal del IOI:

* Luis Héctor CHÁVEZ, Alan GONZÁLEZ, Joemmanuel PONCE.
omegaUp: [Cloud-Based Contest Management System and Training Platform in the Mexican Olympiad in Informatics](http://ioinformatics.org/oi/pdf/v8_2014_169_178.pdf)
* Luis Héctor CHÁVEZ. [libinteractive: A Better Way to Write Interactive Tasks](https://ioinformatics.org/journal/v9_2015_3_14.pdf)

## Navegadores Soportados

Los navegadores oficialmente soportados son los siguientes:

* [Chrome](https://www.chromium.org/getting-involved/dev-channel): Stable Channel

* [Firefox](https://www.mozilla.org/en-US/firefox/releases/): V.46+

* [Internet Explorer](https://support.microsoft.com/en-us/help/969393/information-about-internet-explorer-versions): 10 Consumer Preview

* [Edge](https://www.microsoft.com/es-mx/windows/microsoft-edge): All versions