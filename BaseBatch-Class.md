To help developper SharpBatch is defined base class for a batch. The base class is named BaseBatch and define some usefull property and method to developp batch.

## Propery

|Propery name| Descrizione |
| --- | --- |
| BatchContext | ContextInvoker type who contain batch execution helper property |
| Request | HttpRequest type of request |
| Response | HttpResponse type of response |
| Parameters | Dictionary who contains batch parameters from url query string |
| SessionId | SessionId of Batch execution |
| ParentSessionId | SessionId of parent batch execution. This parameter have a value if the batch is started from another batch |
| Configuration | Dictionary who contain Batch configuration |

## Methods
There are some method to manage result to file or to tracking

### ToTracking methods

| Parameters | Description |
| --- | --- |
| ToTracking(string content) | Save into Messages field of TrackingModel the content string |
| ToTracking(object data) | Save into Messages field the serialization of data. It use serialization configured into startup class.|
| ToTracking(object data, IModelSerializer serializer) |  Save into Messages field the serialization of data. It specific serialization identified by serializer parameter|

### ToFile methods

| Parameters | Description |
| --- | --- |
| ToFile(object content, string fileName) | send to a file named fileName |
| ToFile(object content, string fileName, string fileExtention) | send to a file named fileName with extention fileExtention |
| ToFile(object content, string fileName, string fileExtention, string path) | send to a file named fileName with extention fileExtention in a path |
