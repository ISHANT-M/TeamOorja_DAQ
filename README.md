# Team Oorja - DAQ System

## Overview
Welcome to the Data Acquisition (DAQ) repository for **Team Oorja**. This project contains the electronics and telemetry codebase developed for our custom go-kart competing in the **Go Kart Design Challenge SEASON_13 🥈 (GKDC-2026)**. 

The DAQ system is responsible for the real-time monitoring of critical vehicle parameters, ensuring the kart operates safely and at peak performance on the track.

<img width="633" height="477" alt="Screenshot 2026-03-11 at 4 24 42 PM" src="https://github.com/user-attachments/assets/45299b93-31a2-42cd-a16c-d1bc85feb417" />


## Project Structure & Versions
This repository tracks the evolution of our telemetry system across different development stages:

* **`telemetry v1`**: The initial prototype of our wireless data transmission system. It contains the code for reading all sensor data and transmitting then in real time using LoRa. it contains custom ddesigned UI for driver instrumentation pannel. 
* **`telemetry v2`**: The optimized and finalized telemetry implementation. This version features improved data packet structuring, higher transmission reliability, and better overall performance for race-day conditions. we stripped some features to increase overall performance and reliablity during endurance round where only speed and rpm were important data points. It also contains simpler version of Instrumentation pannel UI for more readiblity.
* **`innovation_gkdc`**: Contains specialized ppt developed specifically for the GKDC'26 innovation round. (SECURED 1st position in Innovation 🥇)

## Hardware Architecture
Our telemetry setup utilizes a split transmitter-receiver architecture to beam live data from the kart to the pit crew:

* **Transmitter (On-board the Kart): Teensy 4.1**
  The Teensy 4.1 acts as the primary data acquisition unit. Because of its high processing speed, it easily handles high-frequency data ingestion from the kart's sensors (like RPM and voltage) and handles the wireless transmission of that data.

* **Receiver (Pit-wall Station): ESP32**
  Acting as the ground station, the ESP32 receives the wireless telemetry packets from the kart. It processes the incoming data stream so the team can monitor the kart's health and performance in real-time.

## How to Use
1. Clone the repository: 
   `git clone https://github.com/ISHANT-M/TeamOorja_DAQ.git`
2. Navigate to the desired version folder (e.g., `telemetry v2`).
3. **For the Kart:** Open the transmitter code and flash it to the Teensy 4.1 using the Arduino IDE or PlatformIO (ensure the Teensyduino add-on is installed).
4. **For the Pit:** Open the receiver code and flash it to the ESP32 (ensure the ESP32 board package is installed).
5. Ensure your hardware matches the pinout definitions specified at the top of the source files.
6. Run recv_save.py to see data in real time as well as save it in csv format locally on your pc. (only in v2)

---
*Developed by Ishant Mehndiratta for Team Oorja.*
