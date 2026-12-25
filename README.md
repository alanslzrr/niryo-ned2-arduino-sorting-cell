# Niryo Ned2 and Arduino Sorting Cell

**Automatic inspection and sorting of metal and non-metal parts.**

This project comes from the need to inspect and separate parts without handling them one by one. Its main value is a complete cycle that runs without intervention for each part: the cell picks it up, inspects it, places it where it belongs and shows its state with a signal light.

The cell combines a robot arm, a sensor and two microcontrollers. A Niryo Ned2 arm takes a part from a feeder, holds it over an inductive sensor for seven seconds and then places it in a reject area or in one of three pallet positions. A Python program controls the arm. One Arduino supervises the inspection and a second one drives a three-colour signal light. It is a university project by a team of three, based on a case study of the company OCEANIX S.A.

**Technologies:** Python, PyNiryo, Arduino (C++), I2C, digital I/O.

## How it works

```mermaid
flowchart LR
    F["Feeder sensor"] -->|DI5| R["Niryo Ned2"]
    P["main.py<br/>on a computer"] <-->|TCP/IP| R
    R -->|"robot state<br/>DO2, DO1"| S["Supervisor<br/>Arduino"]
    S -->|"sensor result<br/>DI2, DI1"| R
    M["Inductive sensor"] -->|D7| S
    S -->|"I2C, address 0x32"| L["Peripheral<br/>Arduino"]
    L --> T["Signal light"]
```

1. The operator starts a cycle from the menu. The arm moves to its home pose and reads the feeder sensor three times; at least two readings must detect a part, otherwise the cycle ends.
2. The arm picks the part, moves it to the inspection pose and reports the inspection state to the supervisor.
3. For seven seconds the program reads the sensor result up to ten times per second. One metal reading is enough to classify the part as metal.
4. Metal parts go to the reject area and the others to the next free pallet position. When the three positions are occupied, the program asks the operator to empty the pallet. The pallet state and the reject count are stored in `memoria_oceanix.json`.

The robot and the supervisor exchange two bits in each direction:

| Bits | Robot state (DO2, DO1) | Sensor result (DI2, DI1) |
|---|---|---|
| 00 | Starting | No result |
| 01 | Available | No metal |
| 10 | Busy | Reserved |
| 11 | Inspecting | Metal |

The light blinks yellow while the cell waits, stays yellow during the inspection and shows red or green for ten seconds afterwards.

## Getting started

The cell needs a Niryo Ned2, two Arduino Uno boards, an inductive sensor, a feeder sensor and three LEDs. The header of each sketch describes the wiring.

1. Upload `supervisor/supervisor.ino` and `periferico/periferico.ino` to the two boards. Both use only the standard `Wire` library.
2. Set `IP_ROBOT` at the end of `main.py` and measure the poses in `CeldaOceanix.__init__` again for the new installation.
3. Install the dependency and start the program:

```bash
git clone https://github.com/alanslzrr/niryo-ned2-arduino-sorting-cell.git
cd niryo-ned2-arduino-sorting-cell
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

The program calibrates the arm and opens a menu in Spanish. The state file in the repository marks the first pallet position as occupied; option 4 resets it.

## Limitations

- The repository contains no photographs, recordings or test logs. The performance figures in the report cannot be verified and are not repeated here.
- The classification does not fail safely. If no valid result arrives from the supervisor, or the movement to the sensor fails, the part is treated as non-metal and stored in the pallet.
- The state bits are written one after the other. The change from 01 to 10 passes briefly through 11, which the supervisor can interpret as an inspection.
- Ctrl+C is not an emergency stop: the program moves the arm to its home pose before it closes the connection.

## Authorship

Developed by Alan Ariel Salazar, Anton Dopico and Pablo Barran Franco for the course Tecnología de Automatización y Robotización Empresarial, taught by Eladio Dapena at Universidad Intercontinental de la Empresa (UIE), Spain. The project was completed in December 2025.

| Member | Main contribution |
|---|---|
| Alan Ariel Salazar (team lead) | Python controller, robot integration, two-bit protocol with the supervisor, error handling and persistent state |
| Anton Dopico | Supervisor firmware, inspection logic and I2C protocol |
| Pablo Barran Franco | Peripheral firmware, signal light hardware and I2C tests |

The original [project report](docs/report.es.md) is available in Spanish.

## Licence

No licence has been granted. The rights to the code and the report remain with the three authors.
