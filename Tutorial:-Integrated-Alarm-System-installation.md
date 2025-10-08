# Introduction

This tutorial shows how to install the integrated alarm system in a linux box starting from a fresh Fedora Core 42.

It is based on the [latest IAS release](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.4.2) at the time of writing.

# Prerequisite

[Kafka](https://kafka.apache.org/documentation/) must already be installed, configured and running.
The URL to the kafka server must be known.
For this tutorial we assume that kafka is running in the local host at port 9092 and binaries are in /opt/kafka.

# IAS root

Download and install the IAS Root from the IAS release page.
We usually install the IAS in /opt but for this tutorial we install the IAS in the user home:

```
~> tar cvf IasRoot-v13.1.4.2.tgz
~> ls IasRoot/
bin  config  lib  LICENSE.md  logs  README.md  RELEASE.txt  tmp
```

It creates a `IasRoot` folder that contains IAS binaries.




