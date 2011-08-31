# Plan
Un primer conjunto de pruebas (unittests), debería verificar que la API hace lo que dice que hace.
Después deberíamos agregar pruebas de stress y de performance.
Finalmente, debemos probar problemas de seguridad.

# Herramientas
Una búsqueda rápida en Google dice que podríamos usar

* [Selenium](http://seleniumhq.org/)
* [Jasmine](https://github.com/pivotal/jasmine/wiki)
* [Windmill](http://www.getwindmill.com/)

Igual y podríamos probar desde PHP con algo como [PHPUnit](https://github.com/sebastianbergmann/phpunit/)

# Unittests

## Configuración
Le damos al sistema de pruebas dos cosas:

* Login de administrador
* Dirección de una instancia de OmegaUp para probar

## Pruebas de usuario
* Login con los datos proporcionados
* Crear usuario
* Login con usuario
* Borrar usuario
* Asignar rol a un usuario
* Modificar datos del perfil
* Modificar password

## Pruebas de administración de concursos
* Crear concurso
* Entrar al concurso creado
* Borrar concurso

## Redacción de problemas
* Enviar un problema nuevo
* Verificar que la redacción guardada conicide
* Borrar problema
* Enviar problema con imágenes
* Verificar que los links a imágenes sean correctos

## Solución de un problema
* Abrir el problema de prueba (debería siempre haber un problema TEST en toda instalación de OmegaUp, no?)
* Enviar solución **correcta** al problema de prueba (TEST podría ser un simple A+B)
* Verificar que el juez responda **aceptado**
* Enviar solución **incorrecta** al problema de prueba
* Verificar que el juez responsa **WA**

## Pendientes de detallar
* Verificar el funcionamiento de los permisos: Probar concursos **privados**, probar crear un problema como problemsetter y que funcione, probar crear un problema como usuario normal y que falle
* Resolver un problema con múltiples cuentas, y verificar que los stats del problema se actualicen adecuadamente

# Stress tests

# Performance tests

# Security tests