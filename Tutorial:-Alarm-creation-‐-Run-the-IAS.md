# Introduction

With the plugin that gets the temperature and the IAS configured to generate the alarm, it is time to run the IAS and test if it is working.

This section of the tutorial shows what IAS tools shall be run, what they do and how to check if they are working as expected.
It also shows how data is manipulated and moves between the tools and kafka topic.

The first step, i.e. from the source of data of the monitored system (the file in our example) to the back stage database (BSDB, kafka for instance) has been already proven to work in the Plugin section of this tutorial.
The temperature is in the BSDB: the IAS can pick it up from the BSDB and start processing it.

<img width="351" height="109" alt="DataFlow-Plugin" src="https://github.com/user-attachments/assets/d70db539-8246-4a66-b5a1-e85bb95c1cc1" />

At this stage, run the plugin so that it repeatedly sends the temperature it reads from the file to the plugin topic.

## Converter

The data sent by the plugin needs to be manipulated before being processed by the IAS in fact, the plugin does not produce IASIOs but a slightly different data type that is easier to process.
That data type needs to be converted to a suitable data type for the IAS, a IASIO: as explained in the previous section of the tutorial the IAS only recognizes and processes IASIOs whose description has been given in the CDB.

The Converter is the only tool that does not require an entry in the CDB.
The converter:
1. gets a message a data from the plugin topic
1. check if that data is known to the CDB and build an IASIO out of it
1. writes the IASIO in another kafka topic, the core.

<img width="410" height="182" alt="Converter" src="https://github.com/user-attachments/assets/1afb867e-4dff-4342-b799-fe6d0076fc81" />

To run the converter issue:
```
> iasConverter ConverterID -j <CdbParentFolder>
```

The command line takes two parameters: the identifier of the converter and the path to the CDB (the parent folder of `CDB`)
We suggest to use unique identifiers for all the IAS tools.
