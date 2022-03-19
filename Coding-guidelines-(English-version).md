# General
Many of the things expressed in the coding guidelines are validated on GitHub by liters and integration tests.
  - Whenever possible, this process should be automated to avoid regressions and facilitate the code review work.
* All code must declare data types in the interfaces (in function parameters and the type of data they return).
  - It is also preferred that arrays/maps inside functions have type annotations to make them easier to understand.
  - In the frontend we use [TypeScript](https://www.typescriptlang.org/), in PHP we use [Psalm](https://psalm.dev/) and in Python we use [mypy](http://mypy -lang.org/).
* All code (and comments) are written in English.
* Changes in functionalities or new functionalities must be accompanied by their respective new/modified tests.
* Avoid using `null` and `undefined` wherever possible. Especially in function parameters.
  - `null` should only be used when there is something a user did not provide.
  - `undefined` should only be used in the declaration of optional parameters in TypeScript functions.
  - Avoid declaring types that can be `null` and `undefined` at the same time.
  - If there are several parameters or fields that can be `null`/`undefined`, they should all be able to be null independently: if there are subsets of parameters/fields that must be passed together, it is better to create an intermediate type that groups them together. For example,
  

    ```php
    function MyFunc(
        \OmegaUp\DAO\Problems $problem,
        bool $customValidator,
        string|null $validatorLanguage = null,
        int|null $validatorTimeout = null,
    ): void {
    ```

   In this function, `$validatorLanguage` and `$validatorTimeout` must _be_ specified if `$customValidator` is `true`, and must _not_ be specified otherwise. So it's better to create another type that groups them:
    ```php
    /**
     * @psalm-type ValidatorOptions=array{language: string, timeout: int}
     */
    // ...
    /**
     * @param null|ValidatorOptions $customValidatorOptions
     */
    function MyFunc(
        \OmegaUp\DAO\Problems $problem,
        array? $customValidatorOptions = null,
    ): void {
    ```
   - Each possible `undefined`/`null` parameter doubles the number of combinations a function can receive, and this grows exponentially. Try to limit this to < 10.
   
* Functions that change their behavior significantly depending on flags/conditionals should be avoided. It is preferred that multiple functions be declared and the appropriate function be called.
* Whenever possible, use the [Guard Clause Pattern](https://refactoring.com/catalog/replaceNestedConditionalWithGuardClauses.html).
* There must not be any unused code. Removing unused code is preferred to commenting it out. At the end of the day, it can always be retrieved using the git history.
* Is preferred the use of [camelCase](https://en.wikipedia.org/wiki/Camel_case)  for function/variable/class names. Exceptions where [snake_case](https://en.wikipedia.org/wiki/Snake_case) is used are:
   - columns in MySQL
   - variables and parameters in Python
   - API parameters
   
* It is preferred to avoid the use of abbreviations in the code (both in variable names and in comments). Abbreviations are not completely obvious to everyone.
* It is preferred to minimize the distance between where variables are declared and the first time they are used. Because, we want to minimize the amount of non-relevant code that has to be read to know what a variable contains.
* Comments should be used to explain complicated or non-intuitive parts of the code. You don't need to add comments to describe what the code does, instead you can explain _why_.
* Comments should be used to explain complex or non-intuitive parts of the code. It is unnecessary to add comments to describe what the code does and it is preferred to explain _why things are done the way they are done_.

# Format

* We delegate the job of deciding how to style the code to the automated tools. We use [yapf](https://github.com/google/yapf) for Python, [prettier.io](https://prettier.io/) for TypeScript/Vue, and [phpcbf](https://github. com/squizlabs/PHP_CodeSniffer) for PHP. You can validate the style by calling `./stuff/lint.sh validate`.
* - 2/4 spaces are used (depends on the type of file), not tabs.
   - The end-of-line must be Unix-style (`\n`), not Windows-style (`\r\n`).
   - The brace goes on the same line as the previous statement.
    ```php
    if (condicion) {
        bloque;
    }
    ```
  - Include a space between the keywords and parentheses for: `if`, `else`, `while`, `switch`, `catch`, `function`.
   - Function calls do not have a space before the parentheses.
   - No spaces are left inside the parentheses.
   - A space after each comma, but no space before it.
   - All binary operators must have a space before and one after.
   - There should not be more than one blank line in a row.
* There should not be empty comments.
* No `/* ... */` block comments should be used, only `// ...` line comments.
 

# PHP
* Tests must be run before committing and all must pass 100%, no exceptions.
* Functions that require O(n) queries to the database (this includes operations with DAOs) should be avoided. Instead, queries should be created manually so that they do all the functionality in a single round trip.
*  With the exception of functions that implement the API, none function can receive a parameter of type `\OmegaUp\Request`. All API functions must validate parameters, extract them to variables with the correct types, and call functions with these variables instead of the original `\OmegaUp\Request` .
* All functions must be commented with the style:
   ```php
   /**
    * set
    *
    * If cache is on, save value in key with given timeout
    *
    * @param string $value
    * @param int $timeout
    * @return boolean
    */
   public function set($value, $timeout) { ...
   ```
* Exceptions must be used to report erroneous conditions. The use of functions that return true/false is allowed when they are expected values.
* All APIs must report their results in the form of associative arrays.
* Use [RAII](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) when convenient, mainly when managing resources (files, etc...)

# Vue

* Avoid creating components that change their behavior significantly depending on flags/conditionals. It is preferred that the distinct behavior be abstracted using [`slot`s](https://vuejs.org/v2/guide/components-slots.html) so that it can be customized by the calling component. If there are multiple components that are going to use this different behavior, you can create _another_ component that has the appropriate `slot`.
* As the entire interface must be able to be displayed in several languages, texts should not be written directly and translation strings should be used instead.
* Avoid concatenating translation strings, because different languages may use different word orders. It is preferred to create a translation string with replaceable parameters and use the `ui.formatString` function:
  ```typescript
  <!-- Bad example:
  contestRanking = "Contest ranking: "
  -->
  <div>{{ T.contestRanking }} {{ user.rank }} {{ user.username }} {{ user.name }} {{ user.score }}</div>

  <!-- Better example:
  contestRanking = "Contest ranking: %(rank) %(username) %(name) %(score)"
  -->
  <div>{{ ui.formatString(T.contestRanking, { rank: user.rank, user: user.username, name: user.name, score: user.score }) }}</div>
  ```
 * Avoid assigning colors in hexadecimal or `rgb(...)` format. Instead, the colors should be declared as variables so that dark mode doesn't break.
* Avoid using [lifecycle hooks](https://v3.vuejs.org/api/options-lifecycle-hooks.html) _unless_ there is something in the component that interacts directly with the DOM.
   - Direct interaction with the DOM should also be avoided.
* Using [computed properties and watchers](https://vuejs.org/v2/guide/computed.html) is preferred over manipulating variables programmatically.

# TypeScript

* Cuando una función tenga más de 2-3 parámetros y _sobre todo_ si esos parámetros son del mismo tipo y definitivamente si tiene varios parámetros opcionales, se prefiere cambiar los parámetros por un objeto. Ejemplo:
  ```typescript
  // Ejemplo malo:
  function updateProblem(problem: Problem, previousVersion: string, currentVersion: string, points?: int): void {
    // ...
  }

  // Ejemplo mejor:
  function updateProblem({
    problem,
    previousVersion,
    currentVersion,
    points,
  }: {
    problem: Problem;
    previousVersion: string;
    currentVersion: string;
    points?: int;
  }): void {
    // ...
  }
  ```
* Se prefiere el uso de camelCase para nombres de funciones/variables/clases.
* Se debe evitar el uso de [Type Assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions). Únicamente se permite en los siguientes casos:
  - Cuando se está interactuando con el DOM (`document.querySelector` y sus amigos).
  - Para declarar que una literal vacía (`null`, `{}`, `[]`) es de cierto tipo ejemplo: `null as null | string`, `[] as []types.Foo`.
  - En las pruebas, para declarar `params` en el constructor de Vue.
* jQuery ha sido deprecado y ya no se puede usar en ningún lugar.

# Python

* Cuando una función tenga más de 2-3 parámetros y _sobre todo_ si esos parámetros son del mismo tipo y definitivamente si tiene varios parámetros opcionales, se prefiere cambiar los parámetros para que se deban recibir por nombre. Ejemplo:
  ```python
  # Ejemplo malo:
  def updateProblem(problem: Problem, previousVersion: str, currentVersion: str, points: Optional[int] = None) -> None:
    # ...

  # Ejemplo mejor:
  def updateProblem(
    *,
    problem: Problem,
    previousVersion: str,
    currentVersion: str,
    points: Optional[int] = None,
  ) -> None:
    # ...
  ```
* Se prefiere el uso de snake_case para nombres de funciones y variables, y CamelCase para clases.
