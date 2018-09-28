_This is based upon a Authority configuration is loaded into $Config_

On how to do this, please take a look at the Authority configuration page

_The module is allready installed and importet, if not you can do the following_
```
Install-Module -Name d365fo.integrations
Import-Module d365fo.integrations
```

Before there is something to Export, D365FO needs to generate something first

Lets export some users

1. Create a Export job, goto  Modules > System Administration > Data Management > Export

ex:
[[images/UserExport.png]]
2. Create a Recurring Data Job

ex:
[[images/UserExportRecurring.png]]


