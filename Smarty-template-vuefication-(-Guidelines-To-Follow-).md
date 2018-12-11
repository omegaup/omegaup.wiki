### To those of you who want to contribute on the migration of the `smarty templates` to *Vue*.
This is the workflow I usually follow (please, if there's something I'm wrong about, let me know):
 
- Look for the php file that renders the template you plan to migrate in https://github.com/omegaup/omegaup/tree/master/frontend/www. Then look in that file if there are some variables being passed to the view through smarty.
- (Omit this if there are not variables being passed) Create in the view an script tag, with the content similar to: https://github.com/omegaup/omegaup/blob/master/frontend/templates/user.profile.tpl#L4
- In the `template` file, create a `div` tag with an id to be used for the Vue instance, similar to: https://github.com/omegaup/omegaup/blob/master/frontend/templates/user.profile.tpl#L5
- Create the Vue component in a `.vue` file, it should contain all similar to the template you are migrating (and don't forget to delete that code on the smarty template file). Make sure that the Vue component is located in its respective folder inside: https://github.com/omegaup/omegaup/tree/master/frontend/www/js/omegaup/components
- Create the Vue instance that will render the Vue component you created before in a `.js` file in its folder inside: https://github.com/omegaup/omegaup/tree/master/frontend/www/js/omegaup
- Add the entry to `webpack.config.js` with the `js` file you created before, similar to (or any of the entries there): https://github.com/omegaup/omegaup/blob/master/webpack.config.js#L29
- Run `yarn install && yarn run dev`, a new file should be created on `./frontend/www/js/dist/your_file_name_in_webpack_entry`
- Create a script tag inside the template you are migrating that references the file created in the previous step, similar to: https://github.com/omegaup/omegaup/blob/master/frontend/templates/user.profile.tpl#L6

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

