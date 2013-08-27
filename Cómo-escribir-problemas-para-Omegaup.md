# Problemas de Lenguaje (C/C++/Java/Pascal)

Para subir un problema a Omegaup hay que guardar los contenidos en un archivo **.ZIP** (no `.rar`, `.tar.bz2`, `.7z`, `.zx`). El nombre del zip no es importante.

El zip debe contener los siguientes elementos:

### cases/

* Esta carpeta debe contener todos los casos con extensiones .in y .out. El nombre de cada archivo no importa, pero los nombres deben estar correctamente pareados, por ejemplo: `1.in 1.out`, `hola.in hola.out`. 

* **El uso del `.` (punto) para un nombre de caso está prohibido, a menos que desees usar casos agrupados:** 

* Omegaup soporta casos agrupados. Es decir, para obtener puntos hay que resolver todos los casos de un sólo grupo. Este tipo de evaluación es útil cuando el conjunto de respuestas posibles para un problema es muy pequeño. Para agrupar, simplemente hay que separar el nombre del grupo con un `.` del nombre del caso. No hay límite en el número de grupos. 
Por ejemplo `grupo1.caso1.in grupo1.caso1.out grupo1.caso2.in grupo1.caso2.out` es un sólo grupo con 2 casos.
Los grupos pueden tener diferentes números de casos.

* No hay límite en el número de casos, sin embargo recomendamos mantener el tamaño total de los casos por debajo de los 100MB. 

Ten en cuenta que entre más casos, mayor tiempo se tomará en evaluar el problema para cada envío y puede causar una mala experiencia en el concurso debido al tiempo de espera en la cola para evaluar, en particular si una solución en la cola da `TLE`.

### statements/

* Debe contener la redacción del problema en formato markdown (el mismo formato que usa Wikipedia). El archivo se debe llamar `es.markdown`. Para previsualizar el formato puedes usar [https://omegaup.com/redaccion.php] (https://omegaup.com/redaccion.php) para ayudarse a previsualizar. 

* Soportamos LaTeX completamente. Puedes encontrar ejemplos de cómo usar LaTeX aquí [ http://www.thestudentroom.co.uk/wiki/LaTex] ( http://www.thestudentroom.co.uk/wiki/LaTex).

* Para dar una mejor experiencia a los concursantes, por favor asegúrate de que la previsualización se ve como deseas, incluyendo la tabla de casos de entrada y salida.

* Igualmente, encierra los nombres de variables en tu redacción así: `$n$`, `$x$`, etc... para que resalten de la redacción y sea fácil de localizar para los concursantes al momento del concurso, además de que evita confusiones. Para usar subíndices:  `$x_i$`

### interactive/ (opcional)

* Si quieres hacer un problema interactivo, crea esta carpeta, y dentro del archivo `unitname`, escribe el nombre que desees que tengan los archivos de los concursantes al momento de compilar, sin la extensión (aunque evita que este nombre sea Main: ese nombre es especial). Esto es necesario porque Pascal y Java necesitan que el nombre del archivo sea igual al nombre del módulo/clase.

* Dentro de la carpeta interactive, debes crear una subcarpeta por cada lenguaje que desees soportar (de entre `c`, `cpp`, `java`, `p` (Pascal), `py`). Dentro de esa carpeta, agrega todos los archivos que necesites pasarle al compilador, sin incluir el archivo del concursante, para producir un ejecutable. El punto de entrada al ejecutable debe encontrarse en un archivo llamado `Main.$lang$`, donde `$lang$` es el nombre de la subcarpeta/lenguaje.

* Para referencia de cómo debe estar estructurado un problema interactivo, pueden usar [Cave de la IOI 2013](https://omegaup.com/resources/cave.zip) como ejemplo.

### validator.$lang$ (opcional)

* Si tu problema necesita un validador personalizado, incluye un archivo llamado `validator.$lang$` en la raíz del zip, donde `$lang$` es uno de `c`, `cpp`, `java`, `p` (Pascal), `py`. Solo necesitas un validador, y es independiente del lenguaje del concursante.

* Dentro del validador, puedes abrir un archivo llamado `data.in`, que contiene el mismo stdin que se le dio al programa del concursante. En el stdin, se encuentra la salida del concursante. Es similar a como si se ejecutara `./concursante < data.in | ./validador` en una consola.

* El código del validador debe escribir un número de punto flotante entre 0 y 1 a salida estándar, que indica el porcentaje del caso que el concursante tuvo bien.

* Los validadores también corren en el sandbox, igual que los programas de los concursantes. Si llega a haber algún error con el código del validador (WA, RFE, RTE, etc.), el envío se juecea como JE.

### testplan (opcional)

* Por default, cada caso tiene un valor de 1/número-de-casos. Si deseas darle valores distintos a cada caso, crea un archivo llamado `testplan` en la raíz del .zip. En este archivo, escribe una línea por caso, de la forma

    `nombre-del-caso,-sin-.in                    puntos`

## Imágenes

Omegaup ya tiene soporte nativo para imágenes :). Para insertar una imagen en tu redacción,  agrega el archivo de la imagen a tu zip dentro de la carpeta `statements/` y escribe en tu `es.markdown`:

`![Texto alternativo](imagen.jpg)`

Los formatos soportados son: jpg, gif, png. Cuida el tamaño de tu imagen, no se puede re-escalar en el markdown. Trata de que la imagen no pase de los 650 pixeles de ancho.

## Errores y bugs conocidos de Omegaup

* Es de suprema importancia que las carpetas `/cases` y `/statements` estén directamente en la raíz del .zip, sin carpetas intermedias. [Bug link] (https://github.com/omegaup/omegaup/issues/310)  Una forma de hacerlo en la consola de Linux/Mac es con el comando `zip -r miproblema.zip *` desde el directorio del problema.

* **Asegúrate 2 veces de que los nombres de los casos .in y .out están correctamente pareados**. Un síntoma de este error es que el evaluador calificará como `JE` todos los envíos para ese problema por que no encuentra una entrada o una salida. [Bug link] (https://github.com/omegaup/omegaup/issues/311)

* Por el momento, no tenemos soporte automático público para subir problemas. Es importante tener 2 datos al  momento de subir un problema: el tiempo límite permitido y la memoria máxima permitida. En caso de que no se conozcan con certeza, si eres el admin de un concurso puedes subir una solución oficial de prueba antes del inicio para tener una referencia de estos valores.

Cualquier duda, contacta a [joemmanuel](mailto:joemmanuel@gmail.com) y [lhchavez](mailto:lhchavez@lhchavez.com)