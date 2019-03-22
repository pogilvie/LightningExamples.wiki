### GROUP BY

``` sql
SELECT LeadSource, COUNT(Name)
FROM Lead
GROUP BY LeadSource
````