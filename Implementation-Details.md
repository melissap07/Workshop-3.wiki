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

FOTOS ACA


