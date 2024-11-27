Angular : 
-----------------------------------------
In package.json is used for show the app dependencies and versions also used to maintain the scripts . If we maintain the scripts in the package we can call the ng comments in the terminal or we can use via npm run <keywords>

when we do ng serve , it will look into angular.json file and load all the dependencies and load the start template (index.html) -> from there it will load the app-component . this is the container and will load only one time 

Once container is loaded for html then it will load the main.ts file which mentioned in the angular.json file for bootsrapping . From main.ts it mentioned that angular component and routes . so from routes it will load the component inside the container. 



ng build -> it will create a dist folder and create a chunk files for deployment 


package.json to add the dependencies

package_lock.json to add the child dependencies with version , so if we commit this file so anyone taken this project and do npm install it will install the dependencies version from package.json and their child dependencies version will be identified from package_lock.json. so there is no version change across dependencies.

different environment configurations will be added in angular.json  ??????????



Service 
@ngonit 
HttlClientModule
Constructor
Directives : 
@for 
@if 

@injectable
Ag-grid 






