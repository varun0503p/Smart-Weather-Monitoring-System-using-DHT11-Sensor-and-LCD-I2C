# Arduino Weather Station using DHT11 and I2C LCD

## Overview
This project implements a simple weather monitoring system using the DHT11 temperature and humidity sensor with an Arduino board. The measured values are displayed in real time on a 16x2 I2C LCD display and also printed to the Serial Monitor.

The system continuously monitors environmental conditions and provides temperature, humidity, and heat index values.

---

## Features
- Real-time temperature monitoring
- Real-time humidity monitoring
- Heat index calculation
- 16x2 I2C LCD display output
- Serial Monitor logging
- Sensor error detection
- Easy hardware interfacing

---

## Components Required

- Arduino Uno/Nano
- DHT11 Temperature and Humidity Sensor
- 16x2 LCD with I2C Module
- Jumper Wires
- Breadboard
- USB Cable

---

## Software Requirements

- Arduino IDE
- DHT Sensor Library
- LiquidCrystal_I2C Library

---

## Circuit Connections

### DHT11 Connections

| DHT11 Pin | Arduino Pin |
|----------|----------|
| VCC | 5V |
| GND | GND |
| DATA | Pin 2 |

### LCD I2C Connections

| LCD Pin | Arduino Pin |
|--------|--------|
| VCC | 5V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

---

## Working Principle

1. DHT11 sensor measures temperature and humidity.
2. Arduino reads sensor values periodically.
3. Temperature and humidity values are processed.
4. Heat index is calculated.
5. Results are displayed on LCD.
6. Sensor readings are printed to Serial Monitor.

---

## Output Parameters

- Temperature (°C)
- Humidity (%)
- Heat Index (°C)

---

## Installation Steps

1. Install Arduino IDE
2. Install required libraries:
   - DHT Sensor Library
   - LiquidCrystal_I2C Library
3. Connect components according to circuit diagram
4. Upload the code to Arduino
5. Open Serial Monitor at 9600 baud
6. Observe readings on LCD display

---

## Error Handling

The system checks sensor status continuously.

If sensor failure occurs:

- LCD displays:
  Sensor Error!
  Check wiring!

- Serial Monitor displays debugging information

---

## Applications

- Weather Monitoring
- Smart Homes
- Greenhouse Monitoring
- Environmental Monitoring
- IoT Projects
- Educational Projects

---

## Future Improvements

- Add WiFi support using ESP8266
- Upload data to cloud
- Mobile application integration
- Data logging
- Add more sensors

---


