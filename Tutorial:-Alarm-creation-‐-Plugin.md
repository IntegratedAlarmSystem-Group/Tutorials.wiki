# Introduction

The plugin reads a floating point number from a text file and sends it to the IAS.
To send a new value to the alarm system, the user must write a new value in the file.

The plugin uses the IAS API to interface with the IAS.
Links to the API are available at the bottom of the [IAS wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki).

IAS allows to write plugins in Java and python.
This tutorial shows the writing of a simple java plugin.

# What a IAS plugin is

A Plugin is a java program that gets values from the monitored system and sends those values to the IAS.
The plugin must know how to interface to the remote system for example through an API, reading logs or files.
Connection with the IAS will be done through the API provided by the IAS.
The jar files of the IAS are in `$INTROOT/lib` and `$IAS_ROOT/lib/ExtLibs/`.

The java plugin ultimately sends the values to the alarm system by sending them to a kafka topic called `PluginsKTopic`.

# FilePlugin

The source code of this tutorial is in [FilePlugin](https://github.com/IntegratedAlarmSystem-Group/Tutorials/tree/main/FilePlugin)'.

The FilePlugin reads has a periodic task to read the value of the temperature from the `temperature.txt` file and send that value to the alarm system.

To build and run this plugin:
```
> cd FilePlugin
> gradle build
> src/main/bin/filePlugin.sh config/FilePlugin.json temperature.txt
```

# Configuration

There are different ways to initialize a IAS Plugin, one possibility is to define a json configuration file and let the Plugin do all the magic automatically.
The configuration of the plugin is in [config/FilePlugin.json](https://github.com/IntegratedAlarmSystem-Group/Tutorials/blob/main/FilePlugin/config/FilePlugin.json):
```
{ 
  "id":"TutorialFilePlugin",
  "monitoredSystemId":"Fridge",
  "sinkServer":"localhost",
  "sinkPort":"9092",
  "props": [],
  "values":[
    {"id":"InnerTemperature",
    "refreshTime":"5000",
    "filter":"",
    "filterOptions":""}]
}

```

| Property          | Value |
| ----------------- | ------------- |
| id                | The identifier of the plugin process |
| monitoredSystemId | the identified of the monitored system whose values the plugin sends to the IAS |
| sinkServer        | The IP or hostname of the kafka instance |
| sinkPort          | The port of the kafka instance |
| props             | A list of additional properties, not used in this tutorial |
| value             | A list of values that the plugin sends to the IAS; in this tutorial only a temperature |


`value` contains one item for each value sent to the IAS.
It describes how the plugins shall behave for each value


| Property          | Value |
| ----------------- | ------------- |
| id | The identifier of the value; the code shall submit samples with the same name to the plugin |
| refreshValue | The period (msecs) to send values to the IAS |
| filter| A filter to apply before sending values to the IAS for example average or downsampling, not needed in the tutorial |
| filterOptions | The options for the filter, if any |

# Plugin source code

Only one java source file is needed for this simple plugin.
The [FilePlugin.java](https://github.com/IntegratedAlarmSystem-Group/Tutorials/blob/main/FilePlugin/src/main/java/org/eso/ias/tutorial/fileplugin/FilePlugin.java) extends the [Plugin](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Plugin/src/main/java/org/eso/ias/plugin/Plugin.java) class of the IAS:
```
public class FilePlugin extends Plugin {
```

The main function reads the configuration, instantiate the plugin and run it:

```
1  public static void main(String[] args) throws Exception {
     ...
2     PluginFileConfig config = null;
3     try {
4       File file = new File(args[0]);
5       PluginConfigFileReader jsonFileReader = new PluginConfigFileReader(file);
6       config = jsonFileReader.getPluginConfig().get(1,TimeUnit.MINUTES);
7     } catch (Throwable t) {
8       ...
9     }
10
11    FilePlugin plugin = new FilePlugin(config, args[1]);
12    plugin.start();
13    plugin.startReading(3);
14 }
```

The [PluginConfigReader](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Plugin/src/main/java/org/eso/ias/plugin/config/PluginConfigFileReader.java) is instantiated with the path of the file of the configuration (5) passed as first parameter in the command line..
The constructor does not read the configuration: it is red by the `getPluginConfig()` in (6).

The `FilePlugin`is built in (11) passing the configuration and the path of the file of temperature passed as second parameter in the command line.

Line (12) starts the plugin: it begins getting samples, applying filters and sending data to the IAS.

Line (13) starts the reading of the temperature from the file to send to the plugin for sending to the IAS.

```
1 public void startReading(long intervalSeconds) {
2       Runnable task = () -> {
3           try (BufferedReader reader = new BufferedReader(new FileReader(filePath))) {
4               String firstLine = reader.readLine();
5               if (firstLine!=null) {
6                 logger.info("Temperature from file: {}",firstLine);
7                 Float temperature=null;
8                 try {
9                   temperature = Float.valueOf(firstLine.trim());
10                } catch (NumberFormatException nfe) {
11                  logger.error("Cannot convert {} to float", firstLine);
12                  return;
13                }
14                Sample s = new Sample(temperature, System.currentTimeMillis());
15                 try {
16                   updateMonitorPointValue(valueId, temperature);
17                  logger.info("Sample with ID {} and value {} sent to the Plugin", valueId, temperature);
18                } catch (PluginException e) {
19                  logger.error("Error sending value {} with id {} to plugin", temperature, valueId, e);
20                  e.printStackTrace();
21                }
22              }              
23          } catch (IOException e) {
24              logger.error("Error {} reading temperature from file {}" + e.getMessage(), filePath);
25          }
26      };
27
28      scheduler.scheduleAtFixedRate(task, 0, intervalSeconds, TimeUnit.SECONDS);
29  }
```

`startReading` periodically (28) reads the temperature from the file executing the `task` function (2).

The temperature is packed in a [Sample](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Plugin/src/main/java/org/eso/ias/plugin/Sample.java) (14) together with the actual timestamp.
Normally the `Sample` get the timestamp when the value has been read as given from the monitored system,
To keep the editing of the file of the temperature easy for the user, in this tutorial we did not require to have the timestamp in the file of temperature.

In (16) `startReading` sends the sample to the plugin that, in turn sends it to the alarm system.

# Check if the plugin is sending data to the IAS

If everything is working, the `FilePlugin` sends data to the kafka plugin named `PluginsKTopic` at the rate specified by the `refreshTime` attribute of the configuration of the temperature that in our example has been set to 5000 milliseconds.

To check what is published in the topic you can use a kafka command or the `iasLogDumper` command.

`iasLogDumper` is a useful helper to check the messages in all the kafka topic used by the IAS.
Issue the following command to command to get and print messages for each value published by the plugins:
```
> iasLogDumper -b plugin
```

After awhile you should see strings like the following that repeat about 5 seconds:
```
{"sampleTime":"2025-10-10T12:32:15.924","filteredTime":"2025-10-10T12:32:15.930","value":"5.0","id":"InnerTemperature","operationalMode":"UNKNOWN","validity":"RELIABLE","pluginID":"TutorialFilePlugin","monitoredSystemID":"Fridge","producedByPluginTime":"2025-10-10T12:32:15.987","publishTime":"2025-10-10T12:32:15.987"}
```

The json string shows the id and the value of the command, the name of the monitored system and its operational mode set to UNKNOWN by default (it can be changed by calling a function of the plugin and must be set accordingly to the state of the system).
The validity shows if the value has been retrieved by the system fast enough.
There are also a set of timestamps that allow to check how fast the value passed through the different parts of the system.
***
⬅️ Prev: [Alarm creation tutorial](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation)

➡️ Next: [CDB](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-CDB)