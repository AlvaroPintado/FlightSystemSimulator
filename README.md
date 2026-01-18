# Flight Safety System (FSS)

**FSS** is a real-time software simulation designed to automate specific aircraft maneuvers to enhance flight safety. This system monitors telemetry data to prevent accidents caused by pilot error, loss of visibility, or obstacles.

## Overview
The main objective of the FSS is to analyze sensor data in real-time and actuate aircraft controls to ensure stability.

Built entirely in **ADA**, the system leverages the language's strong typing and native support for **concurrency** to manage the complexity of a high-integrity environment. The architecture is composed of multiple concurrent tasks that communicate and synchronize through **protected objects**, ensuring data consistency and preventing race conditions. This design allows the system to meet strict **Real-Time (RT)** constraints and deterministic deadlines required for flight control.

The system operates in two modes:
1.  **Automatic Mode:** The system actively corrects pitch, roll, and speed to prevent stalls, over-speeding, or collisions. It also triggers alarms.
2.  **Manual Mode:** The system only monitors and triggers alarms/warnings but does not override pilot controls.

## Key Features

### Flight Control
* **Pitch Control:** Maintains pitch between -30º and +30º. Auto-levels if altitude drops below 2,000m or exceeds 10,000m.
* **Roll Control:** Limits roll to ±45º. Triggers warnings if roll exceeds ±35º.
* **Speed Control:** Limits speed to a maximum of 1000 km/h. Warnings issued below 300 km/h.
* **Auto-Leveling:** Automatically levels the aircraft if the joystick remains horizontal (+/- 3 degrees).

### Safety & Collision Avoidance
* **Obstacle Detection:** Monitors trajectory for obstacles every 250ms.
* **Collision Avoidance:** Automatically executes a 45-degree right roll maneuver if an impact is calculated within 5 seconds.
* **Alarms:** Visual (LEDs) and Auditory alarms based on altitude, speed, and proximity risks.

### Real-Time Constraints
The system is architected as a set of concurrent tasks with strict timing requirements:
* **Pitch/Altitude Task:** Period 200ms (5Hz).
* **Roll Task:** Period 200ms (5Hz).
* **Speed Task:** Period 300ms.
* **Obstacle Task:** Period 250ms (Deadline 80ms for maneuver activation).
* **Display Task:** Period 1000ms (1Hz).

## System Architecture

The project is structured using **Ada** and follows a concurrent programming model.

### Hardware Interface (Simulated)
The system interacts with the `devicesFSS` package, abstracting the following hardware:

| Type | Device | Description |
| :--- | :--- | :--- |
| **Input** | **Joystick** | Provides X/Y axis for Pitch and Roll (-90º to +90º). |
| **Input** | **Altimeter** | Current altitude (0 - 10,230m). |
| **Input** | **Potentiometer** | Engine power request (0 - 1023). |
| **Input** | **Sensors** | Obstacle detector, Visibility sensor, Seat sensor. |
| **Output** | **Actuators** | Sets Aircraft Pitch, Roll, and Engine Speed. |
| **Output** | **Visuals** | Red/Yellow LEDs, Display screen. |
| **Output** | **Audio** | Variable volume alarm. |

## Project Structure

The repository is organized into numbered folders containing documentation and analysis, with a dedicated directory for the source code.

```text
FlightSystemSimulator/
├── 1-Especificacion/        # System requirements and modifications
├── 2-D_Bloques/             # Block Definition Diagrams (BDD)
├── 3-Implementacion/        # Process map
├── 4-Testing/               # Test scenarios and descriptions
├── 5-D_Secuencia/           # Sequence diagrams
├── 6-Analisis_TR/           # Response Time Analysis (RTA) results
├── 7-Trazabilidad/          # Traceability matrices
├── Codigo_Fuente/           # Source code (Ada files, Makefile, Scripts)
│   ├── main.adb                 # Entry point
│   ├── fss.ads/adb              # Core Package (Tasks logic)
│   ├── devicesfss.ads           # Hardware Abstraction Layer (HAL)
│   ├── testing_1.ads            # Test Scenarios
│   ├── tools.ads/adb            # Helper functions
│   ├── workload.ads/adb         # CPU load simulation
│   ├── button_interrupt.ads     # Interrupt Handler
│   ├── gnat.adc                 # Compiler configuration
│   ├── VolcarTTY2.sh            # Visualization script
│   └── Makefile                 # Build instructions
└── README.md                # Project documentation
```
## Getting Started

### Prerequisites
* **OS:** Linux environment (or WSL).
* **Compiler:** GNAT (Ada compiler).
* **Build Tool:** `make` (sudo apt-get install make).
* **Simulator:** `tsim-erc32` (Required to run the compiled binary).

### Installation & Execution

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/aghidalgo04/FlightSystemSimulator.git](https://github.com/aghidalgo04/FlightSystemSimulator.git)
    cd FlightSystemSimulator
    ```

2.  **Compile the project:**
    The project uses a Makefile for easy compilation.
    ```bash
    make
    ```
    This generates the `main` executable.

3.  **Run the Simulator:**
    To run the standard simulation:
    ```bash
    tsim-erc32 main
    ```
    Then, type `go` in the simulator prompt.

### Advanced Execution (Multi-Terminal)
To visualize the system components (Traces, Display, Actuators) in separate windows, use the provided script:

1.  Open two new terminals and verify their IDs using the command `tty` (e.g., they should be /dev/tty1 and /dev/tty2).
2.  In the main terminal (tty0), run:
    ```bash
    sh VolcarTTY2.sh
    ```
3.  Execute `go`.

**Output Mapping:**
* **Terminal 0:** Task traces.
* **Terminal 1:** Pilot Display.
* **Terminal 2:** Actuator status (Lights, Alarms, etc.).

## Testing

The system includes a `testing_N` package to simulate specific scenarios defined in the course requirements:
1.  **Speed/Distance Test:** Verifies limits and alarms based on obstacle distance.
2.  **Altitude/Joystick Test:** Verifies pitch clamping and altitude warnings (>10,000m).
3.  **Scenario Files:** Modify `testing_1.ads` to inject custom sensor values for stress testing.
