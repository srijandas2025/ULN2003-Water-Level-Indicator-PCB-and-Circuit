# ULN2003-Water-Level-Indicator-PCB-and-Circuit
A 7-level water level indicator designed in KiCad using the ULN2003A Darlington transistor array. The circuit uses water conductivity-based sensing, seven LED indicators, and a buzzer alarm to monitor water levels in a tank.
# 💧 7-Level Water Level Indicator Using ULN2003A

A simple, low-cost, water conductivity-based water level monitoring circuit designed using the **ULN2003A Darlington Transistor Array** and developed in **KiCad EDA**.

The circuit monitors seven different water levels inside a tank using conductive sensing electrodes. Each sensing point activates an individual LED indicator, providing a visual representation of the water level.

An additional buzzer provides an audible indication when its associated sensing level is reached.

---

## 📌 Project Overview

The objective of this project is to design an electronic circuit capable of monitoring water levels without using mechanical float switches.

The system uses the electrical conductivity of water to detect its presence at different heights.

Seven sensing electrodes are positioned at different heights inside a water tank. As water rises, it electrically connects the common electrode to the individual sensing electrodes.

These signals are processed by a ULN2003A Darlington transistor array, which drives the corresponding LEDs.

### Main Features

- Seven individual water-level sensing points.
- Seven LED indicators.
- Water conductivity-based sensing mechanism.
- ULN2003A transistor array for output switching.
- Buzzer-based audible indication.
- Simple circuit architecture.
- 9V DC battery supply.
- KiCad-designed electronic schematic.

---

## 🛠️ Components Required

| Component | Quantity | Purpose |
|---|---:|---|
| ULN2003A | 1 | Seven-channel transistor driver |
| 9V Battery | 1 | DC power supply |
| LEDs | 7 | Water-level indication |
| 470Ω Resistors | 7 | LED current limiting |
| 150Ω Resistor | 1 | Buzzer series resistance |
| Active Buzzer | 1 | Audible indication |
| 8-Pin Screw Terminal | 1 | Sensor and supply connections |
| Conductive Electrodes | 8 | Water-level sensing |

**Note:** The buzzer shown in the schematic is represented by a generic buzzer symbol. An active buzzer is recommended for direct DC operation.

---

## ⚙️ Working Principle

The circuit operates using the electrical conductivity of water.

Ordinary water containing dissolved minerals and impurities can conduct electricity.

A common electrode is placed near the bottom of the tank and connected to the positive supply.

Seven additional electrodes are placed at different heights.

When water reaches a particular electrode, the water creates an electrical path between the common electrode and that sensing electrode.

This allows a small current to flow into the corresponding input of the ULN2003A.

The ULN2003A activates its corresponding output channel, allowing current to flow through the associated LED.

As the water level increases, more sensing electrodes become electrically connected to the common electrode.

Consequently, more LEDs illuminate.

---

## 🔌 ULN2003A Pin Configuration

The ULN2003A is a seven-channel Darlington transistor array.

It contains seven independent NPN Darlington transistor pairs.

| Pin | Function |
|---|---|
| 1 | Input 1 |
| 2 | Input 2 |
| 3 | Input 3 |
| 4 | Input 4 |
| 5 | Input 5 |
| 6 | Input 6 |
| 7 | Input 7 |
| 8 | Ground |
| 9 | COM – Clamp diode common |
| 10 | Output 7 |
| 11 | Output 6 |
| 12 | Output 5 |
| 13 | Output 4 |
| 14 | Output 3 |
| 15 | Output 2 |
| 16 | Output 1 |

Each input controls its corresponding output.

For example:

- Input 1 controls Output 1.
- Input 2 controls Output 2.
- Input 3 controls Output 3.
- Input 7 controls Output 7.

---

## 🔋 Power Supply Connections

The circuit uses a 9V DC battery.

Connections:

