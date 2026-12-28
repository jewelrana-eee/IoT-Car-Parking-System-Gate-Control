<div align="center">

# IoT Based Smart Car Parking System with Automated Gate Control

An ESP32 parking system that controls the gate, tracks four slots and shows everything on a web dashboard.

<img src="Hardware_Images/Front_View.jpg" width="420" alt="Front view of the parking model">

[Overview](#system-overview) · [Features](#features) · [Block Diagram](#block-diagram) · [Hardware](#hardware) · [Working](#working-principle) · [Gallery](#hardware-gallery) · [Videos](#project-videos) · [Setup](#getting-started) · [Author](#author)

</div>

---

## System Overview

This project automates a four-slot car park using an **ESP32**. Sensors detect cars at the gate and in each slot, a servo opens the gate, and an OLED display shows the parking status. The ESP32 creates its own Wi-Fi network, so the dashboard works from a phone or computer without internet.

## Features

<table align="center">
<tr><th width="250" align="center">Feature</th><th width="600" align="center">Description</th></tr>
<tr><td align="left"><b>Automatic Gate</b></td><td align="left">Opens when a car arrives and closes after it passes the gate.</td></tr>
<tr><td align="left"><b>Live Slot Status</b></td><td align="left">Four IR sensors show which slots are free or occupied.</td></tr>
<tr><td align="left"><b>Slot Guidance</b></td><td align="left">Left or right LED guides the driver to a free slot.</td></tr>
<tr><td align="left"><b>Illegal Entry Alert</b></td><td align="left">Warns if a slot is occupied without a valid gate entry.</td></tr>
<tr><td align="left"><b>Parking Full Warning</b></td><td align="left">Keeps the gate closed and sounds the buzzer when no slot is free.</td></tr>
<tr><td align="left"><b>Reserve and Maintenance</b></td><td align="left">Any slot can be blocked from the dashboard.</td></tr>
<tr><td align="left"><b>Manual Gate Control</b></td><td align="left">Open or close the gate from the dashboard; auto mode returns in 10 seconds.</td></tr>
<tr><td align="left"><b>Activity Log</b></td><td align="left">Shows recent entries, exits and alerts.</td></tr>
</table>

## Block Diagram

<div align="center">
<img src="Circuit_Diagram/Block_Diagram.png" width="100%" alt="Block diagram">
</div>

**Blue arrows** show signals and **orange arrows** show power. A double arrow means data moves both ways.

## Hardware

### Required Components

<table align="center">
<tr><th width="300" align="center">Component</th><th width="80" align="center">Qty</th><th width="520" align="center">Purpose</th></tr>
<tr><td align="left">ESP32 DevKit V1 (30-pin)</td><td align="center">1</td><td align="left">Controls the system and hosts the web dashboard</td></tr>
<tr><td align="left">IR sensor module</td><td align="center">5</td><td align="left">Four for the slots and one for the gate</td></tr>
<tr><td align="left">HC-SR04 ultrasonic sensor</td><td align="center">1</td><td align="left">Detects a car waiting at the entry gate</td></tr>
<tr><td align="left">Servo motor</td><td align="center">1</td><td align="left">Moves the gate barrier up and down</td></tr>
<tr><td align="left">OLED display (128x64, I2C)</td><td align="center">1</td><td align="left">Shows slot status, gate status and messages</td></tr>
<tr><td align="left">Buzzer</td><td align="center">1</td><td align="left">Gives different sounds for different events</td></tr>
<tr><td align="left">Electrolytic capacitor</td><td align="center">2</td><td align="left">Smooths voltage drops in the power supply</td></tr>
<tr><td align="left">Power switch</td><td align="center">1</td><td align="left">Turns the system on or off</td></tr>
<tr><td align="left">LED</td><td align="center">2</td><td align="left">Indicates the left or right parking side</td></tr>
<tr><td align="left">220 ohm resistor</td><td align="center">2</td><td align="left">Limits the LED current</td></tr>
<tr><td align="left">18650 Li-ion cell (3S)</td><td align="center">3</td><td align="left">Rechargeable power source for the system</td></tr>
<tr><td align="left">LM2596 buck converter</td><td align="center">1</td><td align="left">Steps battery voltage down to a stable 5V</td></tr>
</table>

### Pin Mapping

<table align="center">
<tr><th width="380" align="center">Part</th><th width="220" align="center">GPIO</th><th width="300" align="center">Direction</th></tr>
<tr><td align="left">Slot 1, 2, 3, 4 IR</td><td align="center">34, 35, 33, 25</td><td align="left">Input</td></tr>
<tr><td align="left">Gate IR</td><td align="center">32</td><td align="left">Input</td></tr>
<tr><td align="left">Ultrasonic Trig</td><td align="center">26</td><td align="left">Output</td></tr>
<tr><td align="left">Ultrasonic Echo</td><td align="center">27</td><td align="left">Input</td></tr>
<tr><td align="left">Gate Servo</td><td align="center">13</td><td align="left">Output (PWM)</td></tr>
<tr><td align="left">OLED SDA, SCL</td><td align="center">21, 22</td><td align="left">I2C</td></tr>
<tr><td align="left">Left, Right LED</td><td align="center">18, 19</td><td align="left">Output</td></tr>
<tr><td align="left">Buzzer</td><td align="center">23</td><td align="left">Output</td></tr>
</table>

### Circuit Diagram

<div align="center">
<img src="Circuit_Diagram/Proteus_Circuit.png" width="100%" alt="Circuit diagram">
</div>

## Working Principle

- **Power:** A 3S 18650 battery supplies the LM2596, which steps the voltage down to 5V for the system.
- **Entry:** When the ultrasonic sensor finds a car within 8 cm and a slot is free, the gate opens and the display shows the suggested slot.
- **Confirmation:** The gate IR sensor confirms that the car has passed, then the gate closes. If no car passes in 12 seconds, it closes on its own.
- **Parking:** The slot IR sensor marks the slot as occupied.
- **Exit:** After a car leaves its slot and reaches the gate IR sensor, the gate opens and the car count goes down.
- **Illegal entry:** A slot filled without a gate entry, or a reserved slot being used, triggers a buzzer and display alert.
- **Full parking:** If a car arrives when no slot is free, the gate stays closed and a warning sounds.

## Hardware Gallery

<table align="center">
<tr><th align="center">Top View</th><th align="center">Empty Slot View</th></tr>
<tr><td align="center"><img src="Hardware_Images/Top_View.jpg" width="100%" alt="Top View"></td><td align="center"><img src="Hardware_Images/Empty_Slot_View.jpg" width="100%" alt="Empty Slot View"></td></tr>
<tr><th align="center">Entry Gate View</th><th align="center">Slot View</th></tr>
<tr><td align="center"><img src="Hardware_Images/Entry_Gate_View.jpg" width="100%" alt="Entry Gate View"></td><td align="center"><img src="Hardware_Images/Slot_View.jpg" width="100%" alt="Slot View"></td></tr>
<tr><th align="center">Control Board View</th><th align="center">Sensor View</th></tr>
<tr><td align="center"><img src="Hardware_Images/Control_Board_View.jpg" width="100%" alt="Control Board View"></td><td align="center"><img src="Hardware_Images/Sensor_View.jpg" width="100%" alt="Sensor View"></td></tr>
</table>

## Dashboard

<table align="center">
<tr><th align="center">All Slots Free</th><th align="center">Illegal Entry Alert</th></tr>
<tr><td align="center"><img src="Dashboard/Dashboard.png" width="100%" alt="All slots free"></td><td align="center"><img src="Dashboard/Dashboard_Illegal_Entry.png" width="100%" alt="Illegal entry"></td></tr>
</table>

## Project Videos

<table align="center">
<tr><th align="center">Project Demonstration</th></tr>
<tr><td align="center"><a href="https://drive.google.com/file/d/1-A1ZA74yb-EGgbc5nu4BIHDurdadyfyV/view?usp=drivesdk">▶ Watch Video</a></td></tr>
</table>

## Getting Started

1. Install the ESP32 board package in Arduino IDE.
2. Install the libraries `Adafruit GFX`, `Adafruit SSD1306` and `ESP32Servo`.
3. In `Parking_System.ino`, set your own hotspot password.
4. Upload `Parking_System.ino`.
5. Join the `Parking System` Wi-Fi and open `http://192.168.4.1`.

## Project Documentation

📄 [**Project Description (PDF)**](Documentation/Project_Description.pdf)

## Author

<div align="center">

### Md. Jewel Rana
Electrical and Electronic Engineering<br>
Daffodil International University

[GitHub](https://github.com/jewelrana-eee) · [LinkedIn](https://www.linkedin.com/in/md-jewel-rana1/)

</div>
