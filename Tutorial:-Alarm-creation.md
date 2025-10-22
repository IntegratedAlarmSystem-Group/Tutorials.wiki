# Introduction

This tutorial shows how to generate one alarm starting from a fresh installation of the IAS.

It describes all the steps from a newly created home folder till the moment the alarm system generates the alarm.

All the source codes and configuration scripts developed along this tutorial can be find in the [tutorials repository](https://github.com/IntegratedAlarmSystem-Group/Tutorials) under `AlarmCreationTutorial` folder.

In this tutorial all the processes, including the kafka server will be run in the same linux box.

# Prerequisite

Kafka must already be installed, configured and running.
The URL to the kafka server must be known.
For this tutorial we assume that kafka is running in the same server at port 9092.

The Integrated Alarm System must be installed in the linux box. 
We assume that it has been installed from the tar file downloaded from a IAS release and unpacked in `/opt/`.
Read [[Tutorial: Integrated Alarm System installation]] if you need more information on that topic. 

# Description

We suppose to have an intelligent sensor that reads the temperature inside a fridge and periodically writes that temperature in a file. We want the alarm system to raise an alarm when the temperature gets greater than 10 degrees and clears the alarm when the temperature drops below 10 degrees.

The input of the alarm system is the value of the sensor written in the file. 
The plugins are the IAS tools that get values from a monitored system and send them to the IAS. 
Our plugin reads the temperature from the file and sends it to the IAS.

The IAS gets the temperature provided by the plugin and generates the alarm that will be clear or set depending on the value of the temperature.

While the plugin requires some coding, the generation of the alarm out of the value of the temperature can be achieved by configuration and deployment.

To see if the alarm system is working, the user changes the value in the file and read the value of the alarm.

# Steps of the tutorial

The tutorial goes through the following steps
* [Plugin](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-Plugin): write and run the plugin
* [IAS CDB](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-CDB) configuration
* [Run the IAS](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-Run-the-IAS): runs all the IAS tools required to generate alarms
* [The GUI](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-Alarm-table-GUI) to get alarms

***

Next: [Plugin](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-Plugin) ➡️