- Battery Positive (+9V): Common sensing electrode.
- Battery Positive (+9V): LED common supply rail.
- Battery Positive (+9V): ULN2003A COM pin.
- Battery Negative (GND): ULN2003A pin 8.

The common ground provides the return path for the circuit.

---

## 📍 Sensor Connections

The 8-pin screw terminal provides connections for the sensing electrodes and power supply.

| Terminal | Connection |
|---|---|
| 8 | Common electrode (+9V) |
| 7 | Water Level 1 |
| 6 | Water Level 2 |
| 5 | Water Level 3 |
| 4 | Water Level 4 |
| 3 | Water Level 5 |
| 2 | Water Level 6 |
| 1 | Water Level 7 |

The sensing electrodes should be installed at progressively increasing heights inside the tank.

As water reaches each electrode, the corresponding ULN2003A input receives an electrical signal.

---

## 💡 LED Indication

Each ULN2003A output is connected to an LED through a 470Ω current-limiting resistor.

The LED branches share a common positive supply.

When a particular ULN2003A channel activates, its output transistor switches ON and provides a current path towards ground.

The corresponding LED illuminates.

The seven LEDs collectively provide a visual representation of the water level.

---

## 🔔 Buzzer Operation

The buzzer is connected to the first output channel through a 150Ω series resistor.

When the first sensing channel activates, the ULN2003A output sinks current.

This completes the buzzer's electrical path and activates the buzzer, provided an active buzzer is used.

**Important:** In the present schematic, the buzzer is associated with Output 1. Therefore, it activates when the first sensing level is detected, not necessarily when the tank becomes full.

---

## 🧠 Understanding the ULN2003A

The ULN2003A is not a conventional logic IC.

It is a high-voltage, high-current Darlington transistor array.

Each channel contains two NPN transistors connected in a Darlington configuration.

This arrangement provides high current gain, allowing a relatively small input current to control a larger output current.

The device operates as a current-sinking driver.

When an input receives sufficient voltage:

1. The internal Darlington transistor pair switches ON.
2. The corresponding output becomes a low-voltage path towards ground.
3. Current flows from the positive supply through the connected load.
4. The LED illuminates.

When the input is inactive, the output transistor switches OFF.

The output no longer provides the normal current path, and the LED turns OFF.
# ⚙️ Circuit Working Principle

## 1. Water Level Sensing Principle

The circuit operates using the electrical conductivity of water.

It uses eight electrodes:
- One common electrode connected to +9V.
- Seven sensing electrodes positioned at different heights inside the water tank.

When water reaches a particular sensing electrode, the conductive water creates an electrical path between that electrode and the common electrode.

This allows a small current to flow into the corresponding ULN2003A input.

As the water level rises, additional sensing electrodes become active, enabling the circuit to detect seven different water levels.

## 2. ULN2003A – Darlington Transistor Array

The ULN2003A is a seven-channel NPN Darlington transistor array.

It contains seven independent Darlington transistor pairs, allowing low-current input signals to control external loads.

Each input controls its corresponding output:

- IN1 → OUT1
- IN2 → OUT2
- IN3 → OUT3
- IN4 → OUT4
- IN5 → OUT5
- IN6 → OUT6
- IN7 → OUT7

When an input receives sufficient current, its internal Darlington transistor pair switches ON.

The corresponding output becomes a current-sinking path towards ground.

## 3. LED Indication and Current Limiting

Seven LEDs are connected to the ULN2003A outputs through individual 470Ω resistors.

The LEDs share a common positive supply.

When a particular ULN2003A channel activates, current flows through the corresponding LED and resistor towards ground.

The resistor limits the LED current and protects the LED from excessive current.

The circuit provides cumulative indication. For example, when water reaches Level 5, the first five LEDs should illuminate.

## 4. Buzzer Operation

A buzzer is connected to ULN2003A Output 1 through a 150Ω series resistor.

