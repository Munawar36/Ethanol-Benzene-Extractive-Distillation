# Ethanol-Benzene-Extractive-Distillation
DWSIM simulation of ethanol-benzene separation using extractive distillation with p-xylene solvent recovery and recycle.
# Ethanol–Benzene Separation Using Extractive Distillation

**Chemical Engineering Project | DWSIM | UNIQUAC**

## Project Overview

This project involves the simulation of ethanol–benzene separation using extractive distillation with p-xylene as an entrainer. The process is developed in DWSIM and incorporates two distillation columns, solvent recovery and a recycle loop.

## Project Objectives

- Investigate ethanol–benzene separation through extractive distillation.
- Study the use of p-xylene as an entrainer.
- Develop a two-column distillation process.
- Incorporate solvent recovery and recycle.
- Analyse product compositions and process performance.

## Software and Tools

- DWSIM
- UNIQUAC thermodynamic model
- Chemical process simulation
- Distillation and solvent recovery

## Process Description

The flowsheet consists of:

1. Mixer (MIX-1): Combines feed and solvent.
2. First distillation column (CO-1): Performs extractive separation.
3. Second distillation column (CO-2): Recovers the solvent.
4. Recycle block (R-1): Returns recovered solvent to the process.
5. Cooler: Conditions the recovered solvent stream.

## Simulation Configuration

| Parameter | Value |
|---|---|
| Feed | Ethanol + Benzene |
| Entrainer | p-Xylene |
| Thermodynamic model | UNIQUAC |
| Number of columns | 2 |
| Maximum recycle iterations | 100 |

## Simulation Results

### Benzene-rich Product

- Benzene mass fraction: 0.999988
- Benzene purity: 99.9988 wt%
- Mass flow rate: 1789.53 kg/h
- Temperature: 80.1675 °C
- Pressure: 1 atm

### Ethanol Product

- Reported ethanol mass fraction: 0.5197
- Reported ethanol concentration: 51.97 wt%

Further investigation of ethanol product purity is required.

## Recycle Loop

The DWSIM recycle block reports a calculated status. Its displayed mass flow, temperature and pressure errors are within the configured convergence tolerances.

## Future Scope

- Improve ethanol product purity.
- Optimise distillation operating conditions.
- Refine recycle convergence tolerances.
- Compare different thermodynamic models.
- Perform detailed material and energy balance validation.

## Conclusion

This project demonstrates the application of extractive distillation, solvent recovery and recycle operations for ethanol–benzene separation using DWSIM.

## Project Files

The repository contains the DWSIM simulation file, process flowsheet images and simulation results for reference and further study.


## Process Flow Diagram

![DWSIM Process Flowsheet](Ethanol-Benzene-Extractive-Distillation/Images/Screenshot%202026-12-23%20152649.png)
