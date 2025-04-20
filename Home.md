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

![wave (1)](https://github.com/user-attachments/assets/a68a86f8-9b12-498c-aa50-87d30537aa4d)
![wave (2)](https://github.com/user-attachments/assets/b51be6d3-487f-4f95-9f73-619ae7f3bb41)
![wave (3)](https://github.com/user-attachments/assets/8f04c202-bb42-4047-8173-6535310eacee)
![wave (4)](https://github.com/user-attachments/assets/e556277c-7f41-4dd6-83bf-86d4f531d960)
![wave (5)](https://github.com/user-attachments/assets/1e81347e-6223-4047-b7a7-37206bb4a033)


> **20th April 2025 V1.2**
* Uses a single mesh with particles (mapped vertices) as grid points, for better performance
* Added a mapped color gradient (heatmap) to demonstrate the wave's intensity
* Added a Material Map to generate the points using particles
* Added a public waveCount parameter to control how many wave sources appear at RunTime
* The Mesh Mapped Wave Need fixes to behave like the grid one while keeping the optimization of using a mesh.

***

## Documentation
## Conclusions
