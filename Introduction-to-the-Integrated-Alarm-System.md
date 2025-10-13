# Introduction

This wiki page give an overview of the Integrated Alarm system.
It describes the flow of the data and the main tools of the IAS.

The Integrated Alarm System is a distributed software system that gets values from a monitored software system and generates alarms to show to the users, usually the operators of the system.
During an abnormal situation, a monitored software system triggers the generation of a burst of alarms: the main goal of the alarm system is to show the the alarms that pertain to the root cause of a problem hiding the alarms that are a consequence of the main failure.
Hiding non relevant alarms helps solving the problem in a shortest time avoiding that the operators of the system get distracted by useless information.

Examples of monitored systems are the plants, astronomical observatories.
The alarm system ingests the values produced by the monitored system and, in case of failures, produces one or more alarms applying a set of rules, its knowledge base.
The alarms are finally presented to the operators in such a way that they can quickly identify the main cause of the failure and start the action to fix it.

The alarm is a communication to the user  of a problem in the monitored system that requires an immediate intervention. 
If a problem does not require an intervention, no alarm shall be displayed to the user


***
