ESP32 4-Channel Relay Controller

A compact, versatile ESP32-based 4-Channel Relay Controller PCB designed in KiCad. Built to handle wide-range industrial DC power inputs while providing easy USB programming/power, onboard logic-level regulation, and exposed expansion headers for sensors and external peripherals.

Key Features

• ESP32 Microcontroller: Onboard Wi-Fi & Bluetooth capable MCU for IoT automation, web interfaces, and wireless control.
• 4x Independent Relay Channels: Opto-isolated / transistor-driven relays with flyback protection and individual status LEDs.
• Wide-Range Power Input (Up to 28V): Integrated DC-DC buck converter stepping down 7V–28V DC to a stable 5V rail.
• Dual-Stage Regulation: Onboard 5V-to-3.3V LDO regulator providing clean, low-noise power for the ESP32 and 3.3V peripherals.
• USB Connectivity: Onboard USB port supporting both 5V board power (for bench testing/flashing) and direct ESP32 firmware upload/serial debugging.
• Expansion Headers:
	• 4x Exposed GPIOs for custom inputs, buttons, or external triggers
	• 1x UART Interface (TX, RX, GND)
	• 1x I2C Bus (SDA, SCL, 3.3V, GND) for external sensors or OLED displays

Hardware Architecture & Specifications


Parameter	Specification
Microcontroller
	ESP32 (update with exact module, e.g., ESP32-WROOM-32E / ESP32-S3)
Input Voltage (VIN)
	Up to 28V DC (via screw terminal / barrel jack)
USB Power Input
	5V DC (with reverse-current protection)
Primary Step-Down
	Switching Buck Converter (28V max → 5V)
Logic Regulation
	Linear LDO Regulator (5V → 3.3V)
Relay Channels
	4 Channels (with individual LED indicators)
Exposed Interfaces
	4x GPIO, 1x UART, 1x I2C
PCB Layers
	2-Layer / 4-Layer (update as needed)


Pinout & Interfaces


ESP32 Relay Mapping


Relay	ESP32 GPIO	Notes
Relay 1
	GPIO XX	Active High / Low (update with your pin)
Relay 2
	GPIO XX	Active High / Low (update with your pin)
Relay 3
	GPIO XX	Active High / Low (update with your pin)
Relay 4
	GPIO XX	Active High / Low (update with your pin)


Expansion Header


Pin	Label	Description
1
	3V3	3.3V Regulated Output
2
	GND	Common Ground
3
	SDA	I2C Data Line (3.3V Logic)
4
	SCL	I2C Clock Line (3.3V Logic)
5
	TX	UART Transmit
6
	RX	UART Receive
7–10
	GPIO1–4	General Purpose I/O Pins


### PCB Layout (Top)
![PCB Layout](./images/front.png")

### PCB Layout (Bottom)
![PCB Layout](./images/back.png)

### Schematic Capture
![Schematic Preview](./images/4-channel-relay-sch-pic.png)


Schematic Capture

• Full printable schematic PDF: `./docs/schematic.pdf`

Firmware & Flashing

1. Connect the board to your computer via the onboard USB port (no external 28V supply needed while flashing).
2. Open your project in Arduino IDE, PlatformIO, or ESP-IDF.
3. Select your target ESP32 board and COM port, then click Upload.

Repository Contents

Show Code
Download diagram SVG

Revision History

• v1.0 — Initial release featuring ESP32 MCU, 4 relays, 28V-to-5V buck + 3.3V LDO power tree, USB flashing, and GPIO/UART/I2C headers.