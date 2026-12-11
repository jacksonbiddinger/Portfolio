---
layout: project
title: Bridge Truss Design
description: Simple Truss Design Project
technologies:
  - Autodesk Fusion
featured: false   # change to true to always show this project on your home page
image: /assets/truss-design-images/truss-image.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---



For a class, we were asked to design a bridge truss, given some baseline requirements.

The project roughly consisted of:

1. Proposing a suitable truss configuration. 
2. Selecting appropriate material, cross-sectional geometry and dimensions of each member. 
3. Verifying that the structure meets the required factor of safety. 
4. Minimizing the total weight of the structure while satisfying all design requirements.

Initial Specifications:
<img src="{{ '/assets/truss-design/initial-requirements.png' | relative_url }}" alt="requirements">

As I began studying different truss configurations for this project, I came across two in particular, that seemed especially suited to meet our requirements: the Warren Truss, and the Pratt Truss.

The lightest working choice seemed to be a Pratt deck truss, properly bracing the upper chord which defends against buckling, and also providing a better view of the gorge from both sides, as an added bonus. We also don't have to worry about clearance below because the deck as there is a gorge. When I looked at the Warren truss configuration, it ended up heavier beacause of the long compression members, and a Pratt through truss didn't hold the top chord well enough to avoid buckling.

Here is the first sketch, with joints labeled, for convenience:
<img src="{{ '/assets/truss-design/sketch-1.jpeg' | relative_url }}" alt="sketch 1">

As seen in the sketch, I initially opted for a height of 2.0 meters (Required 2-3 meters). The simple reason for this was to minimize weight. I also set the angles at 90 and 45 degrees, as a simple starting point which I can modify later if needed. Generally I adopt a recursive approach, going for the lightest option at every turn, and optimizing/gaining some weight for safety if it didn't meet the standards.  

I then made a simple FBD with the distributed load and end reactions (no weight yet):

<img src="{{ '/assets/truss-design/sketch-2.jpeg' | relative_url }}" alt="sketch 2">

This is statically determinate, which makes it especially easy to work on!

Next, calculating member forces using the method of joints and symmetry:

IMG

This allows us to calculate max allowable stress in each area, and then select the ideal material and cross-section design:

IMG

Then, using Claude AI for the deflection analysis:

IMG

Finally, we calculate the total structural mass and double check deflection:

IMG
