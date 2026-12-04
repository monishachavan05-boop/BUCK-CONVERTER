# BUCK-CONVERTER

SPECIFICATIONS :

PARAMETERS 
TARGET
Input  voltage (Vin)
Regulated 12 V DC
Output voltage  (Vout)
5V DC (fixed)
Max Output current
0.5A (2.5 W)
PCB
2 layers 
Switching frequency (fsw)
500Khz (TPS54202)
Target efficiency 
>90% at full load
Output voltage ripple( Vo)
<20mV (p-p)
Regulation
Fixed output switching buck
Main objective 
Step down chopper


OVERVIEW AND OPERATING PRINCIPLE :

A buck converter is a switched-mode DC-to-DC power converter that efficiently steps down a higher DC input voltage (Vin) to a lower DC output voltage (Vout) while stepping up the output current. Unlike linear regulators (such as the 7805), which burn excess voltage as heat, a buck converter stores and transfers energy using magnetic and electric fields—routinely achieving 90% to 95%+ efficiency. 

The converter regulates output power by rapidly toggling a high-side semiconductor switch at a fixed switching frequency (fsw=500kHz in this design) and varying its duty cycle (D=tONT):

Vout=DVin
In Continuous Conduction Mode (CCM), each switching cycle alternates between two distinct states:
Charging Phase (High-Side Switch ON, Low-Side Switch OFF):
The input rail (12V) connects directly to the switching node (SW), applying a positive voltage VL=Vin-Vout across the inductor (L1). Inductor current ramps up linearly, storing energy in its magnetic field while simultaneously supplying current to the output capacitor (C1) and load.
Freewheeling Phase (High-Side Switch OFF, Low-Side Switch ON):
The input supply disconnects, and the inductor's collapsing magnetic field reverses polarity (VL=-Vout) to maintain continuous current flow. Rather than relying on an external Schottky diode—which introduces a fixed 0.3V–0.5V forward voltage drop—this synchronous architecture turns on an integrated low-side MOSFET with milliohm on-resistance (RDS(on)), providing a low-loss return path as the inductor discharges its stored energy into the output stage.
To hold the output steady at 5.0V despite input fluctuations or load transients up to 0.5A, a resistor divider (R2,R3) samples Vout and feeds a scaled voltage into the error amplifier (FB pin). The internal PWM controller compares this feedback signal against a precision 0.596V internal reference and dynamically adjusts the duty cycle ($D \approx 41.7\%$) every cycle
USE OF TPS54202:
To achieve a compact, reliable 12V5V (0.5A) supply, this design uses the Texas Instruments TPS54202 synchronous buck regulator in a 6-pin SOT-23 package alongside a 2-layer FR-4 PCB stackup:
Integrated Synchronous Regulator (TPS54202): Integrating both the high-side and low-side MOSFETs on-chip eliminates the external freewheeling Schottky diode, reduces conduction losses, and simplifies loop compensation via internal control circuitry. Its 500kHz switching frequency strikes a practical balance between low switching losses and compact inductor/capacitor footprints, while built-in undervoltage lockout (UVLO), overcurrent protection, and thermal shutdown protect the load under fault conditions.
2-Layer PCB Stackup: All active and passive components are placed on the top copper layer (F.Cu), while the bottom copper layer (B.Cu) is dedicated to a continuous, unbroken ground (GND) reference plane. Stitching component ground pads directly to the bottom plane with short vias minimizes high-frequency switching loop inductance, reduces radiated electromagnetic interference (EMI), and provides a clean low-impedance return path for both power currents and the sensitive feedback divider.


COMPONENTS SELECTION AND DESIGN CALCULATION:

Feedback Resistor Divider (R1,R2) for Fixed 5.0 V
The TPS54202 regulates the FB pin to Vref=0.596V. Using standard 1% E96 resistors   Vout=Vref1+R1R2Choose R2=13.3k (1%, 0805)
R1=R25.00.596-1=13.3k7.389=98.28k97.6k(or100k)
inductor ripple current  Iout (IL0.18A at fsw=500kHz):
L=Vout(Vin - Vout)

Saturation current Isat>1.0A (well above peak current Ipeak=0.5+0.182=0.59A), DCR <300m. 

Filters output voltage ripple to <15mVp-p: 

SCHEMATIC DIAGRAM :



BILL OF MATERIALS:


Designator 
Component 
Value 
Rating / Tolerance 
Package / Footprint 
Function 
U1
TI TPS54202DDCR 
Synchronous Buck IC 
4.5–28V in, 2A, 500kHz 
SOT-23-26
Integrated switching regulator
L1
Shielded Power Inductor 
33uH
Isat1.0A, DCR<300m 
4mm*4mm
SMD
Energy storage & current smoothing 
C1
Ceramic Capacitor (MLCC) 
22uH
16V, X5R/X7R 
0805 SMD
Output voltage filtering 
C2
Ceramic Capacitor (MLCC) 
10uF
25V, X5R/X7R 
0805 SMD
Bulk input decoupling 
C3
Ceramic Capacitor (MLCC) 
100nF
25V, X7R 
0805 SMD
High-frequency input bypass 
C4
Ceramic Capacitor (MLCC)100nF 
100nF
16V, X7R 
0805 SMD
High-side gate bootstrap 
R1
Chip Resistor 
100kohm
1/8W, +_10%
0805 SMD
Enable (EN) pull-up 
R2
Chip Resistor 
97.6kohm
1/8W, +_10%
0805 SMD
Top feedback divider (+5V to FB) 
R3
Chip Resistor 
13.3kohm
1/8W, +_10%
0805 SMD
Bottom feedback divider (FB to GND) 


EXPECTED SIMULATION :



A single 2.0 ms transient simulation in KiCad (ngspice) was run on the output LC stage (L = 33 uH, C = 22 uF), 10 Ohm load (0.5 A), and feedback divider (97.6 kOhm / 13.3 kOhm) using a 500 kHz pulse drive, confirming the output settles around 5.0 V and the feedback tap settles around 0.60 V. 
