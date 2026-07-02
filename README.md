<div align="center">

# 📱 Cell Phone Detector Circuit

![Proteus](https://img.shields.io/badge/Proteus-000080?style=for-the-badge&logo=proteus&logoColor=white)
![Circuit Analysis](https://img.shields.io/badge/Circuit-Analysis-1E88E5?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-2nd-orange?style=for-the-badge)

A simple **RF-based Cell Phone Signal Detector** built around the **CA3130 op-amp**, designed and simulated in **Proteus**.

</div>

---

## 📌 About

This project was developed during my **2nd Semester** at **Bahria University Islamabad** as part of the *Circuit Analysis Lab* course. It detects the RF radiation emitted by a mobile phone during ringing, call setup, or data transmission, and alerts the user through an LED and buzzer. The project is simulated in **Proteus** and is preserved on GitHub to document my progress as a Computer Engineering student.

---

## ✨ Features

| Module | Functionality |
|---|---|
| 📡 **RF Pickup Stage** | High-impedance bias network (R1, R2) with coupling capacitors (C1, C2, C4, C5) feeds weak RF pulses to the amplifier |
| 🔊 **High-Gain Amplifier** | CA3130 MOSFET-input op-amp (U1) amplifies microvolt-level RF pulses using a high-value feedback resistor (R3) |
| ⚡ **Switching Stage** | BC548 (Q1) and BC557 (Q2) transistors convert the amplified signal into a clean digital-like trigger |
| 🔴 **Visual Alert** | Red LED (D1) lights up when a signal is detected |
| 🔉 **Audible Alert** | Buzzer (BUZ1) sounds simultaneously with the LED |
| 🔋 **Portable Power** | Powered by a single 9V battery (BAT1) |

---

## 🧠 How It Works

1. **Signal Pickup** — In a real build, a short antenna wire connects at the R1/C4 node. It picks up the RF bursts (~217 Hz pulse rate) a mobile phone emits while ringing, dialing, or transmitting data.
2. **Amplification** — The CA3130 (U1), a MOSFET-input op-amp with extremely high input impedance, is ideal for amplifying these weak microvolt-level pulses. R3 sets the feedback/gain, while R1, R2, C3 bias the input stage.
3. **Coupling & Filtering** — C4 and C5 (100 nF) couple the RF signal into the op-amp while blocking DC; C1, C2, and C3 filter and stabilize the bias network.
4. **Switching** — The amplified output drives Q1 (BC548) through R4. When triggered, Q1 turns on D1 (LED) and simultaneously drives Q2 (BC557) through R6.
5. **Alert Output** — Q2 switching on completes the circuit for the buzzer (BUZ1), producing an audible alert alongside the LED.

> 💡 **Note on simulation:** Proteus cannot simulate a real antenna since it has no SPICE model for picking up electromagnetic waves. A `VSINE` voltage source (V1) is used in the schematic in place of the antenna to represent the RF signal for simulation purposes only. In the real hardware build, an actual antenna wire is used.

---

## 🖥️ Circuit Diagram

![Circuit Schematic](images/Circuit_Schematic.jpeg)

*Proteus schematic showing the CA3130 amplifier stage, BC548/BC557 switching stage, and LED/buzzer output.*

---

## 🧰 Components Used

<div align="center">

### 🔵 Active Components

| # | Component | Part No. | Qty |
|:---:|---|:---:|:---:|
| 1 | Op-Amp | CA3130 | 1 |
| 2 | NPN Transistor | BC548 | 1 |
| 3 | PNP Transistor | BC557 | 1 |
| 4 | LED (Red) | 5mm | 1 |

### 🟠 Resistors

| # | Value | Qty |
|:---:|:---:|:---:|
| 1 | 2.2 MΩ | 2 |
| 2 | 1 kΩ | 3 |
| 3 | 100 kΩ | 1 |

### 🟡 Capacitors

| # | Value | Type | Qty |
|:---:|:---:|:---:|:---:|
| 1 | 100 nF | Ceramic | 3 |
| 2 | 1 nF | Ceramic | 1 |
| 3 | 100 µF | Electrolytic (25V) | 1 |

### ⚙️ Other

| # | Component | Spec | Qty |
|:---:|---|:---:|:---:|
| 1 | Buzzer | 5V/9V Piezo | 1 |
| 2 | Battery | 9V | 1 |
| 3 | Antenna Wire | ~10–15 cm | 1 |

</div>

---

## 🛠️ Tech Stack

![Proteus](https://img.shields.io/badge/Proteus-000080?style=flat-square&logo=proteus&logoColor=white)

- **Simulation Tool:** Proteus Design Suite
- **Concepts:** Analog Signal Amplification · Op-Amp Feedback Networks · RC Coupling/Filtering · BJT Switching Circuits · RF Signal Detection

---

## 📁 Project Structure

```
Cell-Phone-Detector-Circuit/
├── 📄 README.md
├── 📄 Cell_Phone_Detector.pdsprj        # Proteus project file
├── 📄 Cell_Phone_Detector.workspace     # Proteus workspace file
├── 📁 docs/
│   └── 📄 Cell_Phone_Detector_Report.pdf   # Circuit analysis lab report
└── 📁 images/
    ├── 🖼️ Circuit_Schematic.jpeg        # Proteus schematic screenshot
    └── 🖼️ Hardware_Prototype.jpg        # Assembled hardware photo
```

---

## 🚀 Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/muhammadshoaib-ce/Cell-Phone-Detector-Circuit.git
```

**2. Open in Proteus**
```
File → Open Project → Cell_Phone_Detector.pdsprj
```

**3. Run the simulation**
```
Click the "Play" button at the bottom-left of the Proteus window
```

> ⚠️ In simulation, the LED will stay continuously lit since V1 (VSINE) provides a constant test signal in place of a real antenna. On real hardware, the LED only lights up when an actual phone signal is detected nearby.

---

## 📚 Lessons Learned

- ✅ Designing high-gain amplifier stages using op-amp feedback networks
- ✅ Working with high-input-impedance devices (CA3130) for weak signal detection
- ✅ Using RC coupling/filtering to shape and stabilize analog signals
- ✅ Building two-stage BJT switching circuits (NPN + PNP) for output triggering
- ✅ Understanding the limitations of circuit simulators for real-world RF sensing
- ✅ Translating a simulated design into a working physical prototype

---

## 🌱 Future Enhancements

- 🔹 Add a sensitivity adjustment potentiometer
- 🔹 Add a range/distance indicator using multiple LEDs
- 🔹 Replace the buzzer with a vibration motor for silent alerts
- 🔹 Design and etch a compact custom PCB
- 🔹 Add a rechargeable Li-ion power option

---

## 👤 Author

**Muhammad Shoaib**
*Computer Engineering Student — Bahria University, Islamabad*

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/muhammadshoaib-ce)

---

<div align="center">

⭐ **Star this repo if you found it helpful!**

</div>
