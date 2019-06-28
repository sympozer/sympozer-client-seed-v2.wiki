## Refactoring part: 

### 1)	Fixing the dependency XMLHttpRequest problem

This problem was solved after adding an extra Webpack config file and there’s no need to run the step « fixing hack broken dependency » anymore.

### 2)	Eliminating all the vulnerabilities 

This step was performed by using the following :
- Running the command npm audit fix.
- Updating the packages to their latest versions

Result: reducing the number of vulnerabilities from 288 to 0.

### 3)	Migrating to Angular 7 

This step was performed using the following :
- Importing the animations from @angular/animations instead of @angular/core
- Migrating from angular-cli.json to angular.json
- Upgrading most of packages. The latest versions of  TypeScript & Rxjs flow types more accurately across the application.
- Updating Angular Material. The modules starting with « Md » have been changed to « Mat » (same for the names of the components).
In addition,  this update introduced some problems regarding the layout,  it was necessary to edit the CSS. 
- Changing from Http to HttpClient, which simplifies the default ergonomics so that we don’t have to map to JSON anymore. Be careful if the method requestManager.get(url, options ?) is used because usually it’s important to add the option {responseType : ‘text’}. 
- upgrading from ng2-webstorage to ng2-webstorage. 

## Some suggestions : 
- Improving error handling methods to simplify the debugging process. 
- Fixing the problem of sideNav in dark theme on small screens. 
- Doing upgrades regularly.

