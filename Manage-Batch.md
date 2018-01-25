If SharpBatch is registered on Startup class and url starts with "/Batch/" string, the framework inspects the url to find command data.

The url template is :

http[s]://ServerName:ServerPort/Batch/[Command][/BatchName/BatchActionName][?Param1=XXX&Param2=XXX]

The [command] is the command who SharpBatch will execute, it could contain

* Exec
* Status

Command details are explained on [this](Send-Command-ToBatch) page.

There only way to send command to SharpBatch is to send an HTTP request to the specified url. For each request there is a response that contains the result of execution, if Batch method is defined as Async the response will contain only the SessionId identifier.