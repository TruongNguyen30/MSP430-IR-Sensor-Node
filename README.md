# MSP430-IR-Sensor-Node
This project is a data acquisition and control system based on the MSP430G2553 microcontroller. It features an ADS1115 (16-bit ADC) for high-precision analog sensor readings (such as UN-18 sensors) and integrates a TSOP1838 IR receiver for remote configuration.

System Specifications:

MCU: TI MSP430G2553 (Low-power microcontroller).

ADC: ADS1115 16-bit ADC via I2C for precision measurements.

Control: TSOP1838 IR Receiver for remote command processing.

Display: Dual 7-segment LED interface.

I/O: Expansion headers for UN-18 sensors and Serial/UART debugging.

## ⚠️ PCB Layout Guidelines (Design Notes)
To ensure measurement accuracy and system safety, please follow these layout rules:

1.  **Analog Signal Integrity:** The distance between the analog signal source (Sensors) and the ADS1115 ADC module must be kept **shorter than 10cm**. Long traces act as antennas and can introduce significant noise into the 16-bit ADC readings.

2.  **High Voltage Isolation & Anti-interference:**
    **DO NOT pour GND polygons (Copper pour)** underneath the 220V AC Relay section. 
    * *Reason:* Removing copper in this area prevents high-voltage AC noise coupling into the low-voltage control logic and ensures proper creepage/clearance for safety.

## 3D VIEW:

<img width="1091" height="603" alt="Screenshot 2025-12-30 153854" src="https://github.com/user-attachments/assets/cd5a0a8f-ddd0-4548-a3c7-8c99fddcfe7e" />

<img width="1074" height="605" alt="Screenshot 2025-12-30 153912" src="https://github.com/user-attachments/assets/9de44a02-7c5a-4947-ab29-fda2995636a0" />

## 2D VIEW:

<img width="1030" height="603" alt="Screenshot 2025-12-30 153930" src="https://github.com/user-attachments/assets/8a4c0259-ad3c-4e54-bae0-b475a569ff91" />

## TOP LAYER:

<img width="1061" height="612" alt="Screenshot 2025-12-30 153947" src="https://github.com/user-attachments/assets/73d0cecc-292f-4e32-be68-70e17f4303d0" />

## BOTTOM LAYER:

<img width="1060" height="610" alt="Screenshot 2025-12-30 154000" src="https://github.com/user-attachments/assets/2277a1d4-f6eb-441d-88cd-0564ae1a51c4" />
