# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/92d405062270253fc84505afc9d070ea8508377d/Datasheets%20and%20Information/Diagrams/aqix-Board-Devices-and-Interfaces-1.2603.102-r2.pdf?v=e70c73a6963067ce" target="_blank" rel="noopener noreferrer">Printable PDF — AQIX — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/92d405062270253fc84505afc9d070ea8508377d/Datasheets%20and%20Information/Diagrams/aqix-Board-Devices-and-Interfaces-1.2603.102-r2.png?v=961e937b1efde686" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/92d405062270253fc84505afc9d070ea8508377d/Datasheets%20and%20Information/Diagrams/aqix-Board-Devices-and-Interfaces-1.2603.102-r2.png?v=961e937b1efde686" alt="AQIX board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **AQIX**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **AQIX ESP32C6 SDK v1.2603.102 Schematic.pdf** (1 sheet).

This reference uses the current ESP32-C6 schematic. The Wiki also preserves older ESP32-C3 AQIX material; do not apply that older pin mapping to the C6 board.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| BME280 | Measures relative humidity, barometric pressure, and local sensor temperature. | I2C; BME280 driver |
| SCD40/SCD41 sensor option | Provides CO2 measurements, with temperature and humidity data available through the sensor interface. The fitted sensor determines the model. | I2C; SCD4x-compatible driver and the configuration for the fitted model |
| SFH2440 light sensor | Converts incident light into the analogue light-sensing signal. | MCU ADC input; application scaling and calibration rather than an I2C library |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| Discrete RGB/status LEDs | Provide local firmware and power indications. | Individual GPIO levels or PWM for software-controlled channels; supply LEDs need no driver |

## Interface and component references

- [AQIX ESP32‐C3 Pin Mapping](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIX-ESP32%E2%80%90C3-Pin-Mapping)
- [AQIX ESP32‐C6 Pin Matrix](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIX-ESP32%E2%80%90C6-Pin-Matrix)
- [AQIX Schematics](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIX-Schematics)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
