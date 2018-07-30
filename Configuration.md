All cmdlets with integration with D365FO, needs some configuration.
This is done with a json file / string containing the json.

For getting the JSON format used, there is created two cmdlets

They returns a "empty" string with the JSON format.
1. Get-D365IntegrationTemplate
```
{
    "D365FO" : "https://usnconeboxax1aos.cloud.onebox.dynamics.com",
    "Authority" : "https://sts.windows.net/YourDomainName",
    "ClientId" : "ClientID from AppRegistration",
    "ClientSecret" : "Secret from AppRegistraon",
    "Action" : "GET OR POST",
    "Storage" : "Azure OR SMB",
    "AccountId" : "The storage Account used for Azure",
    "AccessToken" : "The access token for the storage account",
    "ContainerName" : "the container name to find the files or a container prefix for getting the files",
    "Jobs": [
        {"Job_Id" : "GUID from the recurring datajob","FilePath" : "FileNameSomething.zip"},
        {"Job_Id" : "GUID from the recurring datajob","FilePath" : "FileNameSomething.xls"}
    ]
}
```
2. Get-D365RestTemplate
```
{
    "D365FO" : "https://usnconeboxax1aos.cloud.onebox.dynamics.com",
    "Authority" : "https://sts.windows.net/YourDomain",
    "ClientId" : "ClientID from AppRegistration",
    "ClientSecret" : "Secret from AppRegistraon"
}
```
_The settings explained :_

* D365FO : The Url of the instance
* Authority: The Azure Active Directory where you created the ClientId
* ClientId : The ClientId from the App registration from Azure
* ClientSecret : The Secret that where created upon the App registration

Storing the configuration into a varible could look like this
```
$config = '{"D365FO":"https://usnconeboxax1aos.cloud.onebox.dynamics.com","Authority":"https://sts.windows.net/yourdomain","ClientId":"yourclientIdFromAzure",ClientSecret:"YourClientSecret"}'
```

