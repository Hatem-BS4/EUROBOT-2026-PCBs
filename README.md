# Eurobot 2026 — Custom PCBs

Custom printed circuit boards designed for the **Eurobot 2026** competition robot by **Hatem Ben Salha**, member of the **Aerobotix INSAT** robotics team (team HRISSA).

With these boards the robot achieved **100 % mission success**, finished **1st in the national senior qualifications**, **2nd in world point accumulation** and **5th overall** at Eurobot 2026.

## Boards

| Folder | Board | Description |
| --- | --- | --- |
| [`carte distribution`](carte%20distribution) | Power distribution | Main power distribution board — KiCad schematic, PCB and STEP model |
| [`Carte Mosfet`](Carte%20Mosfet) | MOSFET driver | MOSFET power driver board — KiCad project |
| [`carte servo`](carte%20servo) | Servo controller | Servo control board — KiCad project |
| [`ESP motors - 2.0`](ESP%20motors%20-%202.0) | ESP32 motor controller | ESP32-based motor control board, revision 2.0 — KiCad project + STEP |
| [`Pami_ESP32`](Pami_ESP32) | PAMi ESP32 | ESP32 main controller board — KiCad project + STEP |
| [`sheild esp pami ninja`](sheild%20esp%20pami%20ninja) | PAMi Ninja shield | Expansion shield for the ESP PAMi "Ninja" board — KiCad project |
| [`Gerbers`](Gerbers) | Fabrication files | Ready-to-manufacture Gerber + drill files, zipped per board |

Each KiCad folder contains the project (`.kicad_pro`), schematic (`.kicad_sch`), board layout (`.kicad_pcb`), and KiCad's automatic backups/autosaves. The designs were made with **KiCad 9**.

## Gerber packages

`Gerbers/` contains one fabrication package per board, both zipped and extracted:

- `distribution` — power distribution board
- `mosfet` — MOSFET driver board
- `n20` — N20 motor board
- `NINJA` — PAMi Ninja shield
- `shield pami` — PAMi shield
- `SERVOS` — servo board

Each package includes copper, mask, silkscreen, paste, edge-cuts and drill (`.drl`) files. Unzip and send the folder to a PCB manufacturer (JLCPCB, PCBWay, …) to fabricate.

## Project context

Eurobot is an international robotics competition for engineering students. The Aerobotix INSAT team designed and built a fully custom competition robot; the boards in this repository handle power distribution, motor and servo control, and the ESP32-based electronics that drive it.

**Tools:** KiCad 9 (schematic capture, PCB layout), Gerber fabrication output.

## Author

**Hatem Ben Salha** — Mechatronics Engineering Student, INSAT
[GitHub](https://github.com/Hatem-BS4) · [LinkedIn](https://www.linkedin.com/in/hatem-ben-salha-bb228a319) · [Portfolio](https://hatem-bs4.github.io)

> Folder names are kept as in the original project (including `carte` and `sheild` spellings).
