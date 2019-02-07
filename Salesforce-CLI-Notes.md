### Set an existing scratch org to be the *default* scratch org

```` sh
sfdx force:config:set defaultusername=someone@somewhere.org

````

### Create a new scratch org and set it as the default

```` sh
sfdx force:org:create -s -a some-alias 
````

### Set the default Dev Org
```` sh
sfdx force:config:set defaultdevhubusername=me@myhub.org -g
````