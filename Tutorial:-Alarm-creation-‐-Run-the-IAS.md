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

To check if the converter is working, verify that it writes in the core topic one IASIO for each value sent by the plugin:
```
> iasLogDumper -b core
```

The output should show messages (dump of IASIOs) like this:
```
{ "value":"5.0",
  "readFromMonSysTStamp":"____-__-__T__:__:__.___",
  "productionTStamp":"____-__-__T__:__:__.___",
  "sentToConverterTStamp":"____-__-__T__:__:__.___",
  "receivedFromPluginTStamp":"____-__-__T__:__:__.___",
  "convertedProductionTStamp":"____-__-__T__:__:__.___",
  "sentToBsdbTStamp":"____-__-__T__:__:__.___",
  "mode":"UNKNOWN",
  "iasValidity":"RELIABLE",
  "fullRunningId":"(Fridge:MONITORED_SOFTWARE_SYSTEM)@(TutorialFilePlugin:PLUGIN)@(ConverterID:CONVERTER)@(InnerTemperature:IASIO)",
  "valueType":"DOUBLE"}
```

As you can see the IASIOs are much more complex than the values sent by the plugin.
What is important at this stage is to recognize the value and the type of the IASIO.
The IASIO also contains a complex version of the identifier where it is possible to identify not only the data point but also the monitored system from where the temperature has been taken, the plugin that read the value, the converter who transformed the data and, only at the end, the identifier of the temperature.

## Supervisor

Now that the IASIO is in the core topic, the alarm system can process it and produce the alarm according to the configuration in the CDB.

Below a conceptual schema of thee functioning of the Supervisor:
1. takes that IASIOs that must be processed (by its DASUs and ASCEs)
1. gets the processing rules from the CDB and generates the output (that is an ALARM IASIO in this case)
1. pushes the IASIO it produces to the core topic (because it is an IASIO)

<img width="234" height="192" alt="Supervisor" src="https://github.com/user-attachments/assets/9c6d1ea2-5daf-49ee-bd7c-d19764f08f0b" />

Note that the Supervisor does not produce any output until it gets all the inputs it needs: only once it gets all the inputs it produces the output.
From the moment it produces the first output, the Supervisor pushes the output in the core topic on change and periodically _even if the input is not received anymore_.
That behavior can be checked by killing the plugin or the supervisor: the temperature is not push anymore in the core topic but the supervisor continues pushing the output.
To signal that the output provided by the Supervisor might not reflect the status of the monitored system (the temperature could have changed by the plugin is not sending the new value), the Supervisor marks that output with UNRELIABLE **validity**. 
IF the plugin is restarted, the output of the Supervisor becomes RELIABLE again.

At this point we can start the Supervisor:
```
> iasSupervisor TutorialSupervisor -j <CdbParentFolder>
```

And check, in the core topic, if it publishes the alarm:
```
> iasLogDumper -b core
...
{ "value":"CLEAR_ACK:MEDIUM",
  "productionTStamp":"2025-10-22T08:55:36.962",
  "sentToBsdbTStamp":"2025-10-22T08:55:37.5",
  "depsFullRunningIds":["(Fridge:MONITORED_SOFTWARE_SYSTEM)@(TutorialFilePlugin:PLUGIN)@(ConverterID:CONVERTER)@(InnerTemperature:IASIO)"],
  "props":{"actualValue":"5.0"},
  "mode":"UNKNOWN",
  "iasValidity":"RELIABLE",
  "fullRunningId":"(TutorialSupervisor:SUPERVISOR)@(TemperatureDasu:DASU)@(TemperatureAsce:ASCE)@(HighTempAlarm:IASIO)","valueType":"ALARM"}
```

Note that both the converter and the supervisor pushes IASIOs in the core core topic.
The picture below shows the IAS tools involved in the creation of the alarm and the data flow from the file to the alarm.

<img width="711" height="196" alt="AllTogether" src="https://github.com/user-attachments/assets/45f5ce58-f5b6-4d74-be6a-4fa0879a53b1" />

### Inside the Supervisor

As we saw in the CDB configuration, the Supervisor instantiates DASUs that, in turn instantiate ASCEs.

The purpose of the Supervisor is to run several DASUs in the same process otherwise the IAS needs a process for each alarm it generates that in operation means to spawn too many processes.
This tutorial actually shows that it is still possible to have one process to generate one single IASIOs but the Supervisor is more powerful.

Each DASU must instantiate at least one ASCE, as it is the case in tis tutorial.
Normally the DASUs have an arbitrary number of interconnected ASCEs: each ASCE takes, as inputs, the IASIOs from the supervisor and also the output of other ASCEs allowing composition.
At start time, the DASU builds the topology of the ASCEs from the CDB then, at run time, it uses that topology to move the inputs to the ASCEs until the last ASCE generates the output.

The picture below shows the Supervisor we built in this tutorial:

<img width="660" height="241" alt="SupDasuAsce" src="https://github.com/user-attachments/assets/d02637bc-a3df-4b02-a57d-7e7a004c8c39" />

The Supervisor reads the temperature from the BSDB (1) then it forwards the input to the DASU (2). 
The DASU forwards the input to the ASCE (3) that produces the output that is finally pushed in the BSDB (4).

This is the simplest scenario but already tells something:
* Supervisors and DASUs do not make any computation
* Supervisors and DASUs move the inputs according to the configuration
* the ASCEs are the computational, reusable, units
* the output of the DADU is produced by the last ASCE
* the acyclic topology of the ASCEs into a DASU comes from the configuration and it is built at startup buy the DASU

The `iasCdbChecker` checks the topology of the ASCEs and reports if there are cycles. 


***

⬅️ Prev: [CDB](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-CDB)

➡️ Next: [Alarm GUI](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-Alarm-table-GUI)