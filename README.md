# Eco drill
Eco drill is an innovative drilling fluid concept focused on environmental sustainability and drilling efficiency. It aims to reduce fluid loss, improve wellbore stability, and support safer drilling operations while minimizing environmental impact.


# EcoDrill — Environmentally Safer Drilling Fluid

### A Simple Drilling Engineering Project

EcoDrill is an educational Python project designed to evaluate basic drilling fluid properties, estimate hydrostatic pressure, and assess filtration performance.

The project focuses on environmentally responsible drilling, low fluid loss, and basic well control principles.

## Project Overview

Drilling fluids play an important role in oil and gas drilling operations.

They help to:
- Carry drilled cuttings to the surface.
- Control formation pressure.
- Maintain wellbore stability.
- Reduce fluid invasion into permeable formations.
- Cool and lubricate the drill bit.

EcoDrill demonstrates how selected drilling fluid properties can be evaluated using simple engineering calculations.

## Main Objectives

- Promote environmentally responsible drilling fluid selection.
- Evaluate filtration performance using laboratory data.
- Calculate static hydrostatic pressure.
- Compare hydrostatic pressure with formation pore and fracture pressures.
- Demonstrate basic kick and lost circulation risk concepts.

## How It Works

1. Enter the drilling fluid density.
2. Enter the true vertical depth of the well.
3. Enter the estimated formation pore pressure.
4. Enter the estimated formation fracture pressure.
5. Enter the measured filtration value.
6. Enter the target filtration value.
7. The program calculates hydrostatic pressure and displays a basic screening result.

## Engineering Principles

### 1. Hydrostatic Pressure

The hydrostatic pressure of a drilling fluid is calculated using:

P = ρ × g × TVD

Where:

- P = Hydrostatic pressure (Pa)
- ρ = Drilling fluid density (kg/m³)
- g = Gravitational acceleration (9.80665 m/s²)
- TVD = True vertical depth (m)

The calculated pressure is compared with the formation pore pressure and fracture pressure.

### 2. Filtration Control

Filtration is the amount of liquid that passes through a filter medium under specified laboratory test conditions.

Low filtration can help reduce fluid invasion and support the formation of a suitable filter cake.

The program compares the measured filtration value with a user-defined target.

### 3. Kick Prevention

A kick occurs when formation fluids enter the wellbore because the pressure inside the well is insufficient to control formation pressure.

Maintaining appropriate drilling fluid density is one important part of well control.

However, no drilling fluid can guarantee that a kick will never occur.

Kick prevention also depends on well design, formation pressure data, monitoring, and approved well control procedures.

## Environmental Considerations

Environmentally responsible drilling fluid systems may use:

- Lower-toxicity fluid components.
- Appropriate fluid recycling and reuse.
- Effective solids control.
- Proper waste treatment and disposal.
- Reduced fluid losses into the formation.

Environmental performance depends on the complete fluid formulation, operating conditions, and applicable regulations.

EcoDrill does not certify that a drilling fluid is environmentally safe.

## Example Calculation

Example input data:

| Parameter | Value |
|---|---:|
| Fluid density | 1,200 kg/m³ |
| True vertical depth | 2,000 m |
| Pore pressure | 20,000 kPa |
| Fracture pressure | 30,000 kPa |
| Filtration value | 8 mL/30 min |
| Filtration target | 10 mL/30 min |

### Expected Results

- Hydrostatic pressure: approximately 23,536 kPa.
- Pressure screening: within the entered static pressure window.
- Filtration screening: meets the entered target.

These values are illustrative calculations and are not a recommended field drilling design.

## Project Structure

```text
EcoDrill/
├── app.py
├── README.md
└── requirements.txt
```

## Requirements

- Python 3
- No external Python packages

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/EcoDrill.git
cd EcoDrill
```

Run the program:

```bash
python app.py
```

## Limitations

This project is an educational screening tool.

It does not:
- Formulate or recommend a real drilling fluid.
- Predict actual filtration or filter cake behavior.
- Simulate equivalent circulating density (ECD).
- Model surge and swab pressures.
- Detect kicks or control a well.
- Guarantee safe drilling operations.

Real drilling operations require verified engineering data, approved well design, qualified personnel, and appropriate well control systems.

## Future Improvements

- Add a graphical user interface.
- Add charts for laboratory filtration results.
- Compare user-entered drilling fluid test data.
- Add CSV export.
- Add more detailed engineering calculations.

## License

This project may be distributed under the MIT License.