When the first sensing electrode detects water, Output 1 switches ON, completing the buzzer's current path.

The buzzer then produces an audible indication, provided it is compatible with the supply voltage and current.

**Note:** In the current schematic, the buzzer activates at Level 1 rather than at the full-tank level.

## 5. Power Supply and COM Pin

The circuit uses a 9V DC battery.

- Battery positive supplies the common sensing electrode and output loads.
- Battery negative connects to ULN2003A GND (Pin 8).
- ULN2003A COM (Pin 9) connects to +9V.

The COM pin provides a common connection for the IC's internal protection diodes, which help protect the output transistors when switching inductive loads such as relays and motors.

## 6. Complete Operating Sequence

1. The common electrode receives +9V.
2. Water rises and contacts the sensing electrodes.
3. Conductive water establishes an electrical path between the common electrode and immersed sensing electrodes.
4. The corresponding ULN2003A inputs receive current.
5. Internal Darlington transistor pairs activate.
6. The corresponding outputs sink current towards ground.
7. The associated LEDs illuminate.
8. The buzzer activates when its associated channel is triggered.

## 7. Technical Considerations

- Water conductivity varies depending on dissolved minerals and impurities.
- Distilled or low-conductivity water may not provide reliable sensing.
- Continuous DC excitation can cause electrode corrosion over time.
- Floating sensing inputs may require external biasing resistors.
- The buzzer's voltage and current ratings must be verified.
- The 9V power source must support the combined load current.

## 8. Future Improvements

Possible improvements for future versions include:

- AC-based electrode sensing to reduce corrosion.
- Improved input signal conditioning.
- Full-tank buzzer alarm.
- Adjustable sensing sensitivity.
- Custom PCB development.
- ESP32 integration for wireless water-level monitoring.
- Automatic water pump control.

---

### Conclusion

This project demonstrates the practical application of electrical conductivity sensing and Darlington transistor switching.

By combining water-level electrodes with the ULN2003A driver IC, the circuit provides a simple seven-level visual monitoring system with an additional audible indication.

It serves as an educational example of sensor interfacing, current-sinking configurations, transistor arrays and fundamental analog electronics.
---

## 🖥️ Design Software

This circuit schematic was developed using:

**KiCad EDA**

KiCad was used for:
- Electronic schematic design.
- Component placement.
- Electrical connections.
- Circuit organization.
- Schematic documentation.

---

## 📂 Repository Contents

| Directory/File | Description |
|---|---|
| Schematic/ | Original KiCad schematic and project files |
| Images/ | Circuit design screenshots |
| Documentation/ | Additional project documentation |
| README.md | Complete project explanation |

---

## ⚠️ Design Considerations

- Water conductivity depends on the concentration of dissolved minerals.
- Pure or distilled water may not provide sufficient conductivity.
- Electrode material affects long-term reliability.
- Continuous DC current through sensing electrodes can cause electrochemical corrosion.
- The buzzer must be selected according to the available supply voltage and current.
- The 9V battery must be capable of supplying the combined load current.
- Proper testing is necessary before installing the circuit in an actual water tank.

The current schematic represents an educational prototype design. Additional testing and circuit improvements may be necessary for reliable long-term operation.

---

## 🚀 Possible Future Improvements

- PCB design and fabrication.
- Adjustable water conductivity sensitivity.
- Electrode corrosion reduction using AC or pulsed sensing.
- Full-tank alarm configuration.
- Microcontroller-based monitoring.
- ESP32 integration for Wi-Fi water-level monitoring.
- Mobile dashboard and remote notifications.
- Automatic water pump control.

---

## 👨‍💻 Author

**Srijan Das**

Electronics & Communication Engineering Student

Project Category: Analog Electronics / Circuit Design

Designed using KiCad EDA.

---

## 📜 License

This project is shared for educational and learning purposes.

Refer to the repository LICENSE file for usage and redistribution permissions.
