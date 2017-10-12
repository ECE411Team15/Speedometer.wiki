We tested the Hall Effect Sensor in lab. We added a non-inverting op amp with a gain of 69. The output of the sensor can be seen below in the capture.
![](https://raw.githubusercontent.com/ECE411Team15/Speedometer/master/Voltage%20Reading%20Hall%20Sensor.jpg)

The op amp is powered by -15v to +15v. When the magnet is not present the output is at -14v. When the magnet is present the output is at roughly -2v. For our design we need to find an op amp that can be powered by roughly 3v. We'd like our output to be 0v when the magnet is not present and a few volts when the magnet is present. Check the micro-controller's digital pins and see what it considers a "high". Our sensor needs to output a voltage level that the micro-controller will recognize as a "high".

We mounted the sensor on a skateboard truck with a small neodymium magnet. We found that the sensor only detects the magnet when it is directly in front of the sensor. 
Shown below are two images showing the left boundary and right boundary for detecting a "high".
![](https://raw.githubusercontent.com/ECE411Team15/Speedometer/master/sensor%20prototyping%20(3).jpg)
![](https://raw.githubusercontent.com/ECE411Team15/Speedometer/master/sensor%20prototyping%20(2).jpg)

Below is a photo of our prototyping setup,
![](https://raw.githubusercontent.com/ECE411Team15/Speedometer/master/sensor%20prototyping%20(4).jpg)

