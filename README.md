# Transformerless Power Supply

A compact two-layer transformerless power supply designed in KiCad. The circuit uses a capacitive dropper, full-wave bridge rectifier, zener protection, filtering, and an LM7805 linear regulator to produce a regulated 5V DC output.

---
## Overview

The circuit accepts an AC input through a screw terminal and uses a capacitive dropper network to limit the input current before rectification. A four-diode bridge rectifier converts the AC waveform into pulsating DC, which is then filtered using electrolytic and ceramic capacitors.

Zener diodes provide voltage protection on the rectified supply, while an LM7805 regulator provides a regulated 5V output. An LED with a current-limiting resistor indicates the presence of the output supply.

---
## Features

- Transformerless AC-to-DC power supply
- Capacitive dropper input stage
- Full-wave bridge rectifier using 4 × 1N4007 diodes
- 1000µF bulk filtering capacitor
- Additional 100nF and 470µF filtering
- Zener diode protection
- LM7805 5V linear regulator
- LED power indicator
- Screw-terminal AC input and DC output
- Two-layer through-hole PCB
- Four mounting holes

---
## Schematic

![Schematic](images/transformerless_psu_sch.png)

---
## PCB Design

### Front

![PCB Front](images/transformerless_psu_front.png)

### Back

![PCB Back](images/transformerless_psu_back.png)

### Front Layout

![Front Layout](images/transformerless_psu_layout_front.png)

### Back Layout

![Back Layout](images/transformerless_psu_layout_back.png)

---
## PCB Specifications

- **PCB Layers:** 2
- **Board Type:** Through-hole
- **Input:** AC
- **Output:** Regulated 5V DC
- **Rectifier:** Full-wave bridge
- **Regulator:** LM7805
- **Filter:** 100nF + 1000µF input filtering, 470µF output filtering
- **Protection:** Zener diodes
- **Indicator:** LED
- **Mounting:** 4 × mounting holes

---
## Design Verification

- Schematic completed and electrically verified
- PCB layout and routing completed
- **ERC:** 0 violations
- **DRC:** 0 violations
- **Unconnected Items:** 0
- 3D model and PCB visualization verified

---
## Software Used

- KiCad 10

---
## Learning Outcomes

- Schematic capture and electrical connectivity
- Component and footprint selection
- Capacitive-dropper power supply topology
- Full-wave bridge rectification
- Through-hole PCB layout
- Component placement and routing
- Power and ground routing
- Electrical Rules Check (ERC)
- Design Rules Check (DRC)
- PCB visualization and 3D inspection
- Basic linear voltage regulation

---
## Safety Warning

> ⚠️ **Safety Warning:** This is a transformerless power-supply topology and does **not provide galvanic isolation** between the input and output. The circuit can therefore present a serious electric-shock hazard when connected to hazardous AC sources.
>
> This project is intended for educational and PCB-design purposes. It should not be connected to mains power or used in a practical application without appropriate electrical safety engineering, isolation, protection, enclosure, and applicable regulatory compliance.

---
## Future Improvements

- Add input fuse and surge protection
- Add additional input protection
- Improve PCB creepage and clearance for the intended input voltage
- Add dedicated test points for input, rectified DC, and regulated 5V
- Improve thermal management for the voltage regulator
- Add reverse-polarity protection at the output
- Add additional filtering and regulation as required by the application

---
## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---
## Author

**Srushti D Hebbar**  [GitHub](https://github.com/Srushti-D-Hebbar)
