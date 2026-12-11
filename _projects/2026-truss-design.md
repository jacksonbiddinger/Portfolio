---
layout: project
title: Bridge Truss Design
description: Simple Truss Design Project
technologies:
  - Hand calculations
featured: false   # change to true to always show this project on your home page
image: /assets/truss-design/truss-image.jpg
imagealt: Photo of Bridge Truss
---



For a class, we were asked to design a bridge truss, given some baseline requirements.

The project roughly consisted of:

1. Proposing a suitable truss configuration. 
2. Selecting appropriate material, cross-sectional geometry and dimensions of each member. 
3. Verifying that the structure meets the required factor of safety. 
4. Minimizing the total weight of the structure while satisfying all design requirements.

*Note: the hand sketches and the member force calculations on this page are my own work. The other diagrams were made with the help of Claude AI.*

Initial Specifications:
<img src="{{ '/assets/truss-design/initial-requirements.png' | relative_url }}" alt="requirements">

As I began studying different truss configurations for this project, I came across two in particular, that seemed especially suited to meet our requirements: the Warren Truss, and the Pratt Truss.

The lightest working choice seemed to be a Pratt deck truss, properly bracing the upper chord which defends against buckling, and also providing a better view of the gorge from both sides, as an added bonus. We also don't have to worry about clearance below the deck, since the bridge spans a gorge. When I looked at the Warren truss configuration, it ended up heavier because of the long compression members, and a Pratt through truss didn't hold the top chord well enough to avoid buckling.

<img src="{{ '/assets/truss-design/configurations.svg' | relative_url }}" alt="Three candidate trusses: Warren deck, Pratt through and Pratt deck">

The end views below show the problem with the through truss. Its top chord is in compression, and nothing crosses the 2 m gap to hold it sideways, so it can buckle out of plane over the full 12 m:

P<sub>cr</sub> = π²EI / L² = π²(70×10³)(247×10³) / (12 000)² = 1.19 kN, which is far below the 11.25 kN it has to carry (FoS = 0.11).

In the deck truss, the deck is bolted directly to the compression chord and braces it. The bottom chord is just as unbraced, but it is in tension, so it can't buckle.

<img src="{{ '/assets/truss-design/end-views.svg' | relative_url }}" alt="End views of the through truss and deck truss">

Here is the first sketch, with joints labeled, for convenience:
<img src="{{ '/assets/truss-design/sketch-1.jpeg' | relative_url }}" alt="sketch 1">

As seen in the sketch, I initially opted for a height of 2.0 meters (Required 2-3 meters). The simple reason for this was to minimize weight. I also set the angles at 90 and 45 degrees, as a simple starting point which I can modify later if needed. Generally I adopt a recursive approach, going for the lightest option at every turn, and optimizing/gaining some weight for safety if it didn't meet the standards.  

I then made a simple FBD with the distributed load and end reactions (no weight yet):

<img src="{{ '/assets/truss-design/sketch-2.jpeg' | relative_url }}" alt="sketch 2">

This is statically determinate, which makes it especially easy to work on!

Next, calculating member forces using the method of joints and symmetry. I assumed every member was in tension (arrows pointing away from the joint), so a negative answer means compression:

<img src="{{ '/assets/truss-design/member-forces-work.jpeg' | relative_url }}" alt="My hand calculations of the member forces by the method of joints">

Here are all of the member forces together (the right half mirrors the left):

<img src="{{ '/assets/truss-design/member-forces.svg' | relative_url }}" alt="Member force diagram, compression in red and tension in blue">

This allows us to calculate the required size of each member, and then select the material and cross-section.

I chose aluminium 6061-T6 (E = 70 GPa, σ<sub>y</sub> = 240 MPa, ρ = 2700 kg/m³) because it is about a third of the density of steel and doesn't need painting. Its lower stiffness is fine because the deflection still passes. I used circular hollow sections (CHS), since a tube has the same I about every axis, so it buckles the same in every direction.

For compression members I rearranged Euler's formula (pinned ends, K = 1) to get the minimum I. For tension members I sized by yield, and kept L/r ≤ 300 so they aren't floppy:

I<sub>req</sub> = FoS · F · L² / (π²E) &nbsp;&nbsp;&nbsp; A<sub>req</sub> = FoS · F / σ<sub>y</sub>

<img src="{{ '/assets/truss-design/sections.svg' | relative_url }}" alt="Cross-sections of the three tube sizes">

| Group | Demand | Requirement | Section | Check |
|---|---|---|---|---|
| Top chord | 11.25 kN C, L = 2 m | I ≥ 130×10³ mm⁴ | CHS 60×2 (I = 153×10³ mm⁴) | P<sub>cr</sub> = 26.5 kN, FoS 2.36 ✓ |
| Verticals | 6.25 kN C, L = 2 m | I ≥ 72.4×10³ mm⁴ | CHS 50×2 (I = 87.0×10³ mm⁴) | P<sub>cr</sub> = 15.0 kN, FoS 2.40 ✓ |
| Bottom chord + diagonals | 10.0 kN T, L ≤ 2.83 m | A ≥ 83 mm², r ≥ 9.43 mm | CHS 30×2 (A = 176 mm², r = 9.92 mm) | σ = 56.8 MPa, FoS 4.22 ✓ |

