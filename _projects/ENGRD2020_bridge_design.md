---
layout: project
title: Bridge Design
description: ENGRD 2020 Portfolio Project 
technologies:
  - 
featured: false   # change to true to always show this project on your home page
image: /assets/images/Fractal.png #replace
imagealt: fractal thing #also replace
---

>This pedestrian bridge design needed to meet a few criteria. It had to support a distributed load of 30kN, must have an appropriate truss design, cross-sectional geometry, and dimensions. It had to meet a FoS of 2, and must minimize weight under these constraints.
>
>First, I needed to choose a general truss design. A few common truss designs stood out for being less complicated structurally, and therefore easier to build. These were the Warren, Pratt, and Howe trusses. 
>
>As explained by [XTD Steel](https://xtdsteel.com/howe-truss-vs-pratt-truss/), the Howe truss has to have thick enough members to resist buckling. This is because the geometry of the Howe truss puts its diagonal members in compression. Because this would make the bridge heavier, I decided to exclude the Howe truss from consideration./
>Along the same line of thought, the Pratt truss puts its diagonal members in tension. Therfore, I decided to choose the Pratt truss for my bridge design.
>
>===================================================================
>
>This pedestrian bridge has multiple initial design requirements that my design must adhere to:
>
>:: Span: 12m\
>:: Truss Height: 2-3m\
>:: Bridge Width: 2.0m\
>:: Maximum Vertical Load: 30kN\
>:: Minimum Factor of Safety: 2.0\
>:: Maximum Allowed Vertical Deflection: 25mm\
>:: Support Conditions: Pin and roller\
>:: Structural Config: Planar, pin-jointed truss
>
> Using these design requirements and my chosed truss, I made a quick initial sketch.
>
![Fig 1.1](/assets/images/Fig_1_1.jpg)
>
>The next thing I needed to choose was the material of the bridge. Since a major objective of the design is to minimize weight, I decided against something like steel in favor of a lighter metal. I ultimately chose aluminum. Specifically, I chose aluminium 6061 because of its strength.
>
>This sacrifices some yield strength, but aluminium is much lighter than steel. (I also briefly considered wood, but that would have too low of an elastic modulus/shear modulus)
>
>===================================================================
>
>The next step was to analyze the internal forces within the truss members. To do this, I needed to construct a general FBD of the whole truss, and then deconstruct the truss by method of joints to determine the internal forces in each member.
>
![Fig 1.2](/assets/images/Fig_1_2.jpg)
>
>From there, I determined that the maximum internal force was 30kN. Using a factor of safety of 2.0, the yield stress of aluminium 6061, and the relationship betweed allowable stress and area, I determined that the cross sectional area of the members must be at least 193.5mm^2.
>
>===================================================================
>
>Then, I needed to determine the amount of deflection.