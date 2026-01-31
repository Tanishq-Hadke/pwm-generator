# Pulse Width Modulation (PWM) – FPGA Design using Vivado

This repository contains the design and implementation of a **Pulse Width Modulation (PWM)** generator using **Verilog HDL** in **Xilinx Vivado**.  
The project demonstrates how PWM is generated on an FPGA for control applications such as motor speed control and LED brightness control.

---

## 📌 Overview

Pulse Width Modulation (PWM) is a technique used to control the average power delivered to a load by varying the duty cycle of a digital signal while keeping the frequency constant.

This design generates a PWM signal by comparing a counter value with a programmable duty cycle value.

---

## ⚙️ Features

- PWM signal generation using counter-based method
- Programmable duty cycle
- Fixed or configurable PWM frequency
- Synchronous design
- Active-high reset
- Synthesizable Verilog code
- Suitable for FPGA implementation using Vivado

---

## 🔌 PWM Signals

| Signal | Direction | Description |
|------|-----------|-------------|
| clk  | Input  | System clock |
| rst  | Input  | Active-high reset |
| duty | Input  | Duty cycle control value |
| pwm  | Output | PWM output signal |

---

## 📐 PWM Parameters

- **Duty Cycle Range:** 0% to 100%
- **Resolution:** Depends on counter width
- **Frequency:** Derived from system clock and counter size

---

## 🛠️ Tools Used

- **Xilinx Vivado**
- **Verilog HDL**
- **Basys 3 / Artix-7 FPGA**

---

## 🧪 Simulation

The PWM output is verified using simulation to ensure:
- Correct duty cycle variation
- Stable frequency
- Proper reset behavior

Simulation can be performed using the **Vivado Simulator**.

---
