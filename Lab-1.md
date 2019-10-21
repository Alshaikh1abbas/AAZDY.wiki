**Github:**
1. Github.com/AnthonyYos/IoT
2. github.com/aaackc
3. github.com/s0720bae
4. github.com/Alshaikh1abbas

**Video:**
(https://m.youtube.com/watch?v=zWbT75G9zaI)

**Introduction:**
The goal of lab1 was to combine everything we learned throughout module 1 into a single project; using all the sensors, creating an mit app that connects via Bluetooth, and transmitting the data to some platform.

**Approaches/ Methods:**
We started by redoing ICP 3 and ICP 2. Connected each sensor one at a time to ensure each worked, as well as connecting the LCD screen. Then using the MIT app from ICP 4, we changed and added additional buttons to work with a specific sensor that would be selected via Bluetooth.

**Workflow:**
* Connected each sensor and LCD one by one.
* Checked that each sensor works properly.
* Changed the MIT app to have additional buttons, each tied to a its own sensor.
* Created a flow that would show outputs in order on dashboard; However, we faced adafruit WiFi connection issue so we couldn’t transfer data to the dashboard.

**Circuit Diagrams:**
![](https://github.com/Alshaikh1abbas/AAZDY/blob/master/Lab%201/Documentation/lab1_%20circuit.jpg)


**Parameters:**

Refactored functions from previous ICPs, as well as added Bluetooth statements that would call a sensor. 
![](https://github.com/Alshaikh1abbas/AAZDY/blob/master/Lab%201/Documentation/Function%20refactor.png)
![](https://github.com/Alshaikh1abbas/AAZDY/blob/master/Lab%201/Documentation/Bluetooth%20actions.png)

Created buttons on MIT for Bluetooth connection. 
![](https://github.com/Alshaikh1abbas/AAZDY/blob/master/Lab%201/Documentation/MIT%20App.png)
Created a flow that would interact with the arduino and show the dashboard for output data.

**Evaluation & Discussion:**
Since we have all information and functions for all sensors from previous ICPs, LAB1 was so easy to start. Nevertheless, the most difficult part came from trying to figure out to do Adafruit and node MCU connection. Another difficulty we faced were the temperature sensor started giving NaN readings before we recorded the video and the barometer sensor not giving correct readings(only correctly working when the barometer.ino file was applied).This part took most of the time even though we have everything ready including the node red flow, so we just make the data shows on dashboard.

**Conclusion:**
Going through all module 1 ICPs for all required resources that are available for this lab makes most of the work easier; especially, having the functions for the sensors. We experienced how to get all sensors output in order in one screen instead of having individual data for only one or two sensors. Also, We how we can interact with an Arduino without solely using its IDE, using node red.