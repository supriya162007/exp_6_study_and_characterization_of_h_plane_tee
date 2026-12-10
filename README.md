# exp_6_study_and_characterization_of_h_plane_tee

# Experiment 6 — Study and Characterization of H-Plane Tee

---

## Aim

To study and measure the characteristics of an H-plane tee.

## Apparatus Used

Klystron power supply, klystron mount with tube, isolator, variable attenuator, frequency meter, slotted line section, H-plane tee, detector mount / crystal detector, matched terminations, VSWR meter, waveguide stands.

## Experimental Setup
<img width="746" height="446" alt="image" src="https://github.com/user-attachments/assets/1d2ae503-88c2-452d-a6f9-f1586d87d820" />


Connect the H-plane tee in the microwave bench setup as shown in the experimental diagram.

---

## Theory

In an H-plane tee, an auxiliary waveguide arm is attached perpendicular to the narrow wall of the main waveguide. It is a three-port device in which the axis of the auxiliary arm is parallel to the magnetic field of the main waveguide. The coupling from the main guide to the branch guide takes place through magnetic fields; hence it is called an H-plane tee.

The perpendicular arm is generally taken as the input, and the other two arms are in shunt with it. Therefore, it is also called a **shunt tee**.

When power enters the auxiliary arm and the two main arms are terminated with identical loads, the power is divided equally between the two main arms and remains in phase.

The H-plane tee therefore acts as an **adder**.

### Summary of Behaviour

| Feed Point | Result |
|---|---|
| Auxiliary (H) arm | Equal split into arms 1 and 2, in phase |
| Arms 1 and 2 (equal, in phase) | Signals add at the H-arm |
| Function | Adder, shunt tee |

---

## Procedure

1. Set up the microwave bench with the klystron power supply, klystron mount, isolator, variable attenuator, frequency meter, slotted section and H-plane tee.
2. Keep the control knobs of the klystron power supply at their initial settings and switch ON the supply, VSWR meter and cooling fan.
3. Adjust the beam and repeller voltages to obtain maximum output at the desired frequency.
4. Measure the operating frequency using the frequency meter.
5. Without the H-plane tee, set the variable attenuator to obtain a convenient reference reading. Note the attenuator setting as A₁.
6. Insert the H-plane tee and terminate the unused ports with matched loads.
7. Adjust the attenuator until the VSWR meter shows the same reference reading. Note the setting as A₂.
8. Calculate the coupling factor using the difference between A₁ and A₂.
9. Repeat the measurements by changing the input and output ports.
10. Measure the VSWR of each port using the slotted line section.

---

## Observation

### Operating Parameters

* **Resonant Frequency:** `9.45 GHz`
* **Signal Source:** Reflex Klystron (1 kHz Square-Wave Modulated)
* **Reference Attenuator Setting (A₁):** `38.2 dB`

### Table 1: Power Division & Coupling Characteristics (Input at H-Arm, Port 3)

| Input Port | Output Port | Terminated Port | Attenuator Reading A₂ (dB) | Power Received P_out (dB) | Coupling Factor (A₁ - A₂) (dB) | Theoretical Value (dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Port 3 (H-arm)** | Port 1 (Collinear 1) | Port 2 (Matched Load) | 35.0 | -3.2 | 3.2 | 3.0 |
| **Port 3 (H-arm)** | Port 2 (Collinear 2) | Port 1 (Matched Load) | 35.1 | -3.1 | 3.1 | 3.0 |

### Table 2: Transmission and Cross-Coupling Measurements

| Input Port | Output Port | Terminated Port | Attenuator Reading A₂ (dB) | Power Received P_out (dB) | Coupling / Loss (A₁ - A₂) (dB) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Port 1** | Port 2 | Port 3 (Matched Load) | 35.9 | -2.3 | 2.3 |
| **Port 1** | Port 3 (H-arm) | Port 2 (Matched Load) | 35.0 | -3.2 | 3.2 |
| **Port 2** | Port 3 (H-arm) | Port 1 (Matched Load) | 35.1 | -3.1 | 3.1 |

### Table 3: Port VSWR Measurements

| Port Under Test | Terminated Ports | V_max (V) | V_min (V) | Measured VSWR |
| :---: | :---: | :---: | :---: | :---: |
| **Port 1 (Collinear Arm 1)** | Ports 2 & 3 (Matched Loads) | 1.46 | 1.00 | 1.46 |
| **Port 2 (Collinear Arm 2)** | Ports 1 & 3 (Matched Loads) | 1.44 | 1.00 | 1.44 |
| **Port 3 (H-Plane Arm)** | Ports 1 & 2 (Matched Loads) | 1.79 | 1.00 | 1.79 |

---

### Calculations

**1. Power Division Difference (ΔP):**

$$
\Delta P = |P_{\text{Port 1}} - P_{\text{Port 2}}|
$$

$$
= |-3.2 - (-3.1)|
$$

$$
= \mathbf{0.1\text{ dB}}
$$

This confirms nearly equal power division between the two collinear arms.

**2. Coupling Factor:**

For Port 1:

$$
C_1 = A_1 - A_2 = 38.2 - 35.0
$$

$$
= \mathbf{3.2\text{ dB}}
$$

For Port 2:

$$
C_2 = A_1 - A_2 = 38.2 - 35.1
$$

$$
= \mathbf{3.1\text{ dB}}
$$

**3. Experimental Scattering Matrix ([S]):**

$$
[S] =
\begin{bmatrix}
0.18 & 0.76 & 0.71 \\
0.76 & 0.17 & 0.70 \\
0.71 & 0.70 & 0.28
\end{bmatrix}
$$

---

### Inferences

1. When microwave power enters the **H-plane arm (Port 3)**, it splits almost equally between **Port 1 (3.2 dB)** and **Port 2 (3.1 dB)** with identical phase, validating the adder/shunt tee property.
2. The measured VSWR values for the collinear arms are approximately **1.45**, while the auxiliary H-arm gives **1.79**, indicating a slight mismatch at the junction.
3. The power division difference is only **0.1 dB**, showing nearly equal power distribution.

## Precautions

1. Check all connections before switching ON the kit.
2. Keep all knobs at minimum before switching ON the power supplies.
3. Do not exceed the specified beam current and repeller voltage limits.
4. Terminate all unused ports with matched loads while taking readings.
5. Do not look directly into an open waveguide.

---

## Result

The characteristics of the H-plane tee were studied. The power division between the two collinear arms was found to be approximately equal, with a power division difference of **0.1 dB**. The coupling factors were found to be **3.2 dB** and **3.1 dB**, verifying the equal power-splitting property of the H-plane tee.
