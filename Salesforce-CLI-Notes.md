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


### moving a record type definition from one package to another
When limits of what can be done with the API are hit.  Don't waste time trying to fix a broken scratch org. just a new one and push to that.
```
pogilvie: (master):~/Projects/phc-> make
sfdx force:source:push -u phc
PROJECT PATH                                                                ERROR
──────────────────────────────────────────────────────────────────────────  ─────────────────────────────────────
phc-base/objects/PersonAccount/recordTypes/Participant.recordType-meta.xml  Cannot delete record type through API
ERROR running force:source:push:  Push failed.
```

````

### Winter 19 Bug
````
sfdx force:source:pull -u graphik
ERROR running force:source:pull:  Metadata API received improper input. Please ensure file name and capitalization is correct. Load of metadata from db failed for metadata of type:AppMenu and file name:AppSwitcher.
````
Add this to .forceignore to workaround

````
AppSwitcher.appMenu
````

### Push Communities
[stack exchange](https://salesforce.stackexchange.com/questions/241508/how-do-i-use-sfdx-tool-to-publish-a-community-page-on-a-scratch-org)
````
{
  "orgName": "peter Company",
  "edition": "Developer",
  "features": ["Communities", "Sites"],
  "settings": {
    "orgPreferenceSettings": {
      "s1DesktopEnabled": true,
      "networksEnabled": true
    }
  }
}

````