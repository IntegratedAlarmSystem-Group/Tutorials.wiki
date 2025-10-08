# Introduction

This tutorial shows how to install the integrated alarm system in a linux box starting from a fresh Fedora Core 42 42

It is based on the [latest IAS release](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.4.2) at the time of writing.

# Prerequisite

[Kafka](https://kafka.apache.org/documentation/) must already be installed, configured and running.
The URL to the kafka server must be known.
For this tutorial we assume that kafka is running in the local host at port 9092.

If you run the test in fedora core, you can install Kafka from the rpm provided by the IAS.
