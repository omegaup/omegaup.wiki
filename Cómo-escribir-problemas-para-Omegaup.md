# Problemas de Lenguaje (C/C++/Pascal)

Para subir un problema a Omegaup hay que guardar los contenidos en un archivo **.ZIP**. El nombre del zip no es importante.

El zip debe contener 2 carpetas:

## cases/

* Esta carpeta debe contener todos los casos con extensiones .in y .out. El nombre de cada archivo no importa, pero los nombres deben estar correctamente pareados, por ejemplo: `1.in 1.out`, `hola.in hola.out`. 

**El uso del `.` (punto) para un nombre de caso está prohibido, a menos que desees usar casos agrupados:** 


* Omegaup soporta casos agrupados. Es decir, para obtener puntos hay que resolver todos los casos de un sólo grupo. Este tipo de evaluación es útil cuando el conjunto de respuestas posibles para un problema es muy pequeño. Para agrupar, simplemente hay que separar el nombre del grupo con un `.` del nombre del caso. No hay límite en el número de grupos. 
Por ejemplo `grupo1.caso1.in grupo1.caso1.out grupo1.caso2.in grupo1.caso2.out` es un sólo grupo con 2 casos.
Los grupos pueden tener diferentes números de casos.

* No hay límite en el número de casos, sin embargo recomendamos mantener el tamaño total de los casos por debajo de los 100MB. 

Ten en cuenta que entre más casos, mayor tiempo se tomará en evaluar el problema para cada envío y puede causar una mala experiencia en el concurso debido al tiempo de espera en la cola para evaluar, en particular si una solución en la cola da `TLE`.

## statements/

* Debe contener la redacción del problema en formato markdown (el mismo formato que usa Wikipedia). El archivo se debe llamar `es.markdown`. Para previsualizar el formato puedes usar [https://omegaup.com/redaccion.php] (https://omegaup.com/redaccion.php) para ayudarse a previsualizar. 

* Soportamos LaTeX completamente. Puedes encontrar ejemplos de cómo usar LaTeX aquí [ http://www.thestudentroom.co.uk/wiki/LaTex] ( http://www.thestudentroom.co.uk/wiki/LaTex).

* Para dar una mejor experiencia a los concursantes, por favor asegúrate de que la previsualización se ve como deseas, incluyendo la tabla de casos de entrada y salida.

* Igualmente, encierra los nombres de variables en tu redacción así: `$n$`, `$x$`, etc... para que resalten de la redacción y sea fácil de localizar para los concursantes al momento del concurso, además de que evita confusiones. Para usar subíndices:  `$x_i$`

## Imágenes

Omegaup ya tiene soporte nativo para imágenes :). Para insertar una imagen en tu redacción,  agrega el archivo de la imagen a tu zip dentro de la carpeta `statements/` y escribe en tu es.markdown:

`![Texto alternativo](imagen.jpg)`

Los formatos soportados son: jpg, gif, png. Cuida el tamaño de tu imagen, no se puede re-escalar en el markdown. Trata de que la imagen no pase de los 650 pixeles de ancho.

## Errores y bugs conocidos de Omegaup

* Ocupamos que las carpetas /cases y /statements estén directamente en la raíz del .zip, sin carpetas intermedias. [Bug link] (https://github.com/omegaup/omegaup/issues/310)  Una forma de hacerlo en la consola de Linux/Mac es con el comando `zip -r miproblema.zip *` desde el directorio del problema.

* **Asegúrate 2 veces de que los nombres de los casos .in y .out están correctamente pareados**. Un síntoma de este error es que el evaluador calificará como `JE` todos los envíos para ese problema por que no encuentra una entrada o una salida. [Bug link] (https://github.com/omegaup/omegaup/issues/311)

* Por el momento, no tenemos soporte automático público para subir problemas. Es importante tener 2 datos al  momento de subir un problema: el tiempo límite permitido y la memoria máxima permitida. En caso de que no se conozcan con certeza, si eres el admin de un concurso puedes subir una solución oficial de prueba antes del inicio para tener una referencia de estos valores.

Cualquier duda, contacta a [joemmanuel](mailto:joemmanuel@gmail.com) y [lhchavez](mailto:lhchavez@lhchavez.com)