# SailBoat Electronics

KiCad projects for the electronics designed for the SailBoat Plaksha sailboat. This repository groups the controller, GPS, power supply and sensor board designs in separate project folders.

## Repository contents

| Project | Description | Schematic preview |
| --- | --- | --- |
| [Controller board](controller_board/) | Controller schematic with a Raspberry Pi Pico, motor driver, RC control inputs and motor encoder connections. | [SVG](controller_board/controller_board.svg) |
| [GPS board](gps_board/) | GPS interface schematic with serial, enable, PPS and backup battery connections. | [SVG](gps_board/gps_board.svg) |
| [Power supply board](power_supply_board/) | Power supply schematic showing 12 V, 9 V, 5 V and 3.3 V rails. | [SVG](power_supply_board/power_supply_board.svg) |
| [Sensor board](sensor_board/) | Sensor schematic with a Raspberry Pi Pico and an LSM9DS1 IMU. | [SVG](sensor_board/sensor_board.svg) |

The descriptions above reflect labels and components in the schematics; consult the project files for the current circuit details.
