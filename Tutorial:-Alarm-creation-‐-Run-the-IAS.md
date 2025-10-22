# Introduction

With the plugin that gets the temperature and the IAS configured to generate the alarm, it is time to run the IAS and test if it is working.

This section of the tutorial shows what IAS tools shall be run, what they do and how to check if they are working as expected.
It also shows how data is manipulated and moves between the tools and kafka topic.

The first step, i.e. from the source of data of the monitored system (the file in our example) to the back stage database (BSDB, kafka for instance) has been already proven to work in the Plugin section of this tutorial.
The temperature is in the BSDB: the IAS can pick it up from the BSDB and start processing it.

<img width="351" height="109" alt="DataFlow-Plugin" src="https://github.com/user-attachments/assets/d70db539-8246-4a66-b5a1-e85bb95c1cc1" />

## Converter

