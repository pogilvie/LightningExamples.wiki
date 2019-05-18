### Find a RecordType Id without SOQL

### Create a Map collection from a SOQL query

```` java
Map<ID, Account> m = new Map<ID, Account>([SELECT Id, Name FROM Account LIMIT 10]);
````