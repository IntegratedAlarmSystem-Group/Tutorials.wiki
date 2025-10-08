# Introduction

This tutorial shows how to generate one alarm starting from a fresh installation of the IAS.

It describes all the steps from a newly created home folder till the moment the alarm system generates the alarm.

All the source codes and configuration scripts developed along this tutorial can be find in the [tutorials repository](https://github.com/IntegratedAlarmSystem-Group/Tutorials) under `AlarmCreationTutorial` folder.

# Prerequisite

Kafka must already be installed, configured and running.
The URL to the kafka server must be known.
For this tutorial we assume that kafka is running in the same server at port 9092.

The Integrated Alarm System must be installed in the linux box. 
We assume that it has been installed from the tar file downloaded from a IAS release and unpacked in `/opt/`.
Read [[Tutorial: Integrated Alarm System installation]] if you need more information on that topic. 

# Descritpion

In this tutorial all the processes, including the kafka server will be run in the same linux.