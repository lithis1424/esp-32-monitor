# ESP32 DHT22 Environmental Monitor

A virtual IoT simulation project built on **Wokwi** using an **ESP32** microcontroller and a **DHT22** temperature and humidity sensor.

## Overview
This project reads real-time ambient temperature (°C / °F) and relative humidity (%) data from the DHT22 sensor and outputs the readings via the Serial Monitor.

## Components Used
* **ESP32 DevKit v1**
* **DHT22 Temperature & Humidity Sensor**
* **Jumper Wires**

## Project Files
* `esp32-dht22.zip` – Complete Wokwi simulation archive containing the firmware sketch and circuit diagram (`diagram.json`).

## How to Run
1. Download and extract `esp32-dht22.zip`.
2. Open the project in [Wokwi](https://wokwi.com/) (or PlatformIO / Arduino IDE with the `DHT sensor library` installed).
3. Start the simulation and open the **Serial Monitor** (115200 baud) to view live sensor readings.
