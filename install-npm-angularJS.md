npm install -g @angular/cli@7.0.4
..
checkPermissions Missing write access to /usr/local/lib/node_modules
..


To resolve:

mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH


cat ~/.bash_profile 
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
...
export PATH=~/.npm-global/bin:$PATH


----
export PATH=~/.npm-global/bin:$PATH
npm install -g @angular/cli@7.0.4
...
node-pre-gyp WARN Using request for node-pre-gyp https download 
[fsevents] Success: "/Users/???/.npm-global/lib/node_modules/@angular/cli/node_modules/fsevents/lib/binding/Release/node-v64-darwin-x64/fse.node" is installed via remote
+ @angular/cli@7.0.4
added 333 packages from 224 contributors in 23.961s

----

Guide to install angular JS with npm:

https://developer.okta.com/blog/2018/08/22/basic-crud-angular-7-and-spring-boot-2

