# AQIX

<!-- ditronix-project-overview -->
AQIX combines CO₂, temperature, humidity, pressure and light sensing in a compact ESP32-C6 environmental-monitoring board.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Code docs](https://docs.ditronix.net/code/AQIX-Air-Quality-Monitor-IoT-Weather-Station/) · [FAQ](https://docs.ditronix.net/projects/aqix/FAQ) · [Board devices](https://docs.ditronix.net/projects/aqix/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/aqix/Updates) · [Discussions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Air quality | SCD40 or SCD41 CO₂ sensor variants. |
| Weather | BME280 temperature, humidity and pressure sensor. |
| Light | Ambient light sensor. |
| Connectivity | ESP32-C6 wireless MCU and USB-C development interface. |
| Expansion | OneWire, I²C display/sensor connections and a FET output. |
<!-- /ditronix-project-at-a-glance -->

**New version of AQIX released**

![AQIX ESP32-C6](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/AQIX%20Features.png)

**Original AQIX ESP32-C3**

AQIX is a compact, self-contained CO2 Air Quality Sensor with the addition of a range of Barometric Weather Sensors.

Based on the new Espressif ESP32C3 Mini, which has both Wi-Fi and BT, the AQIX SDK board is provided with onboard Battery Holder or External DC Input.

Interface for programming, and development, is thought a standard Type C USB, into the onboard UART and ESP32C3, so making development and use, completely self-contained.

Using the provided I2C interface, an OLED display can be plugged directly into the board, if required, for local monitoring and status information.

Opensource IBEM Firmware is provided on our GitHub, using the standard PlatformIO platform. This monitors Barometric Pressure, Temperature, Humidity, Light Level and CO2 Air Quality information, which can then be sent to your Home Automation, or cloud service, via provided MQTT or Domoticz etc., as standard.

![AQIX-ESPESP32C3-1-N4-SDK](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/Archived%20AQIX%20C3/AQIX%20ESP32C3-1%20SDK%20Board.jpg)

![AQIX-ESPESP32C3-1-N4-SDK-Kit](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/Archived%20AQIX%20C3/AQIX%20ESP32C3-1%20SDK%20Kit.jpg)


![AQIX-ESPESP32C3-1U-N4-SDK 3D PROTO](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/Archived%20AQIX%20C3/AQIX-ESPESP32C3-1U-N4-SDK%20v1.2409.100-PROTO_PCA_top.png)

![AQIX ESP32-C3 PCB top side](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/Archived%20AQIX%20C3/AQIX-ESPESP32C3-1-N4-SDK%20v1.2409.100-PROTO_PCA_top.png)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.


[Graphical board diagram and printable PDF](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Interfaces-Diagram) · [Schematic diagrams](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIX-Schematics)
