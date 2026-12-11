---
layout: project
title: Automobile Air-Conditioning System Conversion
description: Converting a car A/C system from R-134a to R-1234yf while keeping the same cooling capacity.
technologies:
  - Thermodynamics
  - Refrigerant property tables
  - Hand calculations
featured: false   # change to true to always show this project on your home page
image: /assets/AC-Conversion/ac-cycle-hero.png
imagealt: Diagram of the vapor-compression cycle - compressor, condenser, expansion valve and evaporator
---

For my thermodynamics class (MAE 2210), we were asked to convert a car's air-conditioning system from R-134a to R-1234yf. R-134a has a global warming potential of about 1,430, while R-1234yf's is below 1, which is why new cars have been switching over.

The catch: the new system has to give the driver exactly the same cooling, at the same evaporator temperature. The question is what has to change in the hardware to make that happen.

The project roughly consisted of:

1. Finding the R-1234yf operating pressures.
2. Finding the four thermodynamic states of the cycle from the property tables.
3. Calculating the performance of the new system.
4. Comparing it with the original R-134a system, and deciding what hardware has to change.

## The Setup

The system is a standard vapor-compression cycle: the compressor squeezes the refrigerant (1 → 2), the condenser rejects heat to the outside air (2 → 3), the expansion valve drops the pressure (3 → 4), and the evaporator absorbs heat from the cabin (4 → 1).

<img src="{{ '/assets/AC-Conversion/setup.png' | relative_url }}" alt="Hand-written list of assumptions and design requirements">

Holding both saturation temperatures fixed means any change in the results comes from the refrigerant alone.

## Finding the States

With no pressure losses, each heat exchanger runs at the saturation pressure of its temperature, so the pressures come straight from the R-1234yf temperature table:

<img src="{{ '/assets/AC-Conversion/part-a.png' | relative_url }}" alt="Part A: operating pressures and pressure ratio">

States 1, 3 and 4 also come directly from the saturation table:

<img src="{{ '/assets/AC-Conversion/part-b-states.png' | relative_url }}" alt="Part B: states 1, 3, 4 and the isentropic discharge state 2s">

State 2s was the interesting one. For R-134a, an ideal (isentropic) compressor ends up in superheated vapor. For R-1234yf, it ends up **inside the vapor dome**, because R-1234yf's saturated-vapor entropy rises with temperature (1.5987 kJ/kg·K at 5 °C, 1.6092 kJ/kg·K at 50 °C). So I had to find its quality first, then its enthalpy.

The real compressor is only 75% efficient, which adds enough energy to push the refrigerant back out into superheated vapor. I then interpolated in the superheated table for the discharge temperature:

<img src="{{ '/assets/AC-Conversion/part-b-discharge.png' | relative_url }}" alt="Part B: actual discharge state 2, discharge temperature interpolation, and the R-1234yf state table">

## New System Performance

<img src="{{ '/assets/AC-Conversion/part-c.png' | relative_url }}" alt="Part C: refrigeration effect, mass flow, compressor power, COP, heat rejection and volume flow">

## Comparison with R-134a

<img src="{{ '/assets/AC-Conversion/part-d-table.png' | relative_url }}" alt="Hand-written comparison table of R-134a and R-1234yf results">

The pressures barely move, so this is not a pressure problem, it's a flow problem. Each kilogram of R-1234yf absorbs 25% less heat in the evaporator, so the system has to circulate a third more refrigerant to deliver the same 6.50 kW.

Since the compressor's volume flow is V̇<sub>1</sub> = η<sub>v</sub>V<sub>d</sub>N, keeping the same speed and volumetric efficiency means the displacement has to grow with the volume flow:

<img src="{{ '/assets/AC-Conversion/part-d-displacement.png' | relative_url }}" alt="Required compressor displacement ratio of 1.146">

## What Has to Change

<img src="{{ '/assets/AC-Conversion/discussion.png' | relative_url }}" alt="Hand-written discussion of the required changes">

If I took this further, I would:

1. Let the condensing temperature float with the outside air and condenser size, instead of holding it at 50 °C.
2. Add a suction-line heat exchanger, which many R-1234yf systems use to win back some of the lost COP, and see how much it recovers.
