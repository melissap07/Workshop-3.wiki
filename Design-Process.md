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

**- Initial design considerations**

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
- Description of interface elements (buttons, indicators, etc.)
- Color scheme and layout rationale

### Logic Circuit Design
- Ladder logic diagrams (exported from CODESYS)
- Explanation of control logic
- State machine design (if applicable)