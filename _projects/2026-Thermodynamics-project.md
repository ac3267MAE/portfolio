---
layout: project
title: "Automobile A/C, Converting from R134a to R1234yf"
description: "Thermodynamic comparison of a vapor compression refrigeration cycle using R-134a and R-1234yf"
technologies:
  - Structural Analysis
featured: true
image: 
imagealt: 
---

#ac3267
#December 6th, 2026

**ENGRD 2210 Thermo, FALL 2026**

## 1)  Summary
An automobile air conditioning system that uses R-134a is being redesigned to use R-1234yf. 
The cooling stays the same, so we are tring to figure out what changes inside the system when only the refrigerant changes.
Basic/ summary of findings: the same cooling takes 33.6% more refrigerant mass flow, 14.6% more compressor inlet volume flow, and about 10.5% more compressor power, and the cooling COP drops from 3.63 to 3.29. 
The pressures barely change.

Here is a visual summary of all findings!


## 2) System + assumptions

The system is a vapor compression cycle, where it goes from compressor to condenser to expansion valve to evaporator.
Diving into this system, I know I have to keep these requirements in mind (general summary)
- Evaporator cooling capacity = 6.5 kW
- Evaporator saturation temp = 5 degrees C
- Condenser saturation temp = 50 degrees C
- Compressor inlet superheat = 0K
- Condenser outlet subcooling	= 0k
- Compressor efficiency = 0.75

Assumptions to make: this is steady state and no pressure is lost in the heat exchangers, and we neglect changes in kinetic and potential energy.

I used the supplied R-1234yf saturation table (T table) for states 1, 3, 4 and 2s, and the supplied superheated vapor tables (13 bar block on page 29, 14 bar block on page 31) 
for the actual discharge temperature. The R134a numbers in the comparison come from the supplied baseline!


## 3) PT A) Operating Pressures
Using Sat tabes:

<img
  src="{{ '/assets/images/Operatingpressures(A).png' | relative_url }}"
  alt="Operating Pressures calc"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 4) PT B) The 4 states

<img
  src="{{ '/assets/images/4states.png' | relative_url }}"
  alt="4 states calculation"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>
For the isentropic compressor outlet, i first have to check which region the state is in at 13.023 bar and 50C saturation. And since s2s is less than sg at the condenser pressure, the state is a two phase mixture!
It is also inside the saturation dome, which i can confirm w/ the superheated table, as in the p = 13 bar block, T = 50 C, has s = 1.6090, which is above 1.5987, so there is no superheated state with s = 1.5987. 
That is why i used theq auality method:


<img
  src="{{ '/assets/images/qualitymethod.png' | relative_url }}"
  alt="quality method"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

State 2: actual compressor outlet 

<img
  src="{{ '/assets/images/State2calc.png' | relative_url }}"
  alt="State 2 calculation"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

Compared with hg at 13.023 bar, which gives us = 391.98 kJ/kg, we see h2 is larger, so the actual discharge state is a little bit superheated vapor, even though the isentropic one was wet.
The extra energy from compressor inefficiency pushes it across the vapor line!

Then, i did interlopation for the discharge temperature T2, where I find T where h = 395.94 kJ/kg in the superheated tables, at 13 bar and 14 bar, then interpolate in pressure!

<img
  src="{{ '/assets/images/interloping.png' | relative_url }}"
  alt="INterloping"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

R1234yf State table:










