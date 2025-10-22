# The alarm table GUI

The IAS ships a GUI to see the alarms with basic functionalities.

To run the GUI:
```
> iasAlarmGui
````

At start the GUI is not connected to the BSDB: choose `File -> Connect` from the menu bar.
It shows the following dialog:

<img width="315" height="215" alt="image" src="https://github.com/user-attachments/assets/28c99404-82a3-4050-b8db-dd7757011382" />

To connect, insert the connection URL for the BSDB or fetch the URL from the button.

Once connected the alarms read from the BSDB are shown in a table whose color depends if the alarm is clear (green) or set (dpends on the priority):

<img width="787" height="525" alt="image" src="https://github.com/user-attachments/assets/90f4b81e-fa43-4009-b0c8-5dc4fef0fd3e" />


***

⬅️ Prev: [Run IAS](https://github.com/IntegratedAlarmSystem-Group/Tutorials/wiki/Tutorial:-Alarm-creation-%E2%80%90-Run-the-IAS)