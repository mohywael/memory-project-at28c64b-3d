# Memory Project — AT28C64B EEPROM Burner & 00–63 Display 3D Interactive Workstation

An interactive single-file 3D hardware workstation built with **Three.js (r128)** and `OrbitControls` simulating an AT28C64B EEPROM programming and display setup:

- **Station A — AT28C64B EEPROM Burner (TommyPROM / Memory Project):** Arduino Nano V3.0, dual non-cascaded 74HC595 shift registers (`U1`/`U2`), Textool 28-pin ZIF socket, and 10kΩ pull-ups.
- **Station B — 00–63 LUT Display Circuit:** 6-way DIP switch, AT28C64B EEPROM, dual SN74LS47N decoders (`U3`/`U4`), 14 × 330Ω resistors, and dual 5161BS 7-segment displays.

## Usage

Open `index.html` in a modern web browser (internet access is required for the Three.js r128 CDN scripts), or serve it with GitHub Pages.
