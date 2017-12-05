If SharpBatch is registered on Startup class and url start with "/Batch/" string, the framework inspect the url to find command data.

The url template is :

http[s]://ServerName:ServerPort/Batch/[Command][/BatchName/BatchActionName][?Param1=XXX&Param2=XXX]

The [command] is the command who SharpBatch will do execute, it could be countain

* Exec
* Status

Command details are explained on [this](Send-Command-ToBatch) page.

There is only one way to send command to SharpBatch is to send an HTTP request to the specified url. For each request there are a response who specify the result of execution, if Batch method is Asyn the response is Started without response.