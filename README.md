# FPGA Digital Clock with Multiple Functions

A comprehensive digital clock implementation using Finite State Machines (FSM) designed for the Terasic DE10-Lite FPGA board. Built with Logisim-evolution for digital logic design and simulation.

## Overview

This project implements a full-featured digital clock with multiple operating modes controlled by a main Finite State Machine. The design includes time display, alarm functionality, stopwatch, LED decorations, and audio output capabilities.

## Features

- **Time Display**: Real-time clock with hours, minutes, and seconds on 7-segment displays
- **Alarm Clock**: Set alarm time with snooze functionality
- **Stopwatch/Chronometer**: Start, stop, and reset timing functionality
- **LED Garlands**: Decorative LED light patterns
- **Buzzer Output**: Audio feedback and alarm sounds
- **Time Setting**: Manual time adjustment mode

## State Machine Architecture

The clock operates through 7 main states controlled by `FSM_MAIN`:

| State | Name | Description |
|-------|------|-------------|
| S0 | `Affiche_Heure` | Display current time |
| S1 | `Set_Reveil` | Set alarm time |
| S2 | `Affiche_Faisceau` | Display light beam mode |
| S3 | `Snooze` | Alarm snooze mode |
| S4 | `Chrono` | Stopwatch/Chronometer mode |
| S5 | `Sonnerie` | Alarm ringing mode |
| S6 | `Set_Heure` | Set current time |

```
                    ┌─────────────────┐
                    │    FSM_MAIN     │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
   ┌─────────┐         ┌─────────┐         ┌─────────┐
   │   S0    │◄───────►│   S1    │         │   S4    │
   │  Clock  │         │  Alarm  │         │ Chrono  │
   └────┬────┘         └────┬────┘         └─────────┘
        │                   │
        │              ┌────▼────┐
        │              │   S5    │
        │              │  Ring   │
        │              └────┬────┘
        │                   │
        │              ┌────▼────┐
        └─────────────►│   S3    │
                       │ Snooze  │
                       └─────────┘
```

## Project Structure

```
fpga-digital-clock/
├── circuits/
│   └── digital_clock.circ    # Main Logisim-evolution circuit file
├── docs/
│   ├── final report.pdf      # Project documentation
│   └── final presentation video.mp4
├── README.md
├── LICENSE
└── .gitignore
```

## Circuit Modules

### Core Modules

| Module | Description |
|--------|-------------|
| `main` | Top-level circuit with FPGA pin mappings |
| `GPU` | Graphics Processing Unit for display control |
| `FSM_MAIN` | Main finite state machine controller |

### Time Counting

| Module | Description |
|--------|-------------|
| `rep_Horloge` | Main clock generator |
| `rep_Count_SEC` | Seconds counter (0-59) |
| `rep_Count_MIN` | Minutes counter (0-59) |
| `rep_Count_HR` | Hours counter (0-23) |

### Stopwatch Modules

| Module | Description |
|--------|-------------|
| `rep_Chrono` | Stopwatch controller |
| `rep_Counter_sec_Chrono` | Stopwatch seconds counter |
| `rep_Counter_min_Chrono` | Stopwatch minutes counter |

### Display & Output

| Module | Description |
|--------|-------------|
| `Seven_seg_decoder` | 7-segment display decoder |
| `Girlandes` | LED garland patterns |
| `Girlandes_decodeur` | LED pattern decoder |
| `Flashing_Logic` | Display flashing controller |

### Audio Modules

| Module | Description |
|--------|-------------|
| `rep_Ode` | Ode melody generator |
| `rep_Note` | Musical note generator |
| `rep_Hello` | Hello sound pattern |

### Utility Modules

| Module | Description |
|--------|-------------|
| `Register_3byte` | 3-byte data register |
| `Cooldown_counter` | Cooldown timer |
| `Entry_Logic_SET_TIME` | Time setting input logic |
| `Reveil_Logic` | Alarm trigger logic |
| `General_Reset` | System reset controller |

## Hardware Requirements

### Target FPGA Board
- **Board**: Terasic DE10-Lite
- **FPGA**: Intel MAX 10 (10M50DAF484C7G)

### I/O Mapping

| Signal | FPGA Resource | Description |
|--------|---------------|-------------|
| H0, H1 | 7-Seg Display | Hours digits |
| M0, M1 | 7-Seg Display | Minutes digits |
| S0, S1 | 7-Seg Display | Seconds digits |
| L0-L9 | LEDs | Status and garland LEDs |
| B1, B2 | Push Buttons | User input buttons |
| DS | DIP Switches | Mode selection |
| Buzzer_GPIO_Pin | GPIO | Audio output |

## Software Requirements

- [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) (v3.4.1 or later)
- For FPGA synthesis: Intel Quartus Prime

## Usage

### Simulation

1. Install Logisim-evolution
2. Open `circuits/digital_clock.circ`
3. Use the simulation controls to test functionality
4. Toggle inputs using the simulated buttons and switches

### FPGA Deployment

1. Open the circuit in Logisim-evolution
2. Use the FPGA menu to generate HDL
3. Open the generated project in Intel Quartus Prime
4. Compile and program the DE10-Lite board

## Controls

| Input | Function |
|-------|----------|
| B1 | Primary action / Mode select |
| B2 | Secondary action / Confirm |
| DIP Switches | Function selection |

## Authors

- **Daniel Abraham Elmaleh**
- **Loic** (Co-author)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Logisim-evolution development team
- Terasic for the DE10-Lite development board
- Course instructors for guidance and support
