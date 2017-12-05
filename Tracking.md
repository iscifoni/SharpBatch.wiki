SharpBatch have a tracking system to track batch activity.

SharpBatch can use 2 Tracking system

* [Tracking Memory](Tracking-Memory)
* [Tracking DB](Tracking-Db)

If anyone is configured SharpBatch use default config as Tracking Memory.

SharpBatch implement this tracking information

| Field Name | Description |
| --- | --- |
| BatchName | the name of batch executed |
| SessionId | The id used to identify the single batch execution|
| StartDate | Date Time who Batch start |
| EndDate | DateTime who Batch end |
| MachineName | The name who execute the batch |
| Pings | Date Time of a received Ping |
| State | Date of batch execution |
| Messages| Custom messages logged from Batch |
| Exceptions | Exception throw by Batch execution | 

## BatchName
Identify the name of a tracked batch. This is the name of a class marked as a Batch

## SessionId
Each Batch execution is identified by a GUID. SessionId is an Id to use for all Batch command

## StartDate EndDate
This is the stard and the end of batch execution. If a EndDate is null the batch could be on Running state.

## MachineName
The name of a machine who execute this session of a batch

## Pings
The list of a DateTime ho identify the Date time of areceived Pings

 ## State
 The state of a Batch execution.

 ## Messages
The list of a messages who Batch can be trace. 
Tracking a message is a feature who SharpBatch use to tracking message into tracking system. BatchClass could be write eny information, it will be write into Session Tracking area. At the end of execution you can read it on a Tracking.Web site.

 ## Exceptions
 The exception logged when Batch throw exception.