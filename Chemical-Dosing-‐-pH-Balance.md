# Chemical Dosing - pH Balance and Control  


<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/326642dc-efc2-40ae-9577-a55afa1614cb" />










## Internal Navigation

[Chem Dosing Background](#Comparelib_Section) :heavy_plus_sign:

[How Do the Functions Work  ](#Compare_Section) :heavy_plus_sign:

[Simulation Programme  ](#Evaluate_Section) :heavy_plus_sign:
***



# Background
<a name="Comparelib_Section"></a>



In water & wastewater treatment, pH neutralisation protects downstream processes, enables compliant discharge, and reduces corrosion and scaling. In simple terms, a measured process variable (PV) (the pH of mixed liquor) is steered towards a setpoint (SP) (e.g., 7.00) by adding alkali (base) to raise pH or acid to lower it.


Real plants aren’t perfectly linear: buffering around neutrality, sensor lag, transport delay, and process noise all make tight control trickier. That’s why the control strategy must be robust, chemically efficient, and operator‑friendly.


# Purpose of Chemical Dosing   :


<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/944ae454-69fd-4fa8-a0ae-226fa06b94ce" />



**Safety & Compliance:**

* stay within discharge consent limits and protect assets.

**Process Stability:** 

* keep pH in a defined tolerance band (I use ±2% of SP).

**Chemical Efficiency:**

* minimise total acid/base use by avoiding “push‑pull” and overshoot.

**Operator Clarity:**

* clear status (pumps, alarms), trends, and simple mode selection.

**Tunable:**

* respond well across loads/flows, yet easy to adjust (auto‑tune + manual parameters).


***

# How It Works ( Basic Version ) 

<a name="Compare_Section"></a>



<img width="1469" height="280" alt="image" src="https://github.com/user-attachments/assets/d7a9d364-8b72-480b-b869-b84cb2709e9d" />




![alkali_dosing_annotated](https://github.com/user-attachments/assets/446ef45d-f5ee-48db-afb3-8bd4b4540ca5)









# Control Modes 


**Mode 1 – Flow‑based**

A fixed baseline dosing proportional to Flow (L/s). Simple, stable, predictable.

When to use Flow‑based (Mode 1): stable inflow chemistry, known setpoint, minimal supervision.


Measure Flow → Multiply by k_flow → Command Pump Speed/Stroke

<img width="314" height="687" alt="image" src="https://github.com/user-attachments/assets/20092f36-3019-42b0-8f65-f9d45b5ef32d" />


***

Dosing rate = k_flow × Flow (L/s)
No feedback from pH; purely feed‑forward based on hydraulic load.

**Pros:**

✔ Simple, predictable, easy to commission
✔ Stable when influent chemistry is consistent
✔ Minimal instrumentation (flow meter only)


**Cons:**

✖ No correction for pH drift or buffering changes
✖ Over‑ or under‑dosing if influent alkalinity varies
✖ Cannot handle disturbances (shock loads)

***

**Mode 2 – PID‑based**

A standard PID (derivative on measurement, anti‑windup). Great when the model varies with flow and a baseline is unreliable.

When to use PID‑based (Mode 2): changing loads/flows, better disturbance rejection, more precise setpoint keeping.


Measure pH → Compute Error (SP − PV) → PID → Pump Command



<img width="287" height="741" alt="image" src="https://github.com/user-attachments/assets/85f950f8-870a-472d-b1b1-72fff5b6e101" />



***
Closed‑loop control: adjust dosing based on pH error

PID with derivative on measurement, anti‑windup, optional deadband


**Pros:**

✔ Handles variable influent chemistry
✔ Corrects drift and disturbances
✔ Precise setpoint keeping

**Cons:**

✖ Sensitive to sensor lag and noise
✖ Requires tuning (Kp, Ki, Kd)
✖ Risk of oscillation if poorly tuned


***

**Mode 3 – Flow + PID Trim**

Best of both: flow baseline + a small PID “trim” to close the gap.

When to use Flow + Trim (Mode 3): when you trust the flow baseline but still need a small correction to remove steady‑state error.


Base Rate = k_flow × Flow

Trim = PID(Error) × TrimFactor

Total = Base Rate + Trim




<img width="429" height="784" alt="image" src="https://github.com/user-attachments/assets/be5a0c87-17da-4621-9915-9167d694458b" />


***

Baseline dosing from flow + PID correction for residual error

PID trim usually scaled down (e.g., 20% of full PID output)

**Pros:**

✔ Combines stability of flow‑based with accuracy of PID
✔ Reduces PID workload (less aggressive tuning needed)
✔ Smooth response across varying conditions

**Cons:**

✖ Slightly more complex logic
✖ Still needs PID tuning
✖ Baseline must be reasonable (else PID trim saturates)

***

# Table of Modes 


### Comparison of Control Modes

<table>
<thead>
<tr>
<th style="background-color:#062A78;color:#fff;">Feature / Aspect</th>
<th style="background-color:#D6EAF8;">Mode 1 – Flow‑based</th>
<th style="background-color:#FADBD8;">Mode 2 – PID‑based</th>
<th style="background-color:#E8DAEF;">Mode 3 – Flow + PID Trim</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>Logic</b></td>
<td>Dosing = <code>k_flow × Flow</code></td>
<td>Dosing = <code>PID(Error)</code></td>
<td>Dosing = <code>k_flow × Flow + PID_trim</code></td>
</tr>
<tr>
<td><b>Feedback</b></td>
<td>None (open loop)</td>
<td>Full closed loop</td>
<td>Partial (trim only)</td>
</tr>
<tr>
<td><b>Complexity</b></td>
<td>Low</td>
<td>Medium</td>
<td>Medium‑High</td>
</tr>
<tr>
<td><b>Instrumentation</b></td>
<td>Flow meter</td>
<td>pH probe + PLC</td>
<td>Flow meter + pH probe + PLC</td>
</tr>
<tr>
<td><b>Pros</b></td>
<td style="color:#145A32;">✔ Simple, predictable<br>✔ Easy to commission</td>
<td style="color:#7D6608;">✔ Handles variable chemistry<br>✔ Precise SP control</td>
<td style="color:#4A235A;">✔ Combines stability & accuracy<br>✔ Less aggressive PID tuning</td>
</tr>
<tr>
<td><b>Cons</b></td>
<td>No correction for drift<br>Over/under dosing if chemistry changes</td>
<td>Sensitive to noise & lag<br>Needs tuning</td>
<td>Slightly more complex<br>Baseline must be reasonable</td>
</tr>
<tr>
<td><b>Best Use Case</b></td>
<td>Stable influent chemistry<br>Known dosing ratio</td>
<td>Changing loads/flows<br>Tight compliance</td>
<td>Baseline trusted but needs fine correction</td>
</tr>
<tr>
<td><b>Tuning Focus</b></td>
<td><code>k_flow</code> only</td>
<td>Kp, Ki, Kd + deadband</td>
<td><code>k_flow</code> + PID gains + trim factor</td>
</tr>
<tr>
<td><b>Chemical Efficiency</b></td>
<td>Moderate</td>
<td>High (if tuned well)</td>
<td>High (avoids overshoot & chatter)</td>
</tr>
<tr>
<td><b>Operator Effort</b></td>
<td>Minimal</td>
<td>Higher (monitor tuning)</td>
<td>Moderate</td>
</tr>
</tbody>
</table>








***
# Test Simulation in Python 

**Key Components:**


PID Controller Class (PID)

* Implements a standard PID algorithm with anti-windup and derivative-on-measurement.

* Calculates dosing commands based on pH error.



Process Model (PHProcessModel)

Simulates real-world pH dynamics:

* Transport delay (chemical takes time to affect pH).

* Sensor lag and Gaussian noise.

* Buffering effect near neutrality (pH 7).

* Drift to mimic natural changes.





Simulator (PHCorrectionSimulator)

Runs in a background thread.
Supports three modes:

* Mode 1: Flow-based dosing (open loop).

* Mode 2: PID-based dosing (closed loop).

* Mode 3: Flow baseline + PID trim (hybrid).


Includes chemical minimization logic (deadband, hysteresis, PWM micro-dosing).



GUI (App)

* Tabs for Overview, Trends, Live Data, and PID Review.

* Real-time plots of pH vs time and dosing rates.

* Controls for flow, initial pH, target pH, ramp duration, and PID tuning.

* Visual pump animations and alarm indicators.







<a name="Evaluate_Section"></a>



**Overview tab**

<img width="1096" height="886" alt="image" src="https://github.com/user-attachments/assets/cad50af7-391f-4b8f-9d87-8e04bab82f5a" />




* Controls: Mode, Flow Rate (live), Initial pH, Target pH (live), Ramp Duration, Speed.

* Chemical Minimiser sliders (live): Deadband, Hysteresis, Hold‑off, Eco Band, PWM Period.

* Live Readouts: Current pH, Base/Acid L/hr, estimated Savings %, Run Time.

* Graphics: Two animated pumps (Base, Acid), alarm indicator, a mini pH vs Time (PV & SP) plot.

* (Optional KPI): Error %, time‑in‑tolerance, and SP±2% bands (I use ±2%).



**Trends tab**



<img width="1096" height="904" alt="image" src="https://github.com/user-attachments/assets/ec477ccd-97cb-4e7b-8dc1-f04ce8a651b3" />





* pH vs Time (PV + SP).

* Dosing vs Time (Base & Acid L/hr).

**Live Data tab**


<img width="1089" height="896" alt="image" src="https://github.com/user-attachments/assets/6e2a7681-4ca0-403c-9921-fa4bc9f4e752" />




Rolling table with timestamp, pH, Base, Acid.





**PID Review tab**


<img width="1094" height="902" alt="image" src="https://github.com/user-attachments/assets/d55cfecd-a956-4942-bbd1-a9b99b80f942" />



“Before vs After Auto‑Tune” overlay and space for KPIs, if captured.

***


**Typical workflow**

1. Set Initial pH, Target pH, choose Mode; click Start.

2. Adjust Flow live (Modes 1/3). Observe baseline dosing and pH response.

3. Tweak Minimiser sliders to reduce oscillation and chemical use.

4. Use Auto‑Tune to scale gains with flow; optionally capture Before/After on the PID Review tab.

5. Watch SP±2% bands on plots and the time‑in‑tolerance to quantify performance.



***


![ph_control](https://github.com/user-attachments/assets/bef42101-b7cc-4e27-af99-256cb5a9c3cd)

Blue line = Process Variable (pH) approaching the Setpoint (black dashed).

Green lines = ±2% tolerance band around SP.

Status text updates: Base Pump ON, Acid Pump ON, or Pumps OFF based on error.

Runs for ~30 seconds simulated time.



![ph_gui_bounce](https://github.com/user-attachments/assets/f7160407-9cc7-44b5-9ed7-154ddfacd244)


### ✅ **Similarities vs Differences in Simulation vs Real-World Signals**

| 🔍 **Aspect**            | ✅ **Similarities**                                                                                   | ⚠️ **Differences**                                                                                     |
|---------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Sensor Behavior**       | Gaussian noise and first-order lag, similar to real pH probes                                      | Fixed drift & noise; real drift varies unpredictably and noise may be correlated                      |
| **Transport Delay**       | Chemical dosing effect delayed, as in real pipelines                                               | Ideal actuators; pumps respond instantly in the model, unlike real pumps with inertia and calibration |
| **Chemistry**             | Nonlinear buffering near pH 7 mimics real water chemistry                                          | Simplified chemistry; real systems have complex ionic interactions, temperature effects, multi-variable influences |
| **Control Strategy**      | PWM micro-dosing used to avoid overshoot and reduce chemical waste                                 | Single-variable control; real plants often control multiple parameters (pH, ORP, conductivity)        |
| **PID Behavior**          | Integral windup prevention and derivative filtering reflect real controller design                 | No hardware faults; simulation assumes perfect sensors and actuators                                   |

