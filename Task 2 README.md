# Epidemic Simulation with SIR Model

## Project Overview

This project uses the Susceptible-Infected-Recovered (SIR) mathematical model to simulate the spread of an infectious disease in a fictional town with a population of 50,000.

The project uses 90 days of fictional reported cases and recoveries, accounts for a 60% reporting rate and examines how different public-health interventions affect epidemic progression.

## Objectives

- Understand the SIR compartmental model.
- Prepare the reported epidemic dataset.
- Account for incomplete case reporting.
- Estimate transmission and recovery parameters using the first 30 days.
- Calculate the basic reproduction number.
- Simulate epidemic progression over 120 days.
- Compare three intervention scenarios.
- Examine peak infected population and peak infection day.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy

## Dataset and Assumptions

- Population: 50,000.
- Observation period: 90 days.
- Reporting rate: 60%.
- Initial parameter fitting period: First 30 days.
- Simulation period: 120 days.
- Local contact reduction begins after day 40 in the supplied scenario.

## SIR Model

The model uses three compartments:

- Susceptible (S): Individuals who can become infected.
- Infected (I): Individuals currently infected.
- Recovered (R): Individuals who have recovered.

The governing equations are:

$$
\frac{dS}{dt} = -\beta \frac{SI}{N}
$$

$$
\frac{dI}{dt} = \beta \frac{SI}{N} - \gamma I
$$

$$
\frac{dR}{dt} = \gamma I
$$

The basic reproduction number is calculated as:

$$
R_0 = \frac{\beta}{\gamma}
$$

## Project Workflow

1. Load and inspect the reported epidemic data.
2. Prepare daily case and recovery observations.
3. Account for the 60% reporting rate.
4. Estimate model parameters using the first 30 days.
5. Calculate the basic reproduction number.
6. Simulate epidemic progression over 120 days.
7. Plot susceptible, infected and recovered populations.
8. Simulate the no-change scenario.
9. Simulate a 30% contact reduction from day 35.
10. Simulate a faster-recovery scenario.
11. Compare peak infected individuals and peak infection days.

## Intervention Scenarios

- Scenario 1: No change in contact rate.
- Scenario 2: 30% reduction in contact rate from day 35.
- Scenario 3: Increased recovery rate.

## Expected Outcome

SIR simulation plots, estimated model parameters, reproduction number, scenario comparison and a summary of peak infection levels and timing.

## Author
M. Ayshwarya
