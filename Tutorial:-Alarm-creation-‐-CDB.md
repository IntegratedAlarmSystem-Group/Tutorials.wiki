# Introduction

The Configuration DataBase is the glue that puts all together.
It is composed of a set of json or yaml files to configure the general properties of the IAS and all of its components.

The path of the CDB must be set in the `$IAS_CDB` environment variable: it points to a folder that contains a subfolder named `CDB`: all the IAS configuration is contained in that subfolder.

When editing your CDB, we suggest to start from  an existing database and customize for your needs.
Examples of CDBs can be found in [Cdb](https://github.com/IntegratedAlarmSystem-Group/ias/tree/develop/Cdb/src/test) and in [CdbChecker](https://github.com/IntegratedAlarmSystem-Group/ias/tree/develop/CdbChecker/src/test/CDB)

This tutorial guides you through the definition of a yaml CDB.

The ias [ConfigurationDatabase wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/ConfigurationDatabase) contains further information about the IAS CDB.

The following is the structure of the CDB:
```
CDB
 | ias.yaml
 | ASCE
 | CLIENT
 | DASU
 | IASIO
 | PLUGIN
 | Supervisor
 | TEMPLATE
 | TF
```

# `ias.yaml`

`ias.yaml` is at the root of the IAS CDB and defines properties shared between all the tool of the alarm system:
- logLevel: the log level, can be overridden by each tool
- props: a set of properties, in the form `name, value`, allows to inject custom properties into the alarm system
- refreshRate: the rate at which the data point shall be refreshed i.e. sent to the IAS even if their values did not change
- validityThreshold: the threshold (in seconds) to invalidate the data points of the alarm system i.e. datapoints whose value is not refreshed before the threshold are marked as INVALID
- hbFrequency: the period (in seconds) at which each tool sends the heartbeat
- bsdbUrl: the URL of the back stage database i.e. kafka (localhost:9092 by default)
- smtp: the URL of the SMTP server to send email, in the form username:password@hostname (this will be changed as put a password in clear)

For this tutorial, we define a minimal `CDB/ias.yaml`:
```
---
logLevel: "INFO"
refreshRate: 5
validityThreshold: 10
hbFrequency: 5
bsdbUrl: "127.0.0.1:9092"
```

:bulb: To check if the CDB is correct use `iasCdbChecker -j <folder>` where folder is the parent directory of `CDB`. 
`iasCdbChecker` reads all the CDB and checks for its correctness.
It generates a rich set of logs that could be useful to browse but all the problems are logged as ERROR log messages to make it easy to recognize them.

## IASIO

IASIO contains one single file, `iasios.yaml`:
```
CDB
 | ias.yaml
 | ASCE
 | CLIENT
 | DASU
 | IASIO
   | iasios.yaml
 | PLUGIN
 | Supervisor
 | TEMPLATE
 | TF
```
