Antes de empezar a escribir codigo necesitamos definir unas cuantas cosas:

Capa de abstraccion para la base de datos: **AdoDB** 
Por si algun dia decidimos cambiar de manejador, tiene un modo debug muy comodo, soporta transacciones automaticas.

Capa de bussiness logic : **mx.caffeina.webframework**
Mapea la base de datos a clases en php totalmente documentadas. Asi nos evitaremos los querys de 20 lineas. Asi que en vez de querys manipulamos objetos y ellos se encargan de construir las querys apropiadas, todo transparente para la capa del negocio. El uso es algo asi:

``` php
// crear un nuevo usuario
$usuario = new Usuario();
$usuario->setNombre( "alan" );
UsuarioDAO::save( $usuario );
echo "se creo el usuario con ID : " . $usuario->getIdUsuario();

//buscar los usuarios de la escuela tecnologico de celaya
$usuario = new Usuario();
$usuario->setEscuela("Tecnologico de Celaya");
$results = UsuarioDAO::search( $usuario );
foreach( $results as $u )
{
    $u->getNombre();
    .....
}
```

Usaremos PHP 5.3 o el tipico <5.2 ? Sugiero PHP 5.3 que tiene la clase DateTime que hace el manejo de fechas y tiempo un juego de niños. Sin embargo PHP 5.3 no viene por default, hay que hacer labor extra, lo cual esta bien para nuestro sistema pero para el stand-alone que bajara el publico no se... (_lhchavez: por el modo standalone no te preocupes: ese tiene que ser a huevo en Java para que la gente lo pueda usar con un doble click y tener cero dependencias externas. Además, va a ser sólamente la funcionalidad mínima indispensable para hacer un concurso. Si tú crees que es mejor PHP 5.3, así será :)_)

Framework para javascript: **jquery** 
Para ese toque de fade in's, slide outs, y reducir un poco el codigo js. Aparte que hace mas cross browser los ajaxasos, etc...

Otros frameworks quepueden ser utiles: uploadify para subir archivos mediante ajax con un toque de estilo y algo para colorear el codigo fuente.