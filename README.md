# Synchronous Buck Converter (12 V → 5 V, 0.5 A)

A compact, 2-layer **TPS54202** synchronous step-down DC-to-DC converter designed and simulated in **KiCad (ngspice)**.

## Specifications

| Parameter | Target |
| :--- | :--- |
| **Input Voltage ($V_{\text{in}}$)** | Regulated 12 V DC |
| **Output Voltage ($V_{\text{out}}$)** | 5 V DC (fixed) |
| **Max Output Current ($I_{\text{out}}$)** | 0.5 A (2.5 W) |
| **PCB** | 2-layer FR-4 |
| **Switching Frequency ($f_{\text{sw}}$)** | 500 kHz (TPS54202) |
| **Target Efficiency** | > 90% at full load |
| **Output Voltage Ripple ($\Delta V_{\text{out}}$)** | < 20 mV (p-p) |
| **Regulation** | Fixed output switching buck |
| **Main Objective** | Step-down chopper |

---

## Overview & Operating Principle

A **buck converter** is a switched-mode DC-to-DC power converter that efficiently steps down a higher DC input voltage ($V_{\text{in}}$) to a lower DC output voltage ($V_{\text{out}}$) while stepping up the output current. Unlike linear regulators (such as the 7805) that burn excess voltage as heat, a buck converter stores and transfers energy using magnetic and electric fields—routinely achieving **90% to 95%+ efficiency**.

The converter regulates output power by toggling a high-side semiconductor switch at a fixed frequency ($f_{\text{sw}} = 500\text{ kHz}$) and varying its **duty cycle** ($D = t_{\text{ON}} / T$):

$$V_{\text{out}} = D \cdot V_{\text{in}}$$

In Continuous Conduction Mode (CCM), each switching cycle alternates between two states:

1. **Charging Phase (High-Side Switch ON, Low-Side Switch OFF):**
   The 12 V input connects directly to the switching node (SW), applying a positive voltage $V_L = V_{\text{in}} - V_{\text{out}}$ across inductor `L1`. Inductor current ramps up linearly, storing energy in its magnetic field while supplying current to output capacitor `C1` and the load.
2. **Freewheeling Phase (High-Side Switch OFF, Low-Side Switch ON):**
   The input disconnects, and the inductor's collapsing magnetic field reverses polarity ($V_L = -V_{\text{out}}$) to maintain continuous current flow. Instead of using an external Schottky diode (which drops 0.3 V–0.5 V), the integrated low-side MOSFET turns on with milliohm on-resistance ($R_{\text{DS(on)}}$), providing a low-loss return path as the inductor discharges into the output stage.

To hold the output steady at 5.0 V despite input fluctuations or load transients up to 0.5 A, the feedback resistor divider (`R2`, `R3`) samples $V_{\text{out}}$ and feeds a scaled voltage into the `FB` pin. The internal PWM controller compares this against a precision **0.596 V** reference and adjusts the duty cycle ($D \approx 41.7\%$) every cycle.

---

## Why TPS54202 & 2-Layer Stackup

* **Integrated Synchronous Regulator (`TPS54202`):** Integrates both high-side and low-side MOSFETs in a 6-pin SOT-23 package, eliminating the external freewheeling Schottky diode, reducing conduction losses, and simplifying loop compensation with internal control circuitry. Switching at 500 kHz balances low switching losses against compact inductor/capacitor footprints. Built-in UVLO, overcurrent protection, and thermal shutdown protect the load under fault conditions.
* **2-Layer PCB Stackup:** All active and passive components are placed on the top layer (`F.Cu`), while the bottom layer (`B.Cu`) is a continuous, unbroken ground (`GND`) reference plane. Stitching ground pads directly to `B.Cu` with short vias minimizes high-frequency switching loop inductance, reduces radiated EMI, and provides a clean low-impedance return path for power currents and the sensitive feedback divider.

---

## Component Selection & Design Calculations

### Feedback Resistor Divider (`R2`, `R3`) for Fixed 5.0 V
The TPS54202 regulates the `FB` pin to $V_{\text{ref}} = 0.596\text{ V}$. Using standard 1% E96 resistors:

