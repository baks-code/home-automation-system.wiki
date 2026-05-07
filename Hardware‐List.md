# Hardware Components

Below is the complete list of hardware used to build InteliSec.

| Component | Quantity | Purpose |
|-----------|----------|---------|
| Raspberry Pi 2 | 1 | Main server + GPIO controller |
| 8MP Raspberry Pi Camera (V2) | 1 | High‑resolution image capture |
| PIR Sensor (HC‑SR501) | 1 | Motion detection trigger |
| DHT22 Sensor | 1 | Temperature & humidity measurement |
| 5V Relay module | 1 | Switches LED strip on/off |
| LED strip lights (5V or 12V with external supply) | 1 | Controlled lighting |
| Reed switch (magnetic contact) | 1 | Door open/close detection |
| Jumper wires (M/F, F/F) | ~10 | GPIO connections |
| Micro‑USB power supply (for Pi) | 1 | Power |
| (Optional) External 12V supply for LED strip | 1 | If LED strip requires >5V |

![Hardware assembled](https://raw.githubusercontent.com/yourusername/yourrepo/main/docs/images/hardware_photo.jpg)

## GPIO Pin Connections (Example)

| Component | GPIO Pin (BCM) | Physical Pin |
|-----------|---------------|--------------|
| Relay (IN) | GPIO 17 | Pin 11 |
| PIR (OUT) | GPIO 23 | Pin 16 |
| Reed switch | GPIO 24 (pull‑up) | Pin 18 |
| DHT22 (DATA) | GPIO 4 | Pin 7 |
| Camera | CSI port | – |

> **Note:** Adjust pin numbers based on your actual wiring. Update the [Wiring Diagram](Wiring-Diagram) page accordingly.