For the deflection analysis, I used Claude AI to help me apply the unit-load method: put a 1 kN load at midspan (T3), solve the truss again for the force n in each member, and sum Δ = Σ NnL / (AE):

<img src="{{ '/assets/truss-design/unit-load.svg' | relative_url }}" alt="Unit load of 1 kN at midspan with resulting member forces">

| Member | N (kN) | n | L (m) | NnL | AE (kN) | Δ (mm) |
|---|---:|---:|---:|---:|---:|---:|
| T0T1 ×2 | −6.25 | −0.5 | 2 | 12.5 | 25 508 | 0.49 |
| T1T2 ×2 | −10 | −1.0 | 2 | 40.0 | 25 508 | 1.57 |
| T2T3 ×2 | −11.25 | −1.5 | 2 | 67.5 | 25 508 | 2.65 |
| B1B2 ×2 | 6.25 | 0.5 | 2 | 12.5 | 12 313 | 1.02 |
| B2B3 ×2 | 10 | 1.0 | 2 | 40.0 | 12 313 | 3.25 |
| T0B1 ×2 | 8.84 | 0.707 | 2.828 | 35.4 | 12 313 | 2.87 |
| T1B1 ×2 | −6.25 | −0.5 | 2 | 12.5 | 21 112 | 0.59 |
| T2B2 ×2 | −3.75 | −0.5 | 2 | 7.5 | 21 112 | 0.36 |
| T3B3 ×1 | −2.5 | −1.0 | 2 | 5.0 | 21 112 | 0.24 |
| T1B2 ×2 | 5.30 | 0.707 | 2.828 | 21.2 | 12 313 | 1.72 |
| T2B3 ×2 | 1.77 | 0.707 | 2.828 | 7.1 | 12 313 | 0.57 |
| **Total** | | | | **261.1** | | **15.3** |

That gives 15.3 mm, well under the 25 mm limit.

The two trusses also have to be tied together so the bridge works in 3D. There is a floor beam at every top joint carrying the deck, and a strut at every bottom joint, with diagonals between the struts so the bottom can't rack sideways:

<img src="{{ '/assets/truss-design/bracing.svg' | relative_url }}" alt="End view of the bridge cross-section and plan view of the bottom bracing">

Finally, we calculate the total structural mass (mass = A × L × ρ) and double check the forces and deflection with the self-weight included:

| Item | Section | Length | Mass |
|---|---|---:|---:|
| Top chords | CHS 60×2 | 24.0 m | 23.6 kg |
| Verticals | CHS 50×2 | 20.0 m | 16.3 kg |
| Bottom chords + diagonals | CHS 30×2 | 49.9 m | 23.7 kg |
| Floor beams (×7) | RHS 80×40×3 | 14.0 m | 25.9 kg |
| Bottom struts (×5) | CHS 35×2 | 10.0 m | 5.6 kg |
| Bottom diagonals (×4) | CHS 30×2 | 11.3 m | 5.4 kg |
| Connections | +15% | | 15.1 kg |
| **Total** | | | **115.6 kg (1.13 kN)** |

The self-weight is spread out like the design load, so it scales every force by (30 + 1.13)/30 = 1.038. The top chord goes to 11.68 kN, so its FoS = 26.5 / 11.68 = **2.27**, and the deflection becomes 15.3 × 1.038 = **15.9 mm**. Both still pass.

For comparison, here is how the other options I looked at worked out:

| Design | Truss mass | Deflection | Min FoS | Result |
|---|---:|---:|---:|---|
| Warren deck, 4 @ 3 m | 78.2 kg | 11.9 mm | 2.38 | Heavier |
| Pratt through, h = 2 m | 63.2 kg | 12.6 mm | 0.11 | Top chord buckles sideways |
| Pratt deck, h = 3 m | 87.8 kg | 9.1 mm | 2.01 | Heavier |
| **Pratt deck, h = 2 m** | **63.6 kg** | **15.9 mm** | **2.27** | **Chosen** |

Going to 3 m deep lowers the chord force to 7.50 kN, but the verticals still carry 6.25 kN and get 50% longer, so they need much bigger tubes. 2 m ended up lighter.

## Final Design

<img src="{{ '/assets/truss-design/final-design.svg' | relative_url }}" alt="Final truss design with member sizes and forces">

A 12 m Pratt deck truss bridge, 2 m deep with six 2 m panels, made from 6061-T6 aluminium tubes. It weighs 115.6 kg in total, has a minimum FoS of 2.27 and deflects 15.9 mm.

If I took this further, I would:

1. Make sure the deck is bolted down well enough to act as a shear diaphragm, since it is what braces the top chords. Otherwise, add X-bracing at deck level (about 8 kg more).
2. Add counter-diagonals in the two middle panels. If people crowd onto only one half, the middle diagonals can go into compression, and a CHS 30×2 buckles at only 3.7 kN.
3. Check footfall vibration against the 1.5–2.5 Hz walking range, and isolate steel bolts from the aluminium so they don't corrode.