$$V_{\text{out}} = V_{\text{ref}} \left(1 + \frac{R_{\text{top}}}{R_{\text{bottom}}}\right)$$

Choosing bottom resistor `R3` = **13.3 kΩ** (1%, 0805):

$$R_{\text{top}} = 13.3\text{ k}\Omega \times \left(\frac{5.0}{0.596} - 1\right) \approx 98.28\text{ k}\Omega \implies \text{use } 97.6\text{ k}\Omega \text{ (or } 100\text{ k}\Omega\text{)}$$

### Inductor (`L1`) Selection
For an inductor ripple current of $\Delta I_L \approx 0.18\text{ A}$ at $f_{\text{sw}} = 500\text{ kHz}$:

* **Value:** `33 µH` shielded power inductor
* **Saturation current:** $I_{\text{sat}} > 1.0\text{ A}$ (well above peak current $I_{\text{peak}} = 0.5 + \frac{0.18}{2} = 0.59\text{ A}$)
* **DCR:** $< 300\text{ m}\Omega$

### Output Capacitor (`C1`)
* **Value:** `22 µF` MLCC (16 V, X5R/X7R, 0805) to keep output voltage ripple below 15 mV (p-p).

---

## Schematic Diagram

(<img width="700" height="483" alt="image" src="https://github.com/user-attachments/assets/fb746506-24f8-4687-8e0c-3becd5484910" />
)
<!-- Replace `images/schematic.png` with your exported KiCad schematic image -->

---

## Bill of Materials (BOM)

| Designator | Component | Value | Rating / Tolerance | Package / Footprint | Function |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **U1** | TI TPS54202DDCR | Synchronous Buck IC | 4.5–28 V in, 2 A, 500 kHz | SOT-23-6 | Integrated switching regulator |
| **L1** | Shielded Power Inductor | 33 µH | $I_{\text{sat}} \ge 1.0\text{ A}$, DCR < 300 mΩ | 4 mm × 4 mm SMD | Energy storage & current smoothing |
| **C1** | Ceramic Capacitor (MLCC) | 22 µF | 16 V, X5R/X7R | 0805 SMD | Output voltage filtering |
| **C2** | Ceramic Capacitor (MLCC) | 10 µF | 25 V, X5R/X7R | 0805 SMD | Bulk input decoupling |
| **C3** | Ceramic Capacitor (MLCC) | 100 nF | 25 V, X7R | 0805 SMD | High-frequency input bypass |
| **C4** | Ceramic Capacitor (MLCC) | 100 nF | 16 V, X7R | 0805 SMD | High-side gate bootstrap |
| **R1** | Chip Resistor | 100 kΩ | 1/8 W, ±1% (or ±10%) | 0805 SMD | Enable (`EN`) pull-up |
| **R2** | Chip Resistor | 97.6 kΩ | 1/8 W, ±1% | 0805 SMD | Top feedback divider (+5 V to FB) |
| **R3** | Chip Resistor | 13.3 kΩ | 1/8 W, ±1% | 0805 SMD | Bottom feedback divider (FB to GND) |

---

## PCB Layout (2-Layer)


<img width="1677" height="1027" alt="image" src="https://github.com/user-attachments/assets/2c33268f-a051-4978-abf2-0660aad33a1b" />

<img width="1207" height="990" alt="image" src="https://github.com/user-attachments/assets/4f5e7e8c-09d2-44cd-b47d-e9cda6dd61ad" />



<!-- Replace `images/pcb_layout.png` with your top/bottom PCB render or 3D view -->

---

## Expected Simulation

<img width="748" height="495" alt="image" src="https://github.com/user-attachments/assets/28a85d51-5105-4ff5-99e7-65605c381261" />
<!-- Replace `images/simulation.png` with your KiCad ngspice transient waveform plot -->

A 2.0 ms transient simulation in **KiCad (ngspice)** was run on the output LC stage (`L = 33 µH`, `C = 22 µF`), `10 Ω` load (`0.5 A`), and feedback divider (`97.6 kΩ / 13.3 kΩ`) using a 500 kHz pulse drive, confirming:
* Output voltage settles around **5.0 V**
* Feedback tap settles around **0.60 V**
