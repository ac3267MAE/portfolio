---
layout: project
title: "Ithaca Pedestrian Truss Bridge"
description: "Design and optimization of a 12-meter pedestrian bridge"
technologies:
  - Structural Analysis
featured: true
image: /assets/images/bridge-research-sketches.png
imagealt: "Preliminary sketches comparing pedestrian bridge truss configs"
---

#ac3267
#December 6th, 2026

**ENGRD 2020 STATICS, FALL 2026**

## 1. Executive Summary

Here is my document of my design of a 12 meter long, 2 meter wide bridge! After doing research and 
comparing Pratt, Howe, and Warren bridge configs and testing some design iterations, I selected a Pratt truss!
6 panels x 2.0 meters, 2.5 meters tall, built with 6061 aluminum round tubes
I also chose tube sizes for each member so every member just meets the required factor of safety, which led me to:

Final Results: 
mass: 59.3 kg, max midspan deflection: 20.9 mm, Min factor of safety: 2.02, Distinct tube sizes: 5

## 2. Design Objectives, Given restraints/assumptions to consider:

Goals: 
Minmize mass 
Every member must have a FOS above 2 against yielding and buckling
Span = 12 meters and height 2-3 meters, Width 2 meters
Planar + pin jointed, symmetric, rigid

Assumptions:
All joints = frictionless pins, (members carry only axial F, all loads at joints)
Self weight of truss members is included and acting on the bottom joints so it is simple

## 3. Concept Research/ Initial Sketches!

Basic things I kept in mind during my research: Truss layouts fitting a 12 meter span, would be easier to compare fairly if they have the same overall dimensions
-> Find truss designs where they differ in where the diagonals go, and therefore in which members are in tension or compression!

**Sketches:**

<iframe
  src="{{ '/assets/images/bridge-research-sketches.pdf' | relative_url }}"
  width="100%"
  height="700px"
  style="border: none;"
>
</iframe>
## Pugh Matrix Decision

My project team introduced me to a cool way of narrowing down decisions when trying to pick the best design, which is the Pugh Matrix! I made one of my own to try and pick
from the three designs above. At this stage I don't rreally have member sizes,  any masses or deflections, so I compare the three layouts only on what I can reason about from how the load travels through each one!
The scores are 1–5 (with 5 being the best!) 

**Pugh Matrix table!**
<img
  src="{{ '/assets/images/pughmatrix.png' | relative_url }}"
  alt="Pugh Matrix comparing three bridge truss designs"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

Initial choice: Pratt!
- tension members can be thin since they only need to resist yielding
- compression members must be thick to resist buckling
- the long 3.2 m diagonals are in tension and all compression members are short (2 meters and 2.5 meters)

  
## 4) Goemetry / Dimensioned Drawing

Drawing of OF ONE SIDE TRUSS (two identical trusses, 2 meters apart)
All dimensions in meters Members: B = bottom trusses, T = top trusses, V = vertical trusses, D = diagonal trusses

**Drawing**
<img
  src="{{ '/assets/images/proposedgeometry.png' | relative_url }}"
  alt="Drawing for Bridge"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

Panel length 2 meters
height 2.5  meters
Diagonals 3.202 meters long (Pythgorrean theorem
theta = arctan(2.5/2.0) = 51.34 degrees (cos θ = 0.6247, sin θ = 0.7809)
the truss is symmetric about x = 6 meters

For reasons why I chose the design choices I did, reference part 6 below!

## 5) Structural Analysis (Joints, fbds, etc) 

Loads and Reactions
Load on one truss: 15 kN  + 0.29 kN ( accounting for self weight of 29.6 kg!) = 15.29 kN

<iframe
  src="{{ '/assets/images/fbdsandjointanalysis.pdf' | relative_url }}"
  width="100%"
  height="700px"
  style="border: none;"
>
</iframe>

Member forces summary:

<img
  src="{{ '/assets/images/Memberforcesummary.png' | relative_url }}"
  alt="Member forces summary"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

Bottom trusses in tension (largest at midspan)
Top trusses in compression
Diagonals in tension (largest near the supports)
Verticals in compression (and the center vertical V4 carries zero force)

## 6) Materials and Cross Section analysis/ decisions

Research/ Analysis: 

<img
  src="{{ '/assets/images/materialandcrosssection.png' | relative_url }}"
  alt="Materials and cross section"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

Both materials sized w/ the same procedure for the uniform load (same tube , min wall 1.5 mm)
From m comparison, aluminum gives a 2.3x lighter bridge. Steel would be stiffer (less deflection), but deflection is not really governing limit here, so the extra stiffness is sort of wasted.

Member Stress and FOS:

<img
  src="{{ '/assets/images/MemberstressFOS.png' | relative_url }}"
  alt="Member stress, FOS"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 7) Deflection

Deflection at a joint is = sum of (F x u x L)/(A x E
WHere: F = member force under the load, u = member force when a 1 kN  load is applied at the joint, L = length, A = area, E = 69 GPa (reiterated in pdf)

<img
  src="{{ '/assets/images/Deflection.png' | relative_url }}"
  alt="Deflection"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 8) TOtal mass

The structural mass of 59.3 kg is only about 1.9% of the 30 kN load it is carrying! epic!

<img
  src="{{ '/assets/images/totalmass.png' | relative_url }}"
  alt="totalmass"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 9) Comparisons with other thingies

Iteration 1 was me trying to guess... 35 mm tubes in the Warren design buckles
Iteration 2 is safe, but heavy, so I tried to optimize it in later designs. 
Iterations 3 and 4 compared layouts at equal sizing effort! Howe 58.7 kg, Warren 58.7 kg, Pratt 56.0 kg, and Pratt is best (all compared for specified uniform load).
Iteration 6 is the best!!!!!

<img
  src="{{ '/assets/images/Comparisons.png' | relative_url }}"
  alt="Comparisons"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>

## 10) FINAL DESIGN: 

<img
  src="{{ '/assets/images/proposedgeometry.png' | relative_url }}"
  alt="Drawing for Bridge"
  style="width: 100%; height: auto; display: block; margin: 20px auto;"
/>


