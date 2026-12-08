---
layout: project
title: Automotive A/C Refrigerant Conversion
description: Comparing compressor sizing and cooling performance for R-134a and R-1234yf at the same cooling load.
technologies:
  - Thermodynamics
  - Vapor-Compression refrigeration 
featured: true   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: R-1234yf requires 33.6% more mass flow and 14.6% more inlet volume flow, while cooling COP drops 9.5%.
---

As part of a class project we had to evalaute whether an automotive air-conditioning system could deliver the same 6.50 kW of cooling after switching from R-134a to R-1234yf. The analysis held the evaporating and condensing temperatures at 5°C and 50°C, respectively. It assumed steady flow, negligible line pressure losses and kinetic and potential energy changes, saturated vapor at the compressor inlet, saturated liquid at the condenser outlet, isenthalpic throttling, and 75% compressor isentropic efficiency.

The model predicts 14.6% more compressor displacement at the same speed and volumetric efficiency, 10.5% more compressor power, and 9.5% lower cooling COP.

This is how I solved the problem:

Operating pressures:
The supplied R-1234yf workbook's Temperature Table, rows 13 and 22, gives both saturation pressures directly. All pressures are absolute.
- Evaporator, states 1 and 4: 3.73075 bar at 5°C.
- Condenser, states 2s, 2, and 3: 13.023 bar at 50°C.
- Compressor pressure ratio: 13.023 / 3.73075 = 3.491, compared with 3.64 for R-134a.

State calculations:

State 1, evaporator outlet
At 5°C, saturated vapor values: h₁ = 366.52 kJ/kg, s₁ = 1.5987 kJ/(kg·K), and v₁ = 0.048235 m³/kg

State 3, condenser outlet
At 50°C, saturated liquid enthalpy: h₃ = 269.85 kJ/kg

State 4, expansion-valve outlet
Throttling. h₄ = h₃ = 269.85 kJ/kg
At 5°C, saturation enthalpies:h_f = 206.51 kJ/kg, h_g = 366.52 kJ/kg
h_f < h₄ < h_g
State 4 [liquid–vapor mixture]. The vapor mass fraction:
x₄ = (269.85 − 206.51) / (366.52 − 206.51) = 0.39585

State 2s, ideal compressor outlet
At 13.0 bar, s₂ₛ = s₁ = 1.5987 kJ/(kg·K)
At 50°C, s_f = 1.2312 and s_g = 1.6092 kJ/(kg·K)
The entropy falls between the saturation limits, so state 2s is a liquid–vapor mixture at 50 C
Linearly interpolate through the two-phase region by quality:
x₂ₛ = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.97222
h₂ₛ = 269.85 + 0.97222(391.98 − 269.85) = 388.5875 kJ/kg

State 2, actual compressor outlet
 η_c = (h₂ₛ − h₁) / (h₂ − h₁)
Discharge enthalpy is h₂ = 366.52 + (388.5875 − 366.52) / 0.75 = 395.9433 kJ/kg
This exceeds the saturated vapor enthalpy of 391.98 kJ/kg at the condenser pressure, placing state 2 in the superheated region.

Discharge temperature estimate. At 55°C, the Superheated Vapor 
- Given:  h = 398.3 kJ/kg at 13 bar (row 1045) 
- 395.8 kJ/kg at 14 bar (row 1079)
 Interpolating at 13.0 bar: h(55°C) = 398.3 + [(13.023 − 13)/(14 − 13)](395.8 − 398.3) = 398.2425 kJ/kg
50°C saturated vapor enthalpy as the lower endpoint at this pressure: T₂ ≈ 50 + (55 − 50)(395.9433 − 391.98)/(398.2425 − 391.98) = 53.16°C

![R-1234yf thermodynamic state table]({{ '/assets/images/State_table.png' | relative_url }}) 

![R-1234yf performance calculations]({{ '/assets/images/R1234fy_performance.png' | relative_url }})


Comaprsion with R-134a baseline 
Percent change is 100 × (R-1234yf value − R-134a baseline) / R-134a baseline. 
![Performance comparison table for R-134a and R-1234yf]({{ '/assets/images/compare.png' | relative_url }})


R-1234yf absorbs about 25% less heat per kilogram in the evaporator, so it takes about 34% more mass flow to deliver 6.50 kW. Its smaller suction specific volume partly offsets that increase. The resulting inlet volumetric flow rises by 14.58%.

The modeled pressure drop across the valve decreases from 9.563 to 9.29225 bar while the required mass flow increases. The valve needs to be checked for flow capacity and control at the new inlet liquid properties and pressure difference. Its sizing or calibration may need to change. The higher required cycle mass flow also raises compressor power despite the lower pressure ratio. With the cooling load fixed, that extra power lowers COP and adds about 0.19 kW to the condenser load.


Data sources: MAE 2210 automobile air-conditioning assignment for the R-134a baseline and design conditions. The supplied R-1234yf property workbook provides the saturation and superheated data.