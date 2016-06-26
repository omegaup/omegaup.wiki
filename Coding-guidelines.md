* Espacios, no tabs.
* Puedes validar que estás cumpliendo con el estilo llamando `stuff/php-format.py --validate`.
* El fin-de-linea debe ser estilo Unix (`\n`), no estilo Windows (`\r\n`).
* La llave va en la misma línea que el statement anterior.

        if (condicion) {
            bloque;
        }

* Un espacio entre los keywords y el paréntesis para: `if`, `else`, `while`, `switch`, `catch`, `function`.
* Las llamadas a funciones no tienen espacio antes del paréntesis.
* No se dejan espacios adentro del paréntesis.
* Un espacio después de cada coma, pero sin espacio antes.
* Todos los operadores binarios deben tener un espacio antes y uno después.
* No debe haber más de una línea en blanco seguida.
* No deben haber comentarios vacíos.
* No se deben usar comentarios de bloque `/* ... */`, solo de línea `// ...`.

# PHP

* Los tests se deben correr antes de hacer commit y todos deben pasar 100%, sin excepción.
* Cambios en funcionalidad deben ser acompañados por sus respectivos tests nuevos/modificados.
* Todas las funciones deben estar comentadas con el estilo:

        /**
         * set
         *  
         * Si el cache está prendido, guarda value en key con el timeout dado
         *      
         * @param string $value
         * @param int $timeout   
         * @return boolean
         */
        public function set($value, $timeout){ ....

* Se deben usar excepciones para reportar condiciones erróneas. El uso de funciones que regresen true/false es permitido cuando son valores esperados.
* Todas las APIs deben reportar sus resultados en forma de arreglos asociativos.
* Usar [RAII](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) cuando sea conveniente, principalmente en la administración de recursos (archivos, etc...)