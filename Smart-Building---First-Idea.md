# Principle idea
The principle idea is to divide the architecture of the project in 3 infrastructure:
•	End devices
•	Edge devices
•	Cloud

![Project Draw](https://github.com/CompEngIoT-UnicalStudentsOrg/SB-Documentation/blob/main/IoT%20Project%20draw.png)

## End devices
The End devices in our system are represented by a set of Arduino (and/ or maybe some ESP32) divided one of each room of our house.
Our goal is to have at least one working arduino for each person of the project.

The arduino purpose is divided in 3 phase:
1. Detect, every X time (through a sensor), humidity and temperature.
2. After some other Y time, that can be random, we simulate that the arduino fail the sensing, and send instead an error message.
3. Actuate (we got some ideas to propose).

## Edge devices
In our Smart Building project the Edge Devices are represented by a set of Raspberry.
Our goal is to have at least one working Raspberry Pi for each person of the project (or at least something that can virtualize it).

On the raspberry, will be deployed the **Tensor flow script** and a **Nodered ** app which have multiple tasks:
1. Acquire data from Arduino
2. Pre-process the data (at least to know if sensor failed or if it is a real good value)
2b. Ask Tensor flow to predict a value (in case of failure)
3. Some decision making
4. Forward the data to the Cloud

## Cloud

## Connection: _End devices >> << Edge devices_

## Connection: _Edge devices >> << Cloud_

