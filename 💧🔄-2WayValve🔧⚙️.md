# 2WayValve Function 

<img width="694" height="549" alt="image" src="https://github.com/user-attachments/assets/a45f5054-ff4a-4ccd-94ad-0f71b07a0765" />



## Internal Navigation

[Project Background](#Comparelib_Section) :heavy_plus_sign:

[How Do the Functions Work  ](#Compare_Section) :heavy_plus_sign:

[Adding Functionality  ](#Evaluate_Section) :heavy_plus_sign:
***



# Project Background
<a name="Comparelib_Section"></a>


This standard function block generates control logic for a two-position actuated valve with:

Digital control
Digital feedback
Timed travel
Open/Close commands
Valve position feedback
Running mode management




---


Functional Overview
The block performs the following key operations:

Validates valve availability and operating mode (local, remote, auto, manual).

Manages open/close commands based on control mode and button inputs.

Controls solenoid activation and timers for valve movement (3 seconds for open/close).

Provides feedback on valve position (opening, closing, opened, closed).

Evaluates valve status and sets fault indicators if both open and closed limits are active.

Updates process visualization based on valve state and mode.

Supports latch output and remote manual/AFPC output.

---

🚨 **Alarm Structure** 🚨

The block supports three groups of alarms:


**System Faults**


Isolated communications fault
Battery fault



**Mechanical Faults**


Obstructed
Jammed
Tripped



**Process Faults**


Low flow
User-configurable alarms



**Additional fault detection includes:**


Failed-to-open/close timers
Position errors
Limit switch faults
General fault conditions

***

# Brief For Adding Functionality  :
 "when you get a chance can you please have a look at the 2way valve block (FB297) and the alarm block that goes with FB373. I’m looking to add functionality into the block whereby if a valve fails to open / or close the valve will attempt to retry the open or close, the number of retires needs to be adjustable. Do you want to try come up with a solution and then we can discuss it?" 




***

# How It Works ( Basic Version ) 

<a name="Compare_Section"></a>


<img width="766" height="482" alt="image" src="https://github.com/user-attachments/assets/f4028756-d880-456c-8836-a81e78d7a8e2" />


<img width="751" height="567" alt="image" src="https://github.com/user-attachments/assets/3e8b1bbf-7d58-4404-b452-6e60dbe115cb" />

***
# Potential Problems -

Some faceplates work in WinCC Advanced but not in WinCC Unified V19 because Unified uses a web-based runtime with different technologies (like HTML5 and JavaScript), and doesn't support certain legacy features such as VBScript, ActiveX controls, or older UI elements.


Compatibility issues often require redesigning faceplates using Unified’s native tools.
For this project a custom faceplate was used to visualise the valve. 

PLC / HMI Tags are used directly in the SCADA to Read and Write Values for the Control Valve. 


***


# Basic Example –

A Simple Version of the function was recreated and tested on a small scale project in WinCC unified to test how exactly it worked.

Looked through Old Teangue Project to see how it pieced together and attempted to rebuild on simple Project. 


<img width="752" height="386" alt="image" src="https://github.com/user-attachments/assets/6b938095-91a2-4491-806c-806c8b0ecb43" />


<img width="833" height="420" alt="image" src="https://github.com/user-attachments/assets/b302b69a-49ae-4e65-82a8-8cba8c8b0d12" />

<img width="1211" height="731" alt="image" src="https://github.com/user-attachments/assets/cf5e55ef-4e72-47cd-be4a-5c0db9dfe947" />

***



# Adding Functionality  

<a name="Evaluate_Section"></a>

## How Can We Add Desired Functionality ? 

We Need .....

•	Enable Retries on Failed to Open / Close
 
•	 Manual Select Number of Retries Allowed

If Valve Fails to Open or Close , Should reset its position to either fully closed or open before trying again. 


How Might this Be Achieved ? 

* Maybe Have A Trigger Value  ( ie, Number_Of_Retries ) 

* Current Number of Retries ( Current_Attempts ) 

* When FTC or FTO Increase Current_Attempts by One and Restart the FTC or FTO Timer. 

* Upon Successful Open or Close , Stop Timers and Reset Attempts . 

