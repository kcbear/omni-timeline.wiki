1. We use ng cli command to create app/service/component typescript resources, yet you cannot simply copy and paste the files into the <project>/....../static folder of the Spring boot project

2. Use ng build to output the dist/ files of the AngularJS project, esp you will notice the index.html file including the build artifacts of your AngularJS project:
<script type="text/javascript" src="runtime.js"></script><script type="text/javascript" src="polyfills.js"></script><script type="text/javascript" src="styles.js"></script><script type="text/javascript" src="vendor.js"></script><script type="text/javascript" src="main.js"></script></body>

3. Can we skip the ng build command or in other words, bundle such build step in the gradle task?
3.1 create build.gradle under the Angular JS project, as shown under the client/ folder
3.2 include the sub-project of client in the parent build.gradle



Cheat Sheet:
     **ng new frontend**, to create a frontend angular js project
? Would you like to add Angular routing? Yes
? Which stylesheet format would you like to use? CSS

     **ng g s shared/data/data**, to create the service component interacts with REST server
     **ng g c data-visual**, to create the model-view component