# Triton Lunabotics — ESP32 Wi-Fi/CAN PCB

**Team hardware project · Four-layer KiCad design · Pre-fabrication review**

The board combines an ESP32-WROOM-32E, USB-to-UART programming through a CP2102N, a CAN transceiver, and a 5 V to 3.3 V regulator. It is intended to receive regulated 5 V from the robot's power system. The robot's 24 V battery must not be connected directly to the board.

## Design evidence

[![KiCad 3D render](../assets/images/triton-pcb-3d.png)](../assets/images/triton-pcb-3d.png)

[ Schematic ](../assets/images/triton-schematic.png) · [Front copper layout](../assets/images/triton-pcb-layout.svg)

## KiCad source

Open [wifib fixed.kicad_pro](../assets/kicad/triton-lunabotics/wifib%20fixed.kicad_pro) in KiCad. The [schematic](../assets/kicad/triton-lunabotics/wifib%20fixed.kicad_sch), [PCB](../assets/kicad/triton-lunabotics/wifib%20fixed.kicad_pcb), and project-local footprint library are included in the [source folder](../assets/kicad/triton-lunabotics/). Keep the folder structure intact so KiCad can resolve the custom ESP32 footprint.

## Review and next steps

- The saved review reported zero ERC and DRC violations and zero unconnected items under the configured rules. Some checks were disabled.
- The design uses two internal ground planes, antenna clearance and closer supply bypass placement. USB impedance and enclosure fit still need fabricator and mechanical review.
- Prototype testing should cover rail behavior during Wi-Fi transmission, regulator temperature, USB enumeration, CAN traffic and antenna performance. No physical validation or manufacturing release is claimed.

The project is shared for design evidence. Confirm team approval and fabrication requirements before using it for a build.
