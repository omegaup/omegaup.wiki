# Problemas de Lenguaje (C/C++/Java/Pascal)

Para subir un problema a omegaup hay que guardar los contenidos en un archivo **.ZIP** (no `.rar`, `.tar.bz2`, `.7z`, `.zx`). El nombre del zip no es importante.

El zip debe contener los siguientes elementos:

### cases/

* Esta carpeta debe contener todos los casos con extensiones .in y .out. El nombre de cada archivo no importa, pero los nombres deben estar correctamente pareados, por ejemplo: `1.in 1.out`, `hola.in hola.out`. 

* **El uso del `.` (punto) para un nombre de caso está prohibido, a menos que desees usar casos agrupados:** 

* omegaUp soporta casos agrupados. Es decir, para obtener puntos hay que resolver todos los casos de un sólo grupo. Este tipo de evaluación es útil cuando el conjunto de respuestas posibles para un problema es muy pequeño. Para agrupar, simplemente hay que separar el nombre del grupo con un `.` del nombre del caso. No hay límite en el número de grupos. 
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

* Los problemas interactivos deben hacerse utilizando [libinteractive](https://omegaup.com/libinteractive/). Pueden encontrar más información en esa página.

* Para referencia de cómo debe estar estructurado un problema interactivo, pueden usar [Cave de la IOI 2013](https://omegaup.com/resources/cave.zip) como ejemplo.

### validator.$lang$ (opcional)

* Si tu problema necesita un validador personalizado, incluye un archivo llamado `validator.$lang$` en la raíz del zip, donde `$lang$` es uno de `c`, `cpp`, `java`, `p` (Pascal), `py`. Solo necesitas un validador, y es independiente del lenguaje del concursante.

* Dentro del validador, puedes abrir un archivo llamado `data.in`, que es el mismo archivo de entrada que se le dio al programa del concursante. En la entrada del validador (que puedes leer normal usando `scanf` o `cin`), se encuentra la salida del concursante. Es similar a como si se ejecutara `./concursante < data.in | ./validador nombredelcaso` en una consola, donde `nombredelcaso` es el nombre del `.in` del caso actual, pero sin la extensión.

* Adicionalmente puedes abrir un archivo llamado `data.out`, que contiene el `.out` asociado al `.in` actual.

* El código del validador **debe** escribir un número de punto flotante entre 0 y 1 a salida estándar, que indica el porcentaje del caso que el concursante tuvo bien. Si no escribes nada, resultará en un JE. Si escribes un valor menor que 0, el puntaje será 0, mientras que si escribes un valor mayor a 1, el puntaje será 1.

* Los validadores también corren en el sandbox, igual que los programas de los concursantes. Si llega a haber algún error con el código del validador (WA, RFE, RTE, etc.), el envío se juecea como JE.

* Aunque uses validador, debes proporcionar archivos .out (no se van a utilizar, puedes mandar archivos vacíos).

Para validar [sumas](https://omegaup.com/arena/problem/sumas), podrías usar el siguiente código en C++11:

```c++
#include <iostream>
#include <fstream>
    
using namespace std;

int main() {
  // lee "data.in" para obtener la entrada original.
  int64_t a, b, suma;
  {
    ifstream entrada_original("data.in", ifstream::in);
    entrada_original >> a >> b;
  }
  suma = a + b;

  // lee entrada estándar para obtener la salida del concursante.
  int64_t suma_concursante;
  if (!(cin >> suma_concursante)) {
    // cualquier cosa que imprimas a cerr se ignora, pero es útil
    // para depurar con debug-rejudge.
    cerr << "Error leyendo la salida del concursante" << endl;
    cout << 0.0 << endl;
    return 0;
  }

  // determina si la respuesta es correcta.
  if (suma == suma_concursante) {
    cout << 1.0 << endl;
  } else {
    cerr << "Salida incorrecta" << endl;
    cout << 0.0 << endl;
  }
  return 0;
}
```

o Python:

```python
#!/usr/bin/python
# -*- coding: utf-8 -*-

from __future__ import print_function

import logging
import sys

def _main():
  # lee "data.in" para obtener la entrada original.
  with open('data.in', 'r') as f:
    a, b = [int(x) for x in f.read().strip().split()]
  suma = a + b

  score = 0
  try:
    # Lee la salida del concursante
    suma_concursante = int(raw_input().strip())

    # Determina si la salida es correcta
    if suma_concursante == suma:
      score = 1
    else:
      # Cualquier cosa que imprimas a sys.stderr se ignora, pero es útil
      # para depurar con debug-rejudge.
      print('Salida incorrecta', file=sys.stderr)
  except Exception as e:
    log.exception('Error leyendo la salida del concursante')
  finally:
    print(score)

if __name__ == '__main__':
  _main()
```

### testplan (opcional)

* Por default, cada caso tiene un valor de 1/número-de-casos. Si deseas darle valores distintos a cada caso, crea un archivo llamado `testplan` en la raíz del .zip. En este archivo, escribe una línea por caso, de la forma

    `nombre-del-caso,-sin-.in                    puntos`

Asegúrate que ningún archivo tenga espacios en el nombre.

## Imágenes

omegaUp ya tiene soporte nativo para imágenes :). Para insertar una imagen en tu redacción,  agrega el archivo de la imagen a tu zip dentro de la carpeta `statements/` y escribe en tu `es.markdown`:

`![Texto alternativo](imagen.jpg)`

Los formatos soportados son: jpg, gif, png. Cuida el tamaño de tu imagen, no se puede re-escalar en el markdown. Trata de que la imagen no pase de los 650 pixeles de ancho.

## Zips de ejemplo

Aquí hay algunos zips de ejemplo que usamos en los tests de omegaUp:

[https://github.com/omegaup/omegaup/tree/master/frontend/tests/resources] (https://github.com/omegaup/omegaup/tree/master/frontend/tests/resources)

## Errores y bugs conocidos de omegaUp

* Es de suprema importancia que las carpetas `/cases` y `/statements` estén directamente en la raíz del .zip, sin carpetas intermedias. [Bug link] (https://github.com/omegaup/omegaup/issues/310)  Una forma de hacerlo en la consola de Linux/Mac es con el comando `zip -r miproblema.zip *` desde el directorio del problema.
* **Asegúrate 2 veces de que los nombres de los casos .in y .out están correctamente pareados**. Un síntoma de este error es que el evaluador calificará como `JE` todos los envíos para ese problema por que no encuentra una entrada o una salida. [Bug link] (https://github.com/omegaup/omegaup/issues/311)
* omegaUp corre en Linux, así que sí hay diferencia entre mayúsculas y minúsculas. Si tu carpeta se llama `Cases`, no la va a encontrar, al igual que si tus archivos de entrada terminan en `.In`.


Cualquier duda, contacta a [joemmanuel](mailto:joemmanuel@gmail.com) y [lhchavez](mailto:lhchavez@lhchavez.com)

# Problemas de Karel
Primero intenta usar https://omegaup.com/karel.js/

Si ya tienes hechos los casos y te da flojera convertirlos con karel.js, estos puntos son para Windows. Antes que nada hay que tener instalado python 2.7 (http://www.python.org/download/releases/2.7.5/) y agregar al PATH (variable de entorno) la ruta de Python (que si le das next, next en la instalacion, la ruta por default es C:\Pyhton27) ...bueno teniendo python y que verifiques que desde la consola DOS, puedes hacer ejecutar pyhton con el comando "python" (sin comillas), pues ya puedes seguir con los puntos de abajo.

1. Tener estos archivos a la mano: https://docs.google.com/file/d/0B6Rb3__ksbxDRC1VSDV0amRYNmc/edit?usp=sharing . Son los exes de karel.exe (ejecutar una solucion con un mundo) y kcl.exe (compilador de soluciones), el script de python (karel_mdo_convert.py), y mi script (karel-to-omegaup.bat) que usa todo lo anterior.
2. Tener en una carpeta los casos MDO y los KEC; para generarlos puedes usar el karel que hace casos, no se si lo tengas, pero lo puedes bajar de aqui: http://www.cimat.mx/~amor/Omi/Utilerias/KarelOMI.zip
3. Teniendo eso, es necesario también tener la solución, yo programo en java, así que a mis soluciones les pongo extension .JS (esta extension es porque kcl.exe interpreta JS como un codigo hecho en karel-java), o si eres de pascal, agrega .PAS (para que kcl.exe interprete que es solucion en karel-pascal)
4. Ahora sí, hay que tener en la misma carpeta los exes, el script de python y mi script.
5. Mi script lo puedes ejecutar sin parametros, cuando entres te pedirá la ruta de la solucion (.JS o .PAS) y tambien te pedira la ruta de los casos (MDO y KEC) (esta esta ruta no es necesario agregar la ultima diagonal). También puedes correrlo de la consola con el comando: karel-to-omegaup.bat path-solucion path-casos . Si la ruta tiene espacios, utiliza comillas dobles para encerrar el path, por ejemplo:  

        karel-to-omegaup.bat "karel vs chuzpa\solucion.js" "karel vs chuzpa\casos"

6. Si todos los archivos están en su lugar, primero tratará de compilar la solucion.js (usando kcl.exe que genera un archivo .KX con el mismo nombre y en la misma ruta de la solucion), luego creará los mundos .IN usando los MDO (busca todos los archivos con extension MDO que se encuentren en la carpeta "path-casos" ). Un punto importante es que el script de python (karel_mdo_convert.py) necesita que el KEC exista, es decir si el MDO se llama caso1.MDO es necesario que exista caso1.KEC. Si eso esta bien, el script de python extrae la información de beepers, orientacion, y posicion, si esta informacion existe, se la agrega al archivo IN que genera.
8. Una vez que se genera el archivo IN, mi script ejecuta karel.exe usando el archivo IN que acaba de generar y la solución compilada (con extension KX) como parametro y con ello te genera el archivo OUT para ese IN. Es necesario que la solucion este bien, ya que de esta depende que se genere bien el OUT.
9. Mi script BAT, crea una carpeta "cases" dentro de la carpeta de que contenia los casos, y ahi se van guardando los IN y OUT para Karel.
10. Listo ya tienes la carpeta cases con los IN y OUT, ya solo crea la carpeta statements con el es.markdown y que comprimas como cuando haces problemas de Lenguaje.