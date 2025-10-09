# Description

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

The source code of this tutorial is in the [repository](https://github.com/IntegratedAlarmSystem-Group/Tutorials/tree/main/FilePlugin)'.

The FilePlugin reads has a periodic task to read the value of the temperature and send that value to the alarm system.

The [FilePlugin.java](https://github.com/IntegratedAlarmSystem-Group/Tutorials/blob/main/FilePlugin/src/main/java/org/eso/ias/tutorial/fileplugin/FilePlugin.java) extends the [Plugin](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Plugin/src/main/java/org/eso/ias/plugin/Plugin.java) class of the IAS. 


