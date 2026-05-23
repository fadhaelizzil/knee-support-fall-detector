# KNEESENS: Knee Support with Wireless Fall Detector for Elderly People

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-NodeMCU%20%7C%20ESP8266-blue?style=for-the-badge&logo=espressif" alt="Hardware">
  <img src="https://img.shields.io/badge/Sensor-MPU6050%20Gyro%20%26%20Accel-lightgrey?style=for-the-badge" alt="Sensor">
  <img src="https://img.shields.io/badge/Software-Arduino%20IDE%20%7C%20IFTTT-orange?style=for-the-badge&logo=arduino" alt="Software">
  <img src="https://img.shields.io/badge/Award-Silver%20Medal%20(International)-white?style=for-the-badge" alt="Award">
  <img src="https://img.shields.io/badge/Cost-~Rp200k%20($13%20USD)-pink?style=for-the-badge" alt="Cost">
  <img src="https://img.shields.io/badge/SDG-No.%203%20Good%20Health%20%26%20Well--being-green?style=for-the-badge" alt="SDG">
</p>

## 🏆 Achievement
* **Silver Medal** at the International Young Inventors Award (IYIA) 2023.
* **Lead Hardware Engineer & Coder:** Muhammad Fadhael Izzil Haq.

## 📝 Overview
This repository contains the source code and documentation for **KNEESENS**, an innovative, **low-cost (~Rp200,000)** IoT-based knee support system equipped with a wireless fall detector designed to enhance eldercare and reduce response times during emergency accidents.

> 📢 **Portfolio Note:** This project was developed in June 2023 as part of the International Young Inventors competition. I'm publishing it here for my college application portfolio documentation.

According to data from the World Health Organization (WHO), falling is one of the highest safety risks for elderly people, affecting roughly 28–35% of individuals aged 65 and above annually. Many senior citizens also cope with chronic knee problems that require orthopedic support in their daily lives.

KNEESENS tackles both challenges simultaneously by combining a physical wearable knee support sleeve with an embedded telemetry hardware system. By tracking real-time movement dynamics over Wi-Fi, KNEESENS monitors physical balance and automatically pushes immediate emergency alerts to family members or caregivers the instant a slip or fall incident occurs.

### Key Features
* **Real-time Fall Detection:** Leverages precise accelerometer and gyroscope coordinate mapping to identify instant changes in posture and unexpected vertical acceleration.
* **Wireless Push Notifications:** Automatically translates detected impact values into triggers sent over Wi-Fi directly to the caregiver’s smartphone.
* **Integrated Wearable Support:** Blends safety technology directly onto standard knee supports, tracking safety conditions without disturbing the user’s mobility.
* **Cost-Efficient Build:** Entirely constructed as a fully functioning IoT prototype for roughly Rp200,000 (~$13 USD), proving that high-end eldercare safeguards can be achieved on a strict budget.

---

## 🛠️ System Architecture & Logic

The system systematically evaluates continuous sensor inputs to cross-reference real-time threshold metrics:

| Scenario | MPU6050 Dynamics Status | System Status | Action / Output |
| :--- | :---: | :---: | :--- |
| **1. Normal Movement** | ✅ Within Safe Thresholds | **SAFE** | System loops diagnostics continuously; no action required. |
| **2. Impact / Sudden Change**| ⚠️ Threshold Breach | **PROCESSING** | Hardware reads sudden change in vertical acceleration ($a_z$). |
| **3. Fall Confirmed** | 🚨 Sudden Dynamic Collapse | **FALL DETECTED** | Sends an immediate HTTP web request payload via Wi-Fi. |
| **4. Remote Alerting** | 📱 Cloud Automation Triggered | **NOTIFICATION** | Caregiver receives a push notification ("Your family has fallen! Quickly help him."). |

---

### System Flowchart
<img width="500" height="223" alt="Screenshot 2026-05-23 193140" src="https://github.com/user-attachments/assets/bf1e4f7d-62b8-416b-b7eb-a8a46f0c5352" />

---

## 🔌 Hardware Components

* **Microcontroller:** NodeMCU ESP8266 (Integrated Wi-Fi module)
* **Motion Sensors:** MPU6050 Module (3-axis accelerometer & 3-axis gyroscope)
* **Power Infrastructure:** * 3.7V Lithium Battery (18650 cell)
  * 5V Battery Shield (Steps up the native 3.7V current to meet NodeMCU's stable 5V input demands)
* **Wearable Unit:** Standard orthopedic knee support sleeve

---

## 💻 Software Integration

* **Firmware Platform:** Arduino IDE (C/C++ Scripting architecture)
* **Cloud Middleware:** **IFTTT (If This Then That)** Webhook architecture setup:
  * **IF (Trigger):** Receives a web request parsed from the NodeMCU client payload.
  * **THEN (Action):** Forwards a direct push notification straight to connected mobile devices.

---

## 🚀 Getting Started

### Prerequisites
1. Install the latest **Arduino IDE** software.
2. Append the ESP8266 board profiles inside your Arduino IDE preferences menu.
3. Install the standard **MPU6050** and **Adafruit Unified Sensor** master libraries.
4. Open a free profile on **IFTTT** and construct a Webhooks Applet linking incoming requests to your smartphone app notifications.

### Installation & Deployment
1. Clone this repository locally:
   ```bash
   git clone [https://github.com/fadhaelizzil/knee-support-fall-detector.git](https://github.com/fadhaelizzil/knee-support-fall-detector.git)
2. Open the primary .ino source file from the repository inside the Arduino IDE environment.
3. Locate the credential fields and change the placeholders to match your network properties:
   * const char* ssid = "YOUR_WIFI_SSID";
   * const char* password = "YOUR_WIFI_PASSWORD";
   * const char* ifttt_key = "YOUR_IFTTT_WEBHOOK_KEY";
4. Verify your code parameters, hook up the hardware rig using a Micro-USB link, and flash the compiled binary sketch directly onto your NodeMCU hardware.
5. Securely house the breadboard layout inside an insulated protective casing and align it securely onto the wearable knee support apparatus.
