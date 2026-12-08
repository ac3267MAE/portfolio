---
layout: project
title: "Automobile A/C, Converting from R134a to R1234yf"
description: "Thermodynamic comparison of a vapor compression refrigeration cycle using R-134a and R-1234yf"
technologies:
  - Structural Analysis
featured: true
image: /assets/images/bargraphfindings.png
imagealt: bagraph find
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

<img
  src="{{ '/assets/images/bargraphfindings.png' | relative_url }}"
  alt="bargraphfindings"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

<img
  src="{{ '/assets/images/R1234yf state table.png' | relative_url }}"
  alt="state table"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>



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
  src="{{ '/assets/images/Interloping.png' | relative_url }}"
  alt="INterloping"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

R1234yf State table:

<img
  src="{{ '/assets/images/R1234yf state table.png' | relative_url }}"
  alt="state table"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

R1234yf cycle on Ph:

<img
  src="{{ '/assets/images/r1234yfcycle.png' | relative_url }}"
  alt="state table"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 5) System Performance

<img
  src="{{ '/assets/images/Systemperformance.png' | relative_url }}"
  alt="system performance"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 6) Comparison Table, R134a v R1234yf

<img
  src="{{ '/assets/images/Comparisons.png' | relative_url }}"
  alt="Comparisons"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>
Tthe absolute enthalpy values cannot be compared directly because each table sets its zero point of enthalpy differently. Only differences in h mean something across refrigerants.


## 7) Evaluating Conversion/ this bar graph
<img
  src="{{ '/assets/images/bargraphfindings.png' | relative_url }}"
  alt="bargraphfindings"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

Frist, mass flow rate increases 33.6%. The refrigerating effect/kg falls by 25.2%, and mass flow is the cooling capacity divided by that number, Basically in order to carry the same 6.5 kW, about a third more refrigerant has to circulate. 
- Compressor inlet volume flow increases 14.6%. Mass flow is up by 33.6%, but R1234yf vapor at the inlet is denser. Multiplying the two effects 1.336 x 0.858 gives us 1.146.
- Compressor power increases about 10.5%. The work per kilogram actually drops, but 33.6% more kilograms are being compressed every second!
- Pressures: The evaporator pressure rises by 0.105 bar (which is increase by 2.9%), from 3.626 to 3.731 bar. The condenser pressure falls by 0.166 bar (which decrease 1.3%), from 13.189 to 13.023 bar. The pressure ratio drops from 3.64 to 3.49 (which is decrease 4.1%)
- The condenser heat rejection increases by 2.3% (8.29 to 8.48 kW). Since Qe is fixed, and Wc increased, the condenser must reject slightly more heat.
- The cooling COP decreases from 3.63 to 3.29 (decrease in 9.5%). The refrigerating effect fell by 25.2% while the work per kg fell by only 17.2%, so the ratio gets worse

ANalysis:
But why must the compressor and valve  change even though the cooling and temperatures are the same?
- For the compressor, it must handle about 14.6% more volume per second, so it needs a bigger displacement / a higher speed. It also uses about 10.5% more power.
- For expansion valve, it has to pass about 34% more mass flow, while the pressure drop across it is almost 3% smaller. Also, the fluid leaving it is also about 40% vapor instead of 33%, so the flow downstream has a lower density!
- For heat exchangers, the condenser has to reject slightly more heat.

## 8) Engineering recs/ and limits
Converting a system to R1234yf is not just a simple refill. At the very least, I think the compressor displacement and the expansion valve need a redesign.
The cooling capacity stays the same only if those components are resized, otherwise, the original compressor would deliver less cooling.
Also, this is a simplified comparison, as the assignment said. I think in the real world, real systems have prbems and challenges like pressure losses,  heat exchanger temperature differences etc, and None of that is included here/ applied here. 








