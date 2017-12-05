On SharpBatch, developper can cofigure serialization system to use on response step. Default configuration for serialization is Json, but you can choice between :

*  SharpBatch.Serialization.Json
*  SharpBatch.Serialization.Xml
*  SharpBatch.Serialization.DataContract

If you need other serialization system not implemented you can define your custom serializer. SharpBatch define an abstraction layer who you cam implement and register on IoC on application start up, you can find documentation on [this](Custom-Serialization) page.