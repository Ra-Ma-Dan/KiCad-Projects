"# KiCad-Projects" 
KiCad Hardware Projects

Welcome to my central hardware repository! This repository houses custom PCB designs, schematics, and hardware documentation created in KiCad. Each project lives in its own dedicated directory with complete design files, Bills of Materials (BOM), and fabrication outputs.

Repository Structure

Show Code
Download diagram SVG

Projects Index


Project Name	Description	Status	Directory
4-Channel Relay Controller
	Industrial-grade 4-channel relay board with wide-input power (up to 28V), USB interface, and exposed GPIO/UART/I2C headers.	Active / v1.0	`./4-channel-relay-controller`

(More projects coming soon!)

Tools & Workflow

• EDA Software: KiCad (v8.0+)
• Design Standards: Standardized DRC rules, 2-layer / 4-layer stackups, and DFM-ready Gerber exports.
• Included Outputs per Project:
	• Native KiCad project, schematic (.kicad_sch), and PCB layout (.kicad_pcb) files
	• Schematic PDF export
	• Bill of Materials (BOM) & Interactive BOM
	• Fabrication files (Gerbers & Drill files)

How to Use

1. Clone this repository to your local machine:bash
git clone https://github.com
Use code with caution.
2. Navigate into the specific project folder you want to inspect.
3. Open the .kicad_pro file using KiCad.

License

This hardware is released under the [MIT License / CERN-OHL] (update with your preferred license). Feel free to use, modify, and build upon these designs!