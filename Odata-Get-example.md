_This is based upon the configuration file is loaded into a variable as a string called $Config_

_The module is allready installed and importet, if not you can do the following_
```
Install-Module -Name d365fo.integrations
Import-Module d365fo.integrations
```

1. Lets get the Data Entities

```
$dataEntity = Get-D365Rest -Configuration $Config -Entity 'data'
```


2. Lets convert the result into a json object

```
$dataEntityJson = convertfrom-json $dataentity
```


3. Lets find some something regarding workers and sort the result

```
$dataEntityJson.value | where-object name -like '*Worker*' |Sort-Object -Descending -Property name
```


Some of the entries returned :

|name|kind|url|
|----|----|---|
WorkerTrustedPositions|EntitySet|WorkerTrustedPositions
WorkerTaxRegions|EntitySet|WorkerTaxRegions
WorkerTaxCodeParameters|EntitySet|WorkerTaxCodeParameters
WorkerTasks|EntitySet|WorkerTasks
WorkerSummaries|EntitySet|WorkerSummaries
WorkerSkills|EntitySet|WorkerSkills
Workers|EntitySet|Workers

4. Lets find a worker, lets take 4711, and just convert him to json rightaway

```
$worker = Get-D365Rest -Configuration $Config -Entity "data/Workers?`$filter=PersonnelNumber eq '4711'" | ConvertFrom-Json`
```


1. Lets find his name, firstname and lastname

```
$worker.value | Select-Object -Property Name,FirstName,LastName
```


| Name | FirstName | LastName
|----|---------|--------
|D365 Integration|D365|Integration