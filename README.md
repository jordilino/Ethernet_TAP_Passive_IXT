# Ethernet TAP IXT

[![Hardware License: CERN-OHL-S v2](https://img.shields.io/badge/Hardware%20License-CERN--OHL--S--v2-blue?style=flat-square)](https://ohwr.org/cern_ohl_s_v2.txt)
[![Documentation License: CC BY-SA 4.0](https://img.shields.io/badge/Docs%20License-CC%20BY--SA%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-sa/4.0/)
<!-- Un cop obtinguis el codi OSHWA, descomenta la línia següent i posa el teu nou UID:
[![OSHWA Certified ES0000XX](https://img.shields.io/badge/OSHWA%20UID-ES0000XX-008080?style=flat-square)](https://certification.oshwa.org/es0000xx.html)
-->

Passive open-source hardware board (v1.0) for non-intrusive physical-layer signal probing on `10BASE-T` and `100BASE-TX` Ethernet links using an oscilloscope and a differential probe, developed for the Telematics Laboratories at UPC (Campus Nord). It provides two inline pass-through RJ45 ports (`J1` and `J2`) and dedicated test headers (`J3`, `J4`) wired directly across the twisted pairs to observe differential waveforms (Manchester and MLT-3 line encodings) in real time without breaking the link.

## Hardware Overview

| Front View | Back View | Lab Test Setup |
| :---: | :---: | :---: |
| ![Ethernet TAP IXT Front](img/Ethernet_TAP_IXT_Front.png) | ![Ethernet TAP IXT Back](img/Ethernet_TAP_IXT_Back.png) | ![Ethernet TAP IXT Test](img/Ethernet_TAP_IXT_Test.png) |

---

## Port Configuration & Pinout

### Inline Ports & Differential Probing Headers
The board establishes a straight-through physical connection between the two inline RJ45 connectors (`J1` and `J2`, labeled `RX <-> TX` on the silkscreen) while exposing the signal lines on central 2.54 mm test headers so a differential oscilloscope probe can clip directly onto the active `TX` (`Pins 1–2`) and `RX` (`Pins 3–6`) twisted pairs:

| RJ45 Pin | Twisted Pair | Signal (`J1` $\leftrightarrow$ `J2`) | Line Encoding (`10M` / `100M`) | Probing Point |
| :---: | :---: | :--- | :--- | :--- |
| **1** | Pair 2 (`+`) | `TX+` | Manchester / MLT-3 (`+`) | Differential Probe (`+`) — Pair A |
| **2** | Pair 2 (`-`) | `TX-` | Manchester / MLT-3 (`-`) | Differential Probe (`-`) — Pair A |
| **3** | Pair 3 (`+`) | `RX+` | Manchester / MLT-3 (`+`) | Differential Probe (`+`) — Pair B |
| **4** | Pair 1 (`+`) | Unused (`10/100M` pass-through) | — | Header Pass-through |
| **5** | Pair 1 (`-`) | Unused (`10/100M` pass-through) | — | Header Pass-through |
| **6** | Pair 3 (`-`) | `RX-` | Manchester / MLT-3 (`-`) | Differential Probe (`-`) — Pair B |
| **7** | Pair 4 (`+`) | Unused (`10/100M` pass-through) | — | Header Pass-through |
| **8** | Pair 4 (`-`) | Unused (`10/100M` pass-through) | — | Header Pass-through |

> **Oscilloscope Measurement Note:** Because Ethernet signals over twisted pair (`10BASE-T` and `100BASE-TX`) are galvanically isolated and balanced differential signals, **always use an active differential probe** connected across the `+` and `-` pins of the same pair (Pins `1–2` or Pins `3–6`). Do **not** connect a standard single-ended oscilloscope ground clip to any Ethernet data line, as this will short one side of the differential pair to earth ground and disrupt the link.

---

## Technical Specifications
- **Hardware Version**: 1.0
- **PCB Dimensions**: 70.16 mm × 21.89 mm
- **Design Software**: KiCad 9.0.3
- **Layer Count**: 2-layer THT (Top Copper / Bottom Copper)
- **Supported Standards**: IEEE 802.3i (`10BASE-T`, 10 Mbps Manchester) & IEEE 802.3u (`100BASE-TX`, 100 Mbps MLT-3)
- **Inline Connectors**: 2× 8P8C RJ45 Female Right-Angle (90°) THT modular jacks (`J1`, `J2`)
- **Probing Headers**: 2.54 mm pitch pin headers for differential oscilloscope probe attachment
- **Power Requirements**: 0 W (100% passive, requires no external power supply)

---

## Repository Structure
```text
Ethernet_TAP_IXT/
├── LICENSE_HARDWARE            # CERN-OHL-S-v2 License
├── LICENSE_DOCUMENTATION       # CC-BY-SA 4.0 License
├── README.md                   # Project documentation
├── img/                        # Project photos & oscilloscope setups
│   ├── Ethernet_TAP_IXT_Front.png
│   ├── Ethernet_TAP_IXT_Back.png
│   └── Ethernet_TAP_IXT_Test.png
├── hardware/                   # KiCad source design files
│   ├── Ethernet_TAP.kicad_pro
│   ├── Ethernet_TAP.kicad_sch
│   ├── Ethernet_TAP.kicad_pcb
│   └── Ethernet_TAP.kicad_dru
├── production/                 # Manufacturing deliverables
│   ├── gerbers/                # Gerber RS-274X files
│   │   ├── Ethernet_TAP-F_Cu.gbr
│   │   ├── Ethernet_TAP-B_Cu.gbr
│   │   ├── Ethernet_TAP-F_Mask.gbr
│   │   ├── Ethernet_TAP-B_Mask.gbr
│   │   ├── Ethernet_TAP-F_Silkscreen.gbr
│   │   ├── Ethernet_TAP-Edge_Cuts.gbr
│   │   └── Ethernet_TAP.drl
│   ├── Ethernet_TAP_BOM.csv
│   └── Ethernet_TAP_Schematic.pdf
```

---

## Bill of Materials (BOM)
| Reference | Qty | Value / Component | Package / Footprint | Description / Part Number |
| :--- | :--- | :--- | :--- | :--- |
| J1, J2 | 2 | RJ45 Female 90° (8P8C) | RJ45_Amphenol_54602-x08_Horizontal | 8P8C Modular Jack, Right-Angle THT (LCSC: `C3S103` / MPN: `N2793A`) |
| J3, J4 | 2 | Pin Header 1x4 (2.54 mm) | PinHeader_1x04_P2.54mm_Vertical | Differential probe test headers for twisted-pair signal probing (`TX±`, `RX±`) |

---

## Acknowledgments & Ordering

Special thanks to **[PCBWay](https://www.pcbway.com/)** for sponsoring and manufacturing the prototypes of this board, supporting open-source hardware and educational tools for the Telematics Laboratories at UPC.

If you would like to manufacture or order this board directly from PCBWay, you can use the shared project link below:

- **PCBWay Shared Project Link**: [Order Ethernet TAP IXT on PCBWay](https://www.pcbway.com/project/shareproject/XXXXXXXX.html) *(substitueix per l'enllaç públic un cop aprovat)*
- **PCB Production Number**: `W1119720AS1L1`
- **PCB Assembly Number**: `T-1L2W1119720A`

> **Non-Profit & Charity Commitment:** As the original creator of this project, **Jordi Lino** receives **no personal financial profit or commission** from orders placed through this PCBWay shared link. By personal agreement with PCBWay, 100% of the creator royalties generated by this specific shared project are donated directly to non-governmental organizations (NGOs).


---

## Certification & Licensing

This project follows the Open Source Hardware Association (OSHWA) open hardware guidelines (OSHWA certification pending).

**[Official OSHWA Certification Record — UID: ES000060](https://certification.oshwa.org/es000060.html)**

- **OSHWA UID**: [`PENDING`]( )
- **Certification Date**: December 03, 2026
- **Hardware Version**: 1.0
- **Creator**: Jordi Lino — Telematics Laboratories Manager, Campus Nord, Universitat Politècnica de Catalunya (UPC), Spain
- **Project Type**: Education (`ETHERNET-TAP`, `TELEMATICS`)


---

### Licenses
- **Hardware Design** (Schematics, PCB layout, Gerbers): [CERN-OHL-S-v2](https://ohwr.org/cern_ohl_s_v2.txt)
- **Documentation & Media**: [CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---
