# Hydrophone Preamplifier PCB

## Project Overview

A custom-designed analog preamplifier PCB developed for underwater acoustic sensing applications in Autonomous Underwater Vehicles (AUVs).

The board is designed to amplify and condition weak electrical signals received from a passive hydrophone before passing them to subsequent signal acquisition and processing stages.

The design incorporates precision operational amplifiers, passive filtering components, and dedicated input/output interfaces to implement the analog signal-conditioning chain.

## PCB Design

### 3D PCB Renders

**Component Side**

![Front PCB View](https://github.com/Uday-exe/Hydrophone-Preamplifier-PCB/blob/main/images/front_3d.png)

**Back Side**

![Back PCB View](https://github.com/Uday-exe/Hydrophone-Preamplifier-PCB/blob/main/images/back_3d.png)

## Key Features

- Custom-designed PCB using KiCad.
- OPA1612 operational amplifier for low-noise signal amplification.
- OPA1611 operational amplifiers for additional signal-conditioning stages.
- Dedicated hydrophone input interface.
- Multi-stage analog signal-conditioning circuitry.
- Passive RC networks for frequency-selective filtering.
- Dedicated output interface for connecting to subsequent acquisition circuitry.
- Provision for dual-polarity power supply.

## Major Components

| Component | Function |
|---|---|
| OPA1612 | Low-noise operational amplifier |
| OPA1611 | Precision operational amplifier |
| Resistors | Gain configuration and signal conditioning |
| Capacitors | Filtering and frequency response control |
| Input connector | Hydrophone signal input |
| Output connector | Conditioned signal output |
| Power connector | Analog circuit power supply |

## Design Considerations

The PCB design focuses on:

- Maintaining signal integrity throughout the analog signal chain.
- Minimising noise in low-amplitude hydrophone signals.
- Proper placement of operational amplifiers and passive components.
- Compact PCB layout for integration into the AUV electronics enclosure.
- Providing accessible power and signal connections for testing and integration.

## Application

The preamplifier is intended for integration into an AUV hydrophone-based navigation system.

It serves as the analog front-end between the passive hydrophone and the downstream ADC and digital signal-processing system, supporting underwater acoustic signal acquisition for applications such as pinger detection and direction-of-arrival estimation.

## Design Tools

- **Schematic and PCB Design:** KiCad
- **3D Visualisation:** KiCad 3D Viewer

## Project Status

PCB layout and component placement completed.

Hardware fabrication, assembly, and electrical validation are the subsequent stages of development.

NOTE: The schematic is made in TINA-TI since I needed to simulate and perform transient analysis on the circuit. I created the PCB directly in the PCB editor of KiCAD. The schematic is available in preamp schematic pdf.

---

**Project Domain:** Analog Electronics | Underwater Acoustics | PCB Design | AUV Navigation

**Designed using:** KiCad
