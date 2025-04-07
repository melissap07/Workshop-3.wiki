# Team Collaboration

## Team Collaboration  

### 1. Project Timeline & Roles 

### Roles  
| Member           | Primary Responsibilities                          |  
|------------------|----------------------------------------------------|  
| Melissa Pérez    | Research, OpenPLC, Wiki                           |  
| Juan José Cifuentes | CODESYS, Hardware Design, Technical Review       |  
 

Date | Activity | Roles & Contributions
-- | -- | --
Apr 20 | Initial meeting: Reviewed workshop requirements, divided tasks. | Joint planning
Apr 21-27 | Research (HMI concepts) + CODESYS logic/HMI development. | Melissa: Research-Juan José: Ladder logic & CODESYS HMI design
Apr 28-May 4 | Break | Paused work
May 3 | Purchased missing hardware (sensors, Arduino, wires). | Joint decision-making
May 4 | Designed physical prototype: Sketch of water tank, wire paths, and sensor placement. | Juan José: Sketch design-Melissa: Component list verification
May 5-6 | Hardware assembly & troubleshooting. | Both: Fixed wiring issues, tested sensorsMelissa: OpenPLC configuration
May 6 | Final testing, video recording, and documentation. | Both: Filmed demo/Melissa: Wiki draft-Juan José: Technical review


### 2. Challenges & Solutions
 
**1. Arduino Port Limitations**

Problem:

Needed 8 digital I/O ports for sensors/actuators, but our Arduino Uno only had 12 reliable digital pins.

Solution: Mapped 3 critical sensors (dip switch that emulates sensors) to analog pins A0-A1-A2 configured as digital.

***

**2. Damaged USB Cable**

Problem: Intermittent connectivity during programming caused upload failures.

Solution: Replaced cable USB B.

***

**3. Electrical Short Circuit**

Problem: Incorrect 12V relay wiring burned Arduino’s 5V regulator (smoke observed!).

Solution: Bought another Arduino, being a lot more careful with the connections.

***

**4. Intermittent Signals**

Problem: Floating inputs caused random actuator triggers (e.g., pump turning on unexpectedly).

Solution: Researched and added 10kΩ pull-down resistors to all digital inputs.

***


### 3. Individual Contributions 

**Juan José Cifuentes:**

* Designed CODESYS HMI and ladder logic.

* Prototyped physical layout and wiring.

* Reviewed/finalized technical documentation.

**Melissa Pérez:**

* Led research on HMI standards and sensor specifications.

* Configured OpenPLC hardware integration.

* Drafted 80% of wiki documentation.



### 5. Lessons Learned 
Planning: Allocate more time for hardware troubleshooting.

Documentation: Annotate photos during assembly.

Teamwork: Regular sync-ups prevented task duplication and eased all the process.

