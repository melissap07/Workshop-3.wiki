# Implementation Details

## CODESYS Setup
- Software version used: V3.5 SP 20 Patch 5

### Logical analysis
Before we could implement our solution, a previous logical analysis had to happen. First, to know what input combination resulted in each of the given output states, we had to create a truth table made out of every single input sensor and output LED that was given to us in the problem description. Applying what was explicitely stated, and assuming every other possible case to be an error, we get the following truth table:

| B3 | B2 | B1 | H1 | H2 | H3 | H4 | H5 |
|----|----|----|----|----|----|----|----|
| 0  | 0  | 0  | 0  | 0  | 0  | 1  | 0  |
| 0  | 0  | 1  | 0  | 1  | 0  | 0  | 0  |
| 0  | 1  | 0  | 0  | 0  | 0  | 0  | 1  |
| 0  | 1  | 1  | 1  | 0  | 0  | 0  | 0  |
| 1  | 0  | 0  | 0  | 0  | 0  | 0  | 1  |
| 1  | 0  | 1  | 0  | 0  | 0  | 0  | 1  |
| 1  | 1  | 0  | 0  | 0  | 0  | 0  | 1  |
| 1  | 1  | 1  | 0  | 0  | 1  | 0  | 0  |

Where:
- **B1: ** Low sensor.
- **B2: ** Medium sensor.
- **B3: ** High sensor.
- **H1: ** Correct alarm.
- **H2: ** Low alarm.
- **H3: ** High alarm.
- **H4: ** Empty alarm.
- **H5: ** Error alarm.

As we can see, every case corresponds to only one input combination with H5 being the only exception. To find the best possible expression for this alarm, we used an online Karnaugh Map Calculator. By using it, and taking into account each of the 3 inputs, we found that the best possible expression was: 

H5 = (B2 * ¬B1) + (B3 * ¬B2)

Using logical operators, looks like this:

![image](https://github.com/user-attachments/assets/335f640b-7bf9-4ead-9c5e-5a49d8e9644a)

Conceptually, it makes sense, since all this expression is saying is that we should notify of an error if medium is sensing something and low is not, or if high is sensing something but medium isn't. Basically, since water can float, if we sense water at any point, every sensor lower than that point should also be sensing water. Knowing this, we can now begin to 

## OpenPLC Configuration

We maintained the same core control logic from our CODESYS design but adapted it for hardware implementation through OpenPLC. The key modification involved adding three analog inputs to accommodate our sensor requirements, since we exhausted the Arduino's digital pins.

The essential variables we configured in OpenPLC were:

IN_B1 (%IW0) - Tank Zone 1 level (Arduino A0)

IN_B2 (%IW1) - Tank Zone 2 level (Arduino A1)

IN_B3 (%IW2) - Tank Zone 3 level (Arduino A2)


| #  | Name         | Type  | Class | Location   | Description                        |
|----|--------------|-------|-------|------------|------------------------------------|
| 1  | `BTN_ON`     | Local | `BOOL`| `%IX0.0`    | Turn on system                     |
| 2  | `BTN_OFF`    | Local | `BOOL`| `%IX0.1`    | Turn off system                    |
| 3  | `UP`         | Local | `BOOL`| `%IX0.2`    | Water level goes up                |
| 4  | `DOWN`       | Local | `BOOL`| `%IX0.3`    | Water level goes down              |
| 5  | `B1`         | Local | `BOOL`|            | Sensor low is on                   |
| 6  | `B2`         | Local | `BOOL`|            | Sensor Medium is on                |
| 7  | `B3`         | Local | `BOOL`|            | Sensor High is on                  |
| 8  | `H1`         | Local | `BOOL`| `%QX0.0`    | Correct level                      |
| 9  | `H2`         | Local | `BOOL`| `%QX0.1`    | Low                                |
| 10 | `H3`         | Local | `BOOL`| `%QX0.2`    | Very High                          |
| 11 | `H4`         | Local | `BOOL`| `%QX0.3`    | Empty                              |
| 12 | `H5`         | Local | `BOOL`| `%QX0.4`    | Error                              |
| 13 | `IR_ON`      | Local | `BOOL`|            | Relay used for ON Latch            |
| 14 | `IR_HIGH`    | Local | `BOOL`|            | Relay Indicate High Level          |
| 15 | `IR_MEDIUM`  | Local | `BOOL`|            | Relay Indicate Medium Level        |
| 16 | `IR_LOW`     | Local | `BOOL`|            | Relay Indicate Low Level           |
| 17 | `LVL_1`      | Local | `BOOL`| `%QX0.5`    | Water is low                       |
| 18 | `LVL_2`      | Local | `BOOL`| `%QX0.6`    | Water is medium                    |
| 19 | `LVL_3`      | Local | `BOOL`| `%QX0.7`    | Water is high                      |
| 20 | `IN_B1`      | Local | `UINT`| `%IW0`      | Analog input for B1 state          |
| 21 | `IN_B2`      | Local | `UINT`| `%IW1`      | Analog input for B2 state          |
| 22 | `IN_B3`      | Local | `UINT`| `%IW2`      | Analog input for B3 state          |

To emulate three water level sensors (B1, B2, B3), we mapped analog inputs in OpenPLC:

| #  | Name | Type  | Class | Location | Description                          | Hardware Pin | 
|----|----------|--------|-----------|-----------------|--------------------------------------|--------------|
| 20 | `IN_B1`  | Local  | `UINT`    | `%IW0`          | Analog input for B1 state      | Arduino A0   | 
| 21 | `IN_B2`  | Local  | `UINT`    | `%IW1`          | Analog input for B1 state          | Arduino A1   | 
| 22 | `IN_B3`  | Local  | `UINT`    | `%IW2`          | Analog input for B3 state          | Arduino A2   | 


***

Below you will find the PDF for the ladder implemented in OpenPLC.
[LADDERWS3.pdf](https://github.com/user-attachments/files/19624524/LADDERWS3.pdf)

***


## Prototype Assembly  

### Materials  
- **Tank**: Corrugated cardboard, duct tape, box cutter.  
- **Electronics**: Arduino, protoboard, Dip Switch, LEDs, buttons.  

### Step-by-Step Build  
1. **Cutting the Tank**:  
   ![image](https://github.com/user-attachments/assets/84a26b93-45e2-474e-aa0f-67307ae65741) Sketch taken from internet, similar tgo the real one.
2. **Mounting Electronics**:  
   - Sensors glued at heights matching alarm thresholds.  
   - Protoboard secured inside the tank.

***

### Testing  
- **Issue**: Initial LED misalignment → repositioned.

- **Solution**: Used hot glue for permanent placement.
  
## Hardware components used in the project.

- **Sensors**: 
  - Dip Switch that simulates the status of the "sensors".
- **Actuators**:
  - LED indicators

- Photographs of physical setup

![Imagen de WhatsApp 2025-04-06 a las 20 13 33_5b1ca8d5](https://github.com/user-attachments/assets/d16c59d6-6609-4fac-825f-5a16df2b902b)

![Imagen de WhatsApp 2025-04-06 a las 20 13 33_27375802](https://github.com/user-attachments/assets/7aaa83c8-c349-485d-bc07-dfef1b408115)

![Imagen de WhatsApp 2025-04-06 a las 20 13 34_693a8188](https://github.com/user-attachments/assets/53e8c6fb-c088-4de0-b2ed-4a7e2337e942)