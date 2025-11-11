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

This version was unsuccesful in working without the need for manually checking the values in each DB , so a second attempt was made to improve usability and to aid in my personal understanding , as this seems to be one of the more commonly required RSE blocks. 

***

After Initial Testing this version did not perform as it should have. A second attempt was made using the 2 Way Valve. 


<img width="1183" height="600" alt="image" src="https://github.com/user-attachments/assets/f5bf53be-31fb-4d03-a75d-49f628f54a3d" />


This version performed as expected and conditions were tested.... 



<img width="875" height="633" alt="image" src="https://github.com/user-attachments/assets/157fc793-9903-4429-8ac4-8895994e243c" />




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




***

# Timer Block Edit

<img width="445" height="271" alt="image" src="https://github.com/user-attachments/assets/c0bb0ea5-71b2-43a4-9414-c83608fa463d" />

Current timer doesnt have any reset functionality so the first step is to add networks to allow for reset on accumulated counter time. 


<img width="535" height="255" alt="image" src="https://github.com/user-attachments/assets/5f630a2e-0733-49fe-8b51-f2a2f77f8fb5" />

This now allows the user to reset the accumulated time from a Bool input. This will be important later as this will be triggered by logic for attempt checking. 

Can now Reset the Accumulated Value whilst the timer is mid run , lets us still use the timer_DN at the end. 


***

<img width="531" height="441" alt="image" src="https://github.com/user-attachments/assets/150f6b45-c914-4665-833b-a68f9d030895" />

<img width="1205" height="741" alt="image" src="https://github.com/user-attachments/assets/36b183d7-3163-4cf8-8d80-990738334a39" />


***

# Why Isnt This Suitable ? 

Editing the Standard SW Timer would mean that every other time the timer is called , now the inputs and outputs to the block would be changed so it might break existing blocks. 

Instead a different approach is needed. 

***

Now need conditions for the reset and a counter for retries. 

For Testing will set a deliberate block that I can toggle. ( simulate error in valve control ) 


***

## Changes to Networks ( First Pass )  

**Valve Alarm Changes**


<img width="941" height="463" alt="image" src="https://github.com/user-attachments/assets/cd9e3980-b749-429d-954f-a91e3d490467" />

<img width="939" height="175" alt="image" src="https://github.com/user-attachments/assets/87ec2f09-d891-4b63-a939-614754b0f441" />

<img width="1062" height="291" alt="image" src="https://github.com/user-attachments/assets/df07dbc2-f311-4236-a985-acb3ff050977" />




**2WayValve_WithSim Changes**

<img width="1038" height="164" alt="image" src="https://github.com/user-attachments/assets/6d071d5c-4af9-46ea-b98f-0e5beea7d859" />


<img width="1062" height="495" alt="image" src="https://github.com/user-attachments/assets/17eecf19-1213-490c-9211-db809737cba1" />





***

## Changes to Blocks 


**Valve Alarm Changes**

* Valve_Lockout Bool added , Triggers When Retries Match Retry Attempts. Remains On Until Global Reset . Triggers Also When both FTC/FTO Active



<img width="585" height="228" alt="image" src="https://github.com/user-attachments/assets/d251176f-8ba5-4f47-ab6d-a5760aa21bbe" />




* Added Retry_Enable , As a Toggle Bool ( For Testing ) 

<img width="167" height="226" alt="image" src="https://github.com/user-attachments/assets/6ab48338-7ad2-4578-8db6-bdb0b0235640" />





**2WayValve_WithSim Changes**

* Added the Opn and Cls CMD Bools to the Output of the block , This is so that i Can track when these Pulses are sent on the HMI. 


<img width="171" height="310" alt="image" src="https://github.com/user-attachments/assets/17092b87-34bd-4916-b181-c4eba6a4e55a" />




**Global_DB**

Tags Added for Control ( Outside of the Standard Blocks ) 

* Toggle_Enable
* Toggle_POS_Enable
* Toggle_Open
* Valve_Locked

<img width="202" height="180" alt="image" src="https://github.com/user-attachments/assets/15537887-8e17-4e18-8963-23c31768b816" />


***

<img width="1159" height="609" alt="image" src="https://github.com/user-attachments/assets/08fa02c4-ef47-41e1-9799-3ebf7ad7edf4" />




### What Works 

Build From the SW Standard Blocks , So Basic Functionality should still work as expected. 

Valve locked Triggers on correct Conditions ( FTC AND FTO . Or When Retries = Allowed Attempts ) 

Can Set Allowed Number of Retries / Can Enable and Disable Retries


***


### What Doesn't Work 

Retry Req Signals Are Buggy 

Current Retries should Reset when the toggle Open/Close is Swapped. 


Needs to Have Auto Added Feedback to Simplify Testing , Can then add a Toggle_Bit for Testing ( Acting like the valve has a fault that can be set and reset from the HMI ) 
***
