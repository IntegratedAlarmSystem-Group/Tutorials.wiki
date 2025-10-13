# Introduction

The Configuration DataBase is the glue that puts all together.
It is composed of a set of json or yaml files to configure the general properties of the IAS and all of its components.

The path of the CDB must be set in the `$IAS_CDB` environment variable: it points to a folder that contains a subfolder named `CDB`: all the IAS configuration is contained in that subfolder.

When editing your CDB, we suggest to start from  an existing database and customize for your needs.
Examples of CDBs can be found in [Cdb](https://github.com/IntegratedAlarmSystem-Group/ias/tree/develop/Cdb/src/test) and in [CdbChecker].(https://github.com/IntegratedAlarmSystem-Group/ias/tree/develop/CdbChecker/src/test/CDB)

This tutorial guides you through the definition of a yaml CDB.

The ias [ConfigurtionDatabase wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/ConfigurationDatabase) contains further information about the IAS CDB.

The following is the structure of the folders of the CDB:
```
CDB
 |-ias.yaml
 | ASCE
 | CLIENT
 | DASU
 | IASIO
 | PLUGIN
 | Supervisor
 | TEMPLATE
 | TF
```