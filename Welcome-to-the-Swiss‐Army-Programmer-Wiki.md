## Introduction
### Swiss-Army Programmer Overview
The Swiss-Army Programmer (SAP) Application streamlines firmware uploading by integrating complex configurations into an automated process.
Developed using C# and Windows Presentation Foundation (WPF), it ensures compatibility across multiple Printed Circuit Boards (PCBs).

## Technician Guide
### Step 1: Launching the Application
1. Power on the **Windows tablet** running the SAP application.
2. Open the **Swiss-Army Programmer** from the desktop or start menu.
3. The main dashboard will display various options for configuration.

### Step 2: Selecting the Product & PCB
1. Locate the **Product dropdown menu** on the interface.
2. Select the desired **product category** from the available options.
3. Choose the correct **Printed Circuit Board (PCB)** configuration using the second dropdown.
4. Confirm selection before proceeding.

### Step 3: USB Microcontroller Interfacing
1. **Connect the programming tool via USB**:
   - **MSP430 PCBs** → Use **MSP-FET Programming Tool**.
   - **Microchip ATMega** → Use **Atmel AVR ISP Mk2 Programming Tool**.
2. Confirm that the device is recognized by the SAP application.
3. Initiate the **firmware flashing process** for the selected microcontroller.
4. Once completed, disconnect the hardware safely.

### Step 4: Uploading Firmware
1. Ensure the correct **product and PCB type** have been selected.
2. Click the **Start button** to initiate the firmware upload process.
3. Monitor the **progress bar** for real-time feedback.
4. If necessary, click **Stop** to halt the upload.
---
## Requirements

### Supported Microcontrollers
- **Texas Instruments** MSP430
- **Microchip** ATmega
- **STMicroelectronics** STM32
- **Texas Instruments** Battery Fuel Gauges

### Required Hardware & Debugging Tools:
- MSP-FET for MSP430 microcontrollers
- Microchip avrispmk2 for Microchip ATmega microcontrollers
- Arduino UNO R3 for Ti Fuel Gauges

### Required Software:
- TI Uniflash for MSP430 microcontrollers
- STM32 Cube Programmer for STM32 microcontrollers
- AVRDUDE for Microchip Atmega microcontrollers
---

## Resources

For full documentation, visit the official Swiss-Army Programmer Wiki:
https://github.com/SensitTechnologies/SAPAPP/wiki
---


