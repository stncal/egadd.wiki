# Welcome to the egadd wiki!

## What is egadd?

Well, technically, egadd is a character in Mario. To be more specific, a professor, officially named [Professor Elvin Gadd](https://www.mariowiki.com/Professor_Elvin_Gadd).

![alt text](https://github.com/stncal/egadd/blob/master/assets/egadd-transparent.png)

This is a little different. Here, egadd is a project aimed at tracking all of the devices plugged into a computer's USB port. Just like how Professor E Gadd has several inventions to help him, our project has several scripts to achieve this goal.

# Technical details

## poltergust3000

![alt text](https://github.com/stncal/egadd/blob/master/assets/truepoltergust3000.png)

Professor E Gadd uses the poltergust 3000, which is just a glorified vacuum cleaner, to trap ghosts. Our poltergust3000 "traps," or tracks the devices that are plugged into the computers USB port by getting the serial ID, path to the location of the device, and type of device. 

## parascope.py

Historically used by our professor to detect paranormal signals, but we are using this program to monitor the subsystem "USB." This will use the [pyudev module](https://pyudev.readthedocs.io/en/latest/) to detect when something is inserted. 

## egadd.py

Our main program which will call the poltergust3000 script and optionally log devices into the /log folder.