# Introduction

With the plugin that gets the temperature and the IAS configured to generate the alarm, it is time to run the IAS and test if it is working.

This section of the tutorial shows what IAS tools shall be run, what they do and how to check if they are working as expected.
It also shows how data is manipulated and moves between the tools and kafka topic.

The first step, i.e. from the source of data of the monitored system (the file in our example) to the back stage database (BSDB, kafka for instance) has been already proven to work in the Plugin section of this tutorial.
The temperature is in the BSDB: the IAS can pick it up from the BSDB and start processing it.

<img width="351" height="109" alt="DataFlow-Plugin" src="https://github.com/user-attachments/assets/d70db539-8246-4a66-b5a1-e85bb95c1cc1" />

## Converter

The data sent by the plugin needs to be manipulated before being processed by the IAS in fact,The plugin does not produce IASIOs but a slightly different data type that is easier to process.
That data type needs to be converted to a suitable data type for the IAS, a IASIO: as explained in the previous section of the tutorial the IAS only recognizes and processes IASIOs whose description has been given in the CDB.

The Converter is the only tool that does not require an entry in the CDB: it connects to the BSDB, reads the configuration of the IASIO and gets the data sent to the plugin topic and convert them to IASIO that finally writes in another kafka topic, the core.
This ensures that the data in the core topic are always well formed and cannot corrupt the processing of the data done by the other IAS tools.
