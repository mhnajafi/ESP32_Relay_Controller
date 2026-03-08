# ESP32 Relay Controller

This project focuses on the hardware design of an ESP32-based relay controller board. It features a custom PCB layout to interface the ESP32 module with high-power relays.

## Project Structure

- **PCB Design** (`PCB/`)
    - **Original Design Files (`.PcbDoc`, `.SchDoc`)**: Editable Altium Designer files for the schematic and PCB layout.
    - **Schematic (`schematic.pdf`)**: A PDF version of the circuit diagram for quick reference.
    - **Project File (`ESP_Relay.PrjPcb`)**: The main Altium project file linking all design documents.

- **Visuals** (`Pictures/`)
    - Contains images (PNGs) showcasing the board design, potentially 3D renders or schematic snippets.

## Features

- **Microcontroller**: Built around the Espressif ESP32 module, enabling Wi-Fi and Bluetooth connectivity.
- **Relay Interface**: Designed to drive external relays for controlling AC/DC loads.
- **Custom Layout**: Optimized PCB design for reliability and ease of manufacturing.

## Usage

1. **Hardware Fabrication**: Use the files in `PCB/` to manufacture the circuit board.
2. **Review**: Check `schematic.pdf` to understand the pin connections and component values before assembly.
3. **Assembly**: Solder the components (ESP32 module, relays, connectors, etc.) onto the PCB.

## Gallery

![PCB View 1](Pictures/0001.png)
![PCB View 2](Pictures/0002.png)
![PCB View 3](Pictures/0003.png)
![PCB View 4](Pictures/0004.png)

