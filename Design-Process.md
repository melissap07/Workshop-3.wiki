# Design Process

## Research and Planning
### - Explanation of HMI concepts
**Definition:**

A Human-Machine Interface (HMI) is a user interface or dashboard that connects a person to a machine, system, or device. In our project, it visualizes tank levels and alarms in CODESYS.


**Key Features:**

Visual Hierarchy: Critical tank levels are most colorful.

Alarm Management: Use of red/yellow/green on the HMI for a better visualization.

**- Research on tank monitoring systems**
Tank monitoring systems use telemetry equipment and sensors to automatically access, record, and transmit data from remote storage tanks, often using wireless hardware and cellular or satellite networks, providing real-time insights into fuel levels and other parameters. 

These systems utilize IoT devices and various connectivity options, such as Wi-Fi, LoRaWAN, NB-IoT, cellular, and radio networks, to transmit data to a central system or cloud-based platform. IoT sensors can be installed either inside or outside the tank. 



**Initial Design Considerations for Tank Monitoring HMI**

1. Functional Requirements
**Core Tasks:**

* Real-time tank level visualization.

* Alarm triggers for high/low levels.

* Manual override controls (start/stop button).

**Operational Scenarios:**

* Normal operation (levels 20-80%).

* Warning state (80-90%).

* Critical state (>90%).

## CODESYS Implementation
### HMI Design
- Screenshots of your HMI interface

1. HMI with the empty tank.

![image](https://github.com/user-attachments/assets/c2254014-8c6f-4068-b415-097188f824a6)

2. HMI with low level.

![image](https://github.com/user-attachments/assets/0e5103de-0cd3-4339-a8c8-b270823b6ac4)

3. HMI with medium level.

![image](https://github.com/user-attachments/assets/148e20d9-1e46-4e29-8eec-38da75574a34)

4. HMI with high level.

![image](https://github.com/user-attachments/assets/35184cb4-df09-489f-858c-0c2614bbe319)

- Description of interface elements (buttons, indicators, etc.)


### Logic Circuit Design
**- Ladder logic diagrams (exported from CODESYS)**

In this PDF is attached the ladder diagram:
[codesys-workshop3-ladder.pdf](https://github.com/user-attachments/files/19622098/codesys-workshop3-ladder.pdf)


**- Explanation of logic diagram:**

The first rung of the diagram contains a simple latch disposition, assuring the system stays on once the ON input has received a logical one. To stop this latch, a second OFF input, on a negative contact, has been added to stop the system when it's pressed. 

Using the ON relay powered by the previous rung, the following three rungs each power a different relay to indicate what level is being sensed by the system. For this purpose, every rung checks if the system is on, if the water level is at the level they are testing, and if the sensor that is supposed to check for it is powered on. If all three conditions are met, then a relay indicating that the corresponding level is being sensed will be powered on. With this system, we successfully simulate that, even if the water itself is at a certain level, we will only sense it if the corresponding sensor is working properly. This way, we can simulate the error state while not disrupting the simulation of the water level itself.

After that, in the following 5 rungs, we combine positive and negative contacts related to each of the previous sensed level variables. The combinations are the algebraic, boolean functions we found for every LED in the truth table section, and every rung powers a different LED light from H1 to H5. The only rung that is not the direct combination of all three relays is the fifth on, that has a parallel path to account for the OR case found previously.

Finally, the last 6 rungs control the water level. In the first three, after a rising edge is detected in the UP input, basic checks of the levels are performed to find out which level should rise next. In the next three, the same process is repeated after a rising edge is detected in the DOWN input, only the checks are a bit more complex since we need not only to check for which levels are up or down, but also if they are at the top. Note that rising edges are used to have only one update per click of the button.