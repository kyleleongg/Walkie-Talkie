# Custom Walkie-Talkie PCB Design

A custom short-range voice transceiver designed to explore embedded systems end-to-end through RF integration, analog audio design, mixed-signal PCB design, and MCU-based control. This project was built to go beyond using development boards and instead develop a deeper understanding of how entire subsystems come together in a complete hardware design.

## Project Goals

- Design a custom PCB for a handheld walkie-talkie style communication system
- Learn embedded hardware at a low level by integrating the RF transceiver, MCU, audio front-end, and power system directly
- Prioritize clean mixed-signal design by separating analog and digital power domains
- Create a design that is debuggable and easy to validate through test points, exposed headers, and modular schematic blocks
- Build a strong understanding of the design decisions required in real hardware projects, including noise reduction, signal conditioning, and subsystem partitioning

## System Overview

The design is divided into five main blocks:

- **Power**: Generates separate 3.3 V analog and 3.3 V digital rails from a 5 V input
- **MCU**: Central controller responsible for SPI communication, audio interfacing, and control signals
- **Radio**: nRF905 RF transceiver with supporting crystal, matching network, and antenna interface
- **Microphone Front-End**: Conditions microphone audio before it is read by the MCU ADC
- **Speaker Output**: Filters and amplifies the output audio path for speaker drive

At a high level, microphone audio is conditioned and sent into the MCU, the MCU interfaces with the RF transceiver over SPI and control lines, and output audio is passed through a dedicated analog output stage to drive the speaker.

signal block diagram ***

## Design Approach

Rather than treating the project as a collection of disconnected circuits, I approached it as a full mixed-signal system. The goal was not only to make the board functional, but also to design it in a way that reflects good engineering practice: clear subsystem boundaries, attention to power integrity, consideration for analog noise, and hardware hooks for debugging and validation.

The schematic was intentionally partitioned into separate blocks so that each subsystem could be designed, reviewed, and tested more clearly. This also made it easier to reason about signal flow through the board, from power entry to RF control to audio input and output.

## Block Breakdown

### 1. Power Subsystem

The power section takes in 5 V and generates two separate 3.3 V rails:

- **3.3 V Analog** for the radio and audio-related analog circuitry
- **3.3 V Digital** for the MCU and general digital logic

I chose to separate the analog and digital rails to reduce noise coupling between switching digital activity and the more sensitive analog/RF portions of the design. The analog rail uses a low-noise LDO, while the digital rail uses a separate regulator intended for general system power delivery. Test points were also added to make rail validation and bring-up easier.

### 2. MCU Subsystem

The MCU is an **STM32F100C6T6B**, which acts as the central controller for the board. It interfaces with the RF transceiver over SPI, accepts conditioned microphone input through the ADC path, and provides output to the speaker signal chain. Supporting circuitry includes:

- decoupling capacitors on supply pins
- external clock circuitry
- reset and boot configuration
- SWD programming/debug header
- exposed GPIO pins for future expansion
- user I/O such as button and indicator LED connections

This subsystem was designed not just for functionality, but also for accessibility during development and debugging.

### 3. RF Subsystem

The radio section is built around the **nRF905** transceiver. This block includes:

- SPI interface to the MCU
- control/status lines such as `TRX_CE`, `PWR_UP`, `CD`, `AM`, and `DR`
- a 16 MHz crystal network
- supporting passive components
- antenna matching network and antenna connection

A key goal here was to understand what is actually required to integrate an RF chip into a custom PCB, rather than relying on a prebuilt radio module as a black box. That meant paying attention not only to the digital interface, but also to the supporting clock, biasing, matching, and decoupling circuitry needed around the transceiver.

### 4. Microphone Front-End

The microphone path was designed to condition the incoming audio before it reaches the MCU ADC. This stage includes biasing, filtering, and amplification so that the signal is usable for digital processing. Test points were also included in the signal chain to make it easier to inspect intermediate nodes during bring-up and tuning.

This block was one of the more important learning areas in the project because it required thinking carefully about analog signal quality, gain, filtering, and how to interface a real microphone signal with an MCU input.

### 5. Speaker Output Stage

The speaker path takes the output audio signal and prepares it to drive a speaker through a dedicated amplifier stage. This block includes:

- filtering of the signal path
- voltage scaling/buffering
- analog amplification for speaker drive
- multiple test points for validation

I treated this section as more than just “connect a speaker,” and instead approached it as a proper output chain where signal conditioning and measurement access are both important.

## PCB Design Considerations

A major focus of the project was making the PCB layout reflect the intent of the schematic. Some of the design priorities included:

- keeping subsystem boundaries clear
- supporting separate analog and digital power domains
- placing support components close to their associated ICs
- including test points for rail and signal validation
- exposing debug/programming access for bring-up
- allocating space for the RF section and antenna interface appropriately

The PCB was designed to be both functional and reviewable, with an emphasis on readability and practical debug access rather than only compactness.

## What This Project Helped Me Learn

This project has been a strong exercise in thinking like a hardware engineer at the system level. Some of the main lessons have been:

- how to partition a mixed-signal design into manageable functional blocks
- why power architecture matters, especially when analog and digital circuits share a board
- how RF integration requires more than simply connecting SPI lines
- how important it is to design for bring-up and testing from the start
- how analog signal paths often require iteration, tuning, and measurement access

More than anything, this project helped me move from thinking about isolated circuits to thinking about complete embedded hardware systems.

## Current Status

- [x] Top-level architecture defined
- [x] Schematic capture completed
- [x] PCB layout completed
- [x] Debug and test access included
- [ ] Full board bring-up and validation in progress
- [ ] Firmware integration and subsystem testing ongoing

## Repository Contents

```text
/hardware
  /schematics
  /pcb
/firmware
/docs
  /images
