### Find a RecordType Id without SOQL

### Create a Map collection from a SOQL query

```` java
Map<ID, Account> m = new Map<ID, Account>([SELECT Id, Name FROM Account LIMIT 10]);
````

### Getting debug logs for guest users Spring '19 and after

[Spring 19 Release Notes](https://releasenotes.docs.salesforce.com/en-us/winter17/release-notes/code_add_users_debug_log.htm)