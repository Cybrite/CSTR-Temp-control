# CSTR Temperature Control with PID

A Python simulation of a Continuously Stirred Tank Reactor (CSTR) with PID temperature control.

## Overview

This project simulates the temperature dynamics of a CSTR with an exothermic reaction, controlled by a PID controller that adjusts the coolant temperature to maintain a desired setpoint.

## Features

- Dynamic CSTR model with:
  - Exothermic chemical reaction
  - Heat transfer through cooling jacket
  - Feed stream heating/cooling
- PID temperature controller
- Real-time visualization of temperature response

## Requirements

```bash
pip install numpy scipy matplotlib
```

## Usage

Run the simulation:

```bash
python cstr.py
```

The script will:

1. Simulate the reactor temperature dynamics over 50 minutes
2. Apply PID control to maintain the setpoint temperature (365 K)
3. Display a plot showing the temperature response

## Model Parameters

### Reactor Properties

- **Volume (V)**: 100 L
- **Density (ρ)**: 1000 kg/m³
- **Heat capacity (Cp)**: 4.184 kJ/(kg·K)

### Reaction Kinetics

- **Pre-exponential factor (k₀)**: 1000 s⁻¹
- **Activation energy (E)**: 8000 J/mol
- **Heat of reaction (ΔH)**: -50,000 kJ/kmol

### Heat Transfer

- **Heat transfer coefficient (U)**: 500 W/(m²·K)
- **Heat transfer area (A)**: 10 m²

### Operating Conditions

- **Feed temperature (Tf)**: 350 K
- **Initial coolant temperature (Tc)**: 300 K
- **Flow rate (F)**: 1 L/min
- **Temperature setpoint**: 365 K

## PID Controller Settings

- **Proportional gain (Kp)**: 5
- **Integral gain (Ki)**: 1.2
- **Derivative gain (Kd)**: 0.2

These parameters can be tuned to improve control performance based on desired response characteristics.

## Output

The simulation generates a plot showing:

- Reactor temperature vs. time
- Setpoint reference line
- Control performance over the simulation period

## License

This project is provided as-is for educational purposes.
