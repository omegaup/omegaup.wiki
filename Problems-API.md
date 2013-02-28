## POST `problem/create`

### Descripción
Crea un nuevo problema.

### Privilegios
Usuario loggeado

### Parámetros
| Parámetro | Tipo | Descripción  | Opcional? |
| -------- |:-------------:| :-----|:-----|
|`author_username`|string|Username del usuario que originalmente redactó el problema||
|`title`|string|Título del problema||
|`source`|string|Fuente del problema (UVA, OMI, etc..)||
|`public`|int|`0` si el problema es privado. `1` si el problema es público||
|`validator`|string|Define cómo se van a comparar las salidas del los concursantes con las salidas oficiales. Ver la tabla de **validadores**||
|`time_limit`|int|Límite de tiempo de ejecución para cada caso del problema en segundos. (TLE)||
|`memory_limit`|int|Límite de memoria en tiempo de ejecución para cada caso del problema en KB (MLE)||
|`order`|string|||
|`problem_contents`|FILE|Un archivo ZIP con los contenidos del problema: [Cómo escribir problemas para omegaup](Cómo-escribir-problemas-para-Omegaup)||

#### Validadores
| Tipo | Descripción |
| -------- |:-------------|
|`literal`||
|`token`||
|`token-caseless`||
|`token-numeric`||

### Regresa

| Parámetro | Tipo | Descripción  |
| -------- |:-------------:| :-----|
|`status`|string|Si el request fue exitoso, regresa `ok`| 
|`uploaded_files`|array[]string|Arreglo de archivos que fueron desempacados||

