# I/O Scheduling - Learning and Example


*** 

## Internal Navigation

[What is an I/O Schedule ?  ](#Comparelib_Section) :heavy_plus_sign:

[Why it Matters  ](#Compare_Section) :heavy_plus_sign:

[Structure of I/O Schedule  ](#Evaluate_Section) :heavy_plus_sign:

[Example I/O Schedule](#Evaluate2_Section) :heavy_plus_sign:

[Real World Example](#Evaluate3_Section) :heavy_plus_sign:
***





# What is an I/O Schedule ?
<a name="Comparelib_Section"></a>

An I/O Schedule (or I/O List) is a master document that lists every input and output signal connected to a PLC or DCS. It’s the backbone of automation projects because it ensures:

•	Every field device is accounted for.

•	PLC and SCADA systems have consistent tag names.

•	Commissioning and troubleshooting are easier.



Think of it as the map between the physical world and the control logic.




<img width="700" height="470" alt="image" src="https://github.com/user-attachments/assets/3b0ce73a-25c1-4892-bae4-0b10e9d17e1d" />









***



 Each Project Needs its Own IO Schedule , Listing all … 


 1.	Slots on Rack ( Comms module , Analogue Input etc…. ) 

 2.	PLC Device / Name ( Can be multiple PLC ) 

 3.	Device Name 

 4.	Types 

 5.	Count I/O ( DI,DO,AI,AO) 




<img width="750" height="240" alt="image" src="https://github.com/user-attachments/assets/48f55805-a388-4773-a2ec-fc24a15ccca5" />

***

# Why it Matters  

<a name="Compare_Section"></a>


## Design Phase 

Defines hardware requirements (number of I/O cards, wiring).

I/O Schedule determines how many Digital Inputs , Digital Outputs , Analogue Inputs and Analogue Outputs are needed. 




**Directly Has Impact on ….** 

•	PLC Selection 

•	Number of I/O Modules ( DI/DO Cards and AI/AO Cards ) 

•	Control Panel Layout and Wiring 



**Example:**

If your I/O list shows 120 digital inputs and 80 digital outputs, you’ll need enough DI/DO cards to handle that capacity. Without this, you risk under-sizing or over-sizing hardware.

Always group signals by process area (e.g., Pump Station, Tank Farm) to simplify wiring and reduce cable runs.



***

## Programming Phase 

Provides tag names for PLC and SCADA.

The I/O schedule is the source of truth for all tag names. 

**These tags:**

•	Are used in PLC logic (e.g., interlocks, sequences).


•	Are mirrored in SCADA/HMI screens for operator visibility.



**Why Consistency Matters**

If the tag in the PLC is MTR_P101_RunFB but SCADA uses Pump101_Run, operators and engineers will struggle during troubleshooting.



A motor start sequence might use:

_PB_P101_Start (Start Push Button)_

_MTR_P101_RunFB (Run Feedback)_

_MTR_P101_Trip (Trip Signal)_


***
## Testing and Commissioning Phase 


Used for loop checks and validation.

Each signal in the I/O schedule is tested from field device → PLC → SCADA.

The schedule acts as a checklist to confirm wiring, signal scaling, and logic.

Sometimes Tested using the Actual IO List created at the early stages of the project. 



**Example:**

For an analogue level transmitter:

* Verify 4–20 mA signal reaches PLC.

* Confirm PLC tag updates correctly.

* Check SCADA displays the correct value.



***
## Maintenance Phase 


Serves as a reference for future upgrades.

Years later, when adding new equipment or troubleshooting:

•	The I/O schedule tells you which PLC address maps to which device.

•	Helps identify spare I/O capacity for expansion.

For Example , If a plant adds a new pump, you can quickly see if there are spare DO points for the start command.

***

# Structure of I/O Schedule

<a name="Evaluate_Section"></a>


## Tag Name

•	Logical name used in PLC/SCADA.

•	Provides a unique identifier for each signal, ensuring consistency across all systems.

Examples:

LT_T101_Level → Level Transmitter on Tank T-101.

PB_P101_Start → Start Push Button for Pump P-101.

MTR_P101_RunFB → Motor Run Feedback for Pump P-10	


***

## Description

•	What the signal represents.

•	Helps engineers, technicians, and operators understand the function without decoding the tag name.

Examples: 

•	“Tank T-101 Level Measurement”

•	“Pump P-101 Start Push Button”

•	“Valve V-201 Open Command”


***

## Signal Type: 

•	DI, DO, AI, AO.

•	Determines how the signal is processed in the PLC and what hardware is required.



**Instrument Type**

Uses standardized short forms:

o	FIT – Flow Indicating Transmitter

o	TE – Temperature Element

o	LT – Level Transmitter

o	PSV – Pressure Safety Valve

A quick reference to the kind of instrument.


<html>
<body>
<!--StartFragment--><html contenteditable="false"><head></head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px">
<hr>
<h3 id="iosignaltypes"><strong>I/O Signal Types</strong></h3>

Type | Description | Typical Examples
-- | -- | --
Analog Input (AI) | Continuous signals representing process variables | Pressure Transmitter, Flow Transmitter
Analog Output (AO) | Continuous control output signals | Control Valve, Variable Speed Drive
Digital Input (DI) | On/Off signals received from the field | Limit Switch, Pressure Switch
Digital Output (DO) | On/Off control signals sent to field | Solenoid Valve, Motor Start Relay


<hr>
</body>
</html>


***

## PLC Address 


Memory location (e.g., %I0.0).

Links the physical wiring to the logical program.



**Examples (Siemens TIA Portal):**

•	%I0.0 → Digital Input 0.

•	%Q0.1 → Digital Output 1.

•	%IW64 → Analog Input word at address 64.



***




## Signal Range 


For analogue signals (e.g., 4–20 mA).

Ensures correct scaling in PLC and SCADA



**Examples:**

•	Analog Input: 4–20 mA for level transmitter.

•	Analog Output: 0–10 V for valve position.

•	Digital signals: N/A (On/Off only).


***




## Device Location 

Physical location or P&ID reference.

Helps technicians find the device during installation or troubleshooting.



**Examples:**

•	“Tank T-101”

•	“Pump Skid P-101”

•	“Control Panel CP-01”


***




## Remarks  

•	Notes like safety interlocks or calibration.

•	Additional notes about the signal.

•	Captures special conditions, safety interlocks, calibration requirements.


**Examples:**

•	“Safety critical – E-stop interlock”

•	“Calibrate annually”

•	“Interlocked with Pump P-101”



# Example I/O Schedule
<a name="Evaluate2_Section"></a>


<img width="829" height="390" alt="image" src="https://github.com/user-attachments/assets/4a20258c-7188-4df9-a036-6246d3887f77" />



**Why This Structure Matters**

**Consistency:** Ensures PLC, SCADA, and documentation match.

**Traceability:** Links physical devices to logical tags.

**Efficiency:** Speeds up commissioning and troubleshooting.

**Compliance:** Meets industry standards for documentation

***

# Real World Example - Carron Valley 

<a name="Evaluate3_Section"></a>



<img width="941" height="731" alt="image" src="https://github.com/user-attachments/assets/d387ff9c-3073-4e89-af90-9d67b00dd5c3" />



**Important Notes for I/O Schedule**


•	Segregate A and B Channels on Different Slots 

•	10-20% Spares Added 

•	Rack and Slot Number Double Check Before Complete 




***

<img width="1390" height="789" alt="image" src="https://github.com/user-attachments/assets/1a791017-79c0-4666-8dbe-5d8a6ddcf4f1" />