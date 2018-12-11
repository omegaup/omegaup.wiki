### For those of you who want to contribute on the vuefication read this [link](https://pastebin.com/5psKRQpH). 
Special thanks to @CarlosCordova18

***

Following are more guidelines to follow while migrating smarty templates to Vue : 

* ID's are not allowed inside Vue Components
* Invoke the API calls from JS files instead of the .vue files .
* Prefer to Use document.querySelector() ( Click [Here](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector) for more info ) instead of using jQuery.
* Prefer to use the [guard clause pattern ](https://refactoring.com/catalog/replaceNestedConditionalWithGuardClauses.html)
* Remove unnecessary logging prior to committing.
* Try to follow other files as much as possible . ( For example [this](https://github.com/omegaup/omegaup/blob/fb251f8d3b8d1514ac345cf4ebfa58b129c05cff/frontend/www/js/omegaup/admin/user.js#L69-L71) )
* Whenever passing data from .tpl files to JS files use payload as variable name.
* All HTML element names should use kebab-case.
* Remove unnecessary imports in the files.
* Use camelCase consistently for method names.
* Use ES6 interpolation which is more concise.
* Use let and const exclusively in JavaScript.
* If you want to modify any HTML, CSS or anything DOM related , better to do it in Vue files.
* In HTML you should always use double quotes. Single quotes are only used in JavaScript, Python, and PHP.

