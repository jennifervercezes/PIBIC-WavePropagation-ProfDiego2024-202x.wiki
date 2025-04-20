# Scholarship Project PIBIC-WavePropagation
UFRJ Undergrad. Student Jennifer Vercezes Fernandes 
Professor Diego Nunes Brandao 
2024-202x
***

## Goals 

> **19th April 2025 V1.0**
* 🎨 Inicial Idea Blurp to Adapt from the Original C code to C#
* Should solve 2D wave equation with CFL Condition checked
* Should adapt the code only for the case of an uniform velocity field (function c, case 1)
* Should Instance at Class Wave but Allocates only in Start() Method Call for flexibility of memory usage at RunTime.

> **20th April 2025 V1.1**
* Script Application done via MonoBehavior to the GameObject 
* Now Updates the simulation in RealTime using the Update() Method
* Uses a Grid Generated from Small Sprites to Animate the Wave Propagation
* Arcaic, Programatic and Probably Unrealistic Waves, but only meant to test the wave Animation Methods Available
* The complexity of code grows in a 2^n spawning GameObjects that Update every other frame in the Coroutine
* Shows Reflection for in finite grid with no attenuations (no transmission loss at interfaces because of reflection, diffraction, absorption or scattering) and shows patterns from bending effects with the interference of two or more waves shocking.

![MixedWaves-V1 1, size = 0.1](https://github.com/user-attachments/assets/c8663312-a1d8-4788-9c12-e384a7ef2810)

> **20th April 2025 V1.2**
* Uses a single mesh with particles (mapped vertices) as grid points, for better performance
* Added a mapped color gradient (heatmap) to demonstrate the wave's intensity
* Added a Material Map to generate the points using particles
* Added a public waveCount parameter to control how many wave sources appear at RunTime
* The Mesh Mapped Wave Need fixes to behave like the grid one while keeping the optimization of using a mesh.

***

## Documentation
## Conclusions
