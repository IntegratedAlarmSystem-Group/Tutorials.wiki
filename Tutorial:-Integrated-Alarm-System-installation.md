# Introduction

This tutorial shows how to install the integrated alarm system in a linux box starting from a fresh Fedora Core 42.

It is based on the [latest IAS release](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.4.2) at the time of writing.

# Prerequisite

[Kafka](https://kafka.apache.org/documentation/) must already be installed, configured and running.
The URL to the kafka server must be known.
For this tutorial we assume that kafka is running in the local host at port 9092 and binaries are in /opt/kafka.

java must be installed.

# IAS root

Download and install the IAS root downloaded from the IAS release page.
We usually install the IAS in /opt but, for this tutorial, we install it in the user home:

```
~> tar cvf IasRoot-v13.1.4.2.tgz
~> ls IasRoot/
bin  config  lib  LICENSE.md  logs  README.md  RELEASE.txt  tmp
```

# Environment

In the home, create a folder named `IasCdb` to store the files of the IAS configuration database:
```
~> mkdir IasCdb
```

To setup the environment we write a shall script `~/.bashrc.d/ias.sh` that groups everything is needed to run the IAS:
```
export IAS_ROOT=~/IasRoot
export IAS_CDB=~/IasCdb
export KAFKA_HOME=/opt/kafka
. ~/IasRoot/bin/ias-bash-profile
export PATH=$PATH:$IAS_ROOT/bin:$KAFKA_HOME/bin
```

KAFKA_HOME environment variable is not required, as well as a local installation of kafka. 
But it can be useful to have it especially while debugging the system.

`ias-bash-profile` sets up other IAS environment variables to a default value:
```
~> env|grep IAS
IAS_TMP_FOLDER=/home/acaproni/IasRoot/tmp
IAS_LOGS_FOLDER=/home/acaproni/IasRoot/logs
IAS_CDB=/home/acaproni/IasCdb
IAS_CONFIG_FOLDER=/home/acaproni/IasRoot/config
IAS_ROOT=/home/acaproni/IasRoot
```

:exclamation: Installing IAS from the tar file works if the version of python installed in the server matches with the one in the tar-file. For example FC42 ships python 3.13 with FC 40 (the ones used the build the tar) has v3.12. In that case you have to rename the folder `IasRoot/lib/pythonx.yy` to match the version of python of the server
# Additional requirements

There are other packages that are not installed by default in the operating system.
* `sudo dnf install  python3-confluent-kafka.x86_64`
* [jep](https://github.com/ninia/jep) must be installed if you plan to write transfer functions in python (other packages might be required like java jdk, python3-devel development-tools)


