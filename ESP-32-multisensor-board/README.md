Multi-Sensor Board with ESP32-S3

A compact, battery-powered multi-sensor development board built around the ESP32-S3-MINI-1 wireless module. Designed in KiCad 10.0, the board integrates onboard environmental, inertial, optical, and Time-of-Flight (ToF) sensors alongside USB-C, Li-Ion battery charging and PowerPath management IC.

Hardware Architecture

1. Microcontroller (mcu_sheet.kicad_sch)

• SoC Module: U1 — Espressif ESP32-S3-MINI-1 (Wi-Fi 802.11b/g/n + Bluetooth LE, 3.3 V)
• USB Interface: Native USB 2.0 Full-Speed (USB_D+ / USB_D- on IO20 / IO19) routed through ESD protection for programming and debugging.
• Reset & Boot: Hardware button (SW1) with R4/C6 RC delay circuit on EN, plus series resistor R3 on IO0.
• Decoupling: 10 µF (C1) and 100 nF (C2) bulk/bypass capacitors on the 3V3 supply rail.

2. Power Management & USB-C (pwr_sheet.kicad_sch)

• USB-C Receptacle (J1): TYPE-C-31-M-12 with dual 5.1 kΩ CC pull-down resistors (R1, R2) for 5 V UFP power negotiation and L1/C3 input filtering.
• ESD Protection (U5): USBLC6-2SC6 low-capacitance TVS diode array protecting VBUS, USB_D+, and USB_D-.
• Battery Charger & PowerPath (U6): Analog Devices LTC4055 USB Power Controller and 4.2 V Li-Ion charger with screw terminal battery input (J5), charge status LED (D1 + R8), 10 kΩ NTC divider (R9, R10), and PROG/CLPROG resistors (R5, R6).
• 3.3 V Regulator (U2): Diodes Inc. AP2112K-3.3 600 mA LDO converting LDO_in (USB 5 V or Li-Ion battery) to the system +3.3V rail.

3. Onboard Sensors (sensors_sheet.kicad_sch)

• Environmental Sensor (U4): Bosch BME280 (Temperature, Humidity, Barometric Pressure) over SPI.
• Inertial Measurement Unit (U3): STMicroelectronics LSM6DS3 (3D Accelerometer + 3D Gyroscope) over SPI.
• Time-of-Flight Distance Sensor (U7): STMicroelectronics VL53L0X (VL53L0CXV0DH1, up to 2 m ranging) over I²C with hardware shutdown (XSHUT) and interrupt (GPIO1) control.
• Ambient Light Sensor (U8): Lite-On LTR-303ALS-01 (0.01 to 64k lux) over I²C with interrupt output.

Pinout & Peripheral Mapping


SPI Bus (BME280 & LSM6DS3)


Signal	ESP32-S3 Pin	Connected Devices
MCU_CLK
	IO12 (Pin 16)	U4 (SCK), U3 (SCL)
MCU_MOSI
	IO11 (Pin 15)	U4 (SDI), U3 (SDA)
MCU_MISO
	IO13 (Pin 17)	U4 (SDO), U3 (SDO/SA0)
BME_SPI_CS
	IO35 (Pin 31)	U4 (CSB)
IMU_SPI_CS
	IO36 (Pin 32)	U3 (CS)
IMU_INT_PIN
	IO34 (Pin 29)	U3 (INT1)


I²C Bus (VL53L0X & LTR-303ALS-01)


Signal	ESP32-S3 Pin	Connected Devices
MCU_I2C_SDA
	IO8 (Pin 12)	U7 (SDA), U8 (SDA)
MCU_I2C_SCL
	IO9 (Pin 13)	U7 (SCL), U8 (SCL)
TOF_INT_PIN
	IO5 (Pin 9)	U7 (GPIO1)
TOF_SHUT_PIN
	IO6 (Pin 10)	U7 (XSHUT, 10 kΩ pull-up R11)
LED_Sensor_INT
	IO37 (Pin 33)	U8 (INT)


External Headers (J2 & J4)

• External UART Port (J2 — 1x4 Header): +3.3V, UART_RX (RXD0), UART_TX (TXD0), GND.
• Expansion Header (J4 — 1x10 Header): +5V, +3.3V (x2), GPIO/PWM2 (IO1), PWM1 (IO4), GPIO04 (IO3), GPIO03 (IO2), GPIO02 (IO10), GND (x2).

PCB Layout & Routing (In Progress)


Board Specifications


Parameter	Specification
Board Dimensions
	TBD mm x TBD mm
Layer Count
	2-Layer / 4-Layer (TBD)
Board Thickness
	1.6 mm
Copper Weight
	1 oz (35 µm)
Surface Finish
	HASL / ENIG (TBD)
Min Trace / Space
	TBD mm / TBD mm
USB Differential Impedance
	90 Ω differential (USB_D+ / USB_D-)


### Schematic Capture
![Schematic Preview](./images/schmatic.png)

Layout Views
### PCB Layout (Top)
![PCB Layout](./images/pcb_layer.png)

### 3D Render before routing
![PCB Layout](./images/front_layer.png)

### 3D Render after routing
![PCB Layout](./images/routed.png)

Routing & Placement Notes