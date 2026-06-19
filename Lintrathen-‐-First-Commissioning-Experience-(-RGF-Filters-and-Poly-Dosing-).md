<div align="center">
<a href="https://www.ross-eng.com/">
  <img src="https://www.rsewater.com/wp-content/themes/rse/images/rse.svg" width="180" alt="Ross-Shire Engineering"/>
</a>
<br/><br/>


<h2>Lintrathen WTW — Graduate Placement Blog</h2>
<p><em>A week-by-week record of work, learning and experience on site</em></p>
<br/>

![Site](https://img.shields.io/badge/Site-Lintrathen%20WTW-blue?style=flat-square)
![Author](https://img.shields.io/badge/Author-Cameron%20Paton-grey?style=flat-square)
![Started](https://img.shields.io/badge/Started-November%202025-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)




<img width="800" height="400" alt="Media (10)" src="https://github.com/user-attachments/assets/021f20bc-6783-40b3-b616-bc3bf801dee4" />

</div>

---

## Overview

What started as a focused visit to look at the **Poly System** turned into something much broader. Due to delays on the Poly installation, I jumped straight in to assist a colleague with the **Rapid Gravity Filter (RGF)** commissioning project. This blog documents what I did, what I learned, and how the work developed week by week.

| System | Description | Status |
|---|---|---|
| 🧪 **RGF (Rapid Gravity Filters)** | Filter control system — PLC, SCADA, HMI commissioning | 🟡 In progress |
| 🧴 **Poly System** | Polymer dosing skid and panel — network config, SCADA integration | 🟡 In progress |

---

## Pre-Site Preparation

*Preparation work carried out before arrival.*

- Downloaded new software for the new panel and skid from SharePoint
- Explored and tested software on a Virtual Machine (VM)
- Downloaded the latest FDS (Functional Design Specification) document
- Ran simulated tests on the VM against the FDS to check expected behaviour
- Noted questions and potential issues to raise on site
- Downloaded P&ID diagrams for reference

> **💡 What I learned:** Running software on a VM against an FDS before site is a valuable habit — it surfaces questions early, reduces surprises on-site, and means you arrive with context rather than starting from scratch.

---

## Week 1 — Site Induction & Shadowing

### What I did

**Site onboarding**
- Completed site inductions and was shown around the full works
- Learned sign-in / sign-out procedures and site PPE requirements
- Briefed on safe working practices specific to the WTW environment

**Systems familiarisation**
- Visited the operator room and reviewed the site-wide SCADA system
- Walked the RGF filter room — inspected panels and HMI
- Visited the Poly room and skid installation


<img width="600" height="400" alt="Media (2)" src="https://github.com/user-attachments/assets/688fd07c-7a68-4b29-a910-72f58001bed2" />
<img width="600" height="400" alt="Media (7)" src="https://github.com/user-attachments/assets/e49935cb-4781-4969-95b4-1092199daad7" />
<img width="600" height="400" alt="Media (9)" src="https://github.com/user-attachments/assets/86c3c97a-bd29-484e-9fe4-dffe527e3d88" />



**RGF commissioning (shadowing)**
- Shadowed the commissioning of the RGF system while the Poly system continued to be tested and installed
- Observed and assisted with line flushing procedures
- Assisted with end-to-end testing of RGF controls
- Awaited Richard Allan for telemetry testing sign-off



<img width="500" height="300" alt="Image (2)" src="https://github.com/user-attachments/assets/06d9e963-2a45-4d05-bbbf-f3094dca6d66" />
<img width="500" height="300" alt="Image (5)" src="https://github.com/user-attachments/assets/2f982fd4-62bc-48f8-b5a9-3f07d4640f5a" />




**Admin & procedures**
- Got up to speed with accommodation, fuel, and expenses procedures
- Familiarised with the equipment procurement process

### What I gained

> Being thrown into a live commissioning project from day one was invaluable. Watching end-to-end testing in a real environment — not a lab or VM — showed me how much nuance exists between a system working on paper and working on plant. Site inductions also reinforced how seriously safety culture is taken on operational WTW sites.

---

## Week 2 — Configuration, SCADA Development & RGF Testing

### What I did

**Poly system — network setup**
- Configured the network for the Poly system by setting IP addresses across devices

**SCADA development**
- Made modifications to the RGF Master SCADA system
- Created new Poly SCADA screens to integrate with the existing site SCADA
- Screens built and structured — not yet connected to live tags (using placeholder tags for now)
- Identified modifications needed on the Poly HMI screens

**RGF commissioning — continued**
- Continued RGF testing, nearly completing RGF2
- Moved focus on to RGF5
- Maintained a **Change Log** and **Snag List** — recording all tweaks made to RGF2 that will need to be repeated on the remaining filters

### What I gained

> This week shifted from observation to hands-on delivery. Building SCADA screens from scratch and integrating them into a live system taught me how important it is to plan screen structure before building — and how quickly small network config decisions (like IP addressing) can block or unblock progress. Keeping a proper change log and snag list is something I'll carry forward on every project.

---

## Week 3 — Poly SCADA Completion & RGF Assist *(upcoming)*

### What I did
 
**Electrical hiccup**
- Pump transistors fried due to an incorrect electrical drawing — flagged and raised as a SAF (Site Action Form)

**Poly SCADA development**
- Created Duty Control logic on the Poly Dosing Overview screen
- Linked SCADA screens to a number of dummy/test tags
- Checked and tested my own work end-to-end before handover
- Shadowed Cameron M to broaden my exposure.
- Assisted Richard Allan and continued learning what was happening across the project
- Completed telemetry checks, including BGEN and SW tie-in
- Started ticking off sections of the FDS as they were verified
- Tagged up SCADA alarms and trends
- Worked with the commissioning guys to iron out minor process problems in the software

### What I'm hoping to learn

> Connecting my SCADA screens to real (or realistic) tags for the first time will be the big step this week — moving from building a visual to building something functional. I'm also looking forward to understanding more about the full RGF scope beyond what I've directly worked on.

### What I gained
 
> This was the week things started to click. Getting my own SCADA work linked to dummy tags and tested end-to-end felt like real progress, and I became noticeably more confident contributing ideas and asking questions — including plenty of "dumb" ones, which turned out to be some of the most useful. I now understand the Poly process better than I do the RGFs, which says a lot about how much hands-on time builds understanding faster than observation alone. The fried transistors were also a good reminder that drawings aren't always right, and that's exactly why testing and verification on site matter.
---


## Week 4 — Fine-Tuning, FDS Sign-Off & Final Checks
 
### What I did
 
**PLC & control refinements**
- Carried out small PLC debugging tasks, including moving coils around
- Added enable buttons to improve control functionality


**Testing & verification**
- Tested the system against the FDS document
- Flew through the remaining FDS sections, signing off as I went
- Carried out final visual checks on screens and panels
- Took photos of completed SCADA screens for records
- Checked control from both the HMI and SCADA to confirm consistency across interfaces




### What I gained
 
> By this point the work felt far more routine — a sign of how much had been learned since Week 1. Testing systematically against the FDS and being able to fly through it showed me how much smoother things go once you understand the process inside out. Checking control from both the HMI and SCADA side reinforced the importance of verifying consistency across every interface a system can be operated from, not just the one you built.
 







## Key Takeaways

| # | Lesson |
|---|---|
| 1 | Pre-site VM testing against the FDS saves time and surfaces questions early |
| 2 | Live commissioning rarely goes exactly to plan — flexibility and adaptability matter |
| 3 | A clear change log and snag list is essential when work on one unit needs repeating across others |
| 4 | Network configuration (IP addressing) is a foundational step that everything else depends on |
| 5 | SCADA screen design benefits from planning structure before building |
| 6 | Electrical drawings can be wrong — always verify before relying on them |
| 7 | Asking questions, even ones that feel basic, accelerates learning more than staying quiet |
| 8 | Always check control from every interface (HMI and SCADA), not just the one you built |
 
---
## Systems & Tools Used

| Tool / System | Purpose |
|---|---|
| Siemens TIA Portal | PLC programming and review |
| WinCC / SCADA | Screen development and system integration |
| Virtual Machine | Pre-site software testing |
| P&ID Diagrams | Process understanding and reference |
| SharePoint | Software and document management |

---

<div align="center">
<em>This page is updated weekly throughout the Lintrathen placement.</em>
<br/><br/>
<a href="https://www.ross-eng.com/">
  <img src="https://www.rsewater.com/wp-content/themes/rse/images/rse.svg" width="180" alt="Ross-Shire Engineering"/>
</a>
</div>


