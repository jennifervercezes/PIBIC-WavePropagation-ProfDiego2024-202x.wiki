# Scholarship Project PIBIC - WavePropagation 🌊
UFRJ Undergrad. Student Jennifer Vercezes Fernandes <br/>
Professor Diego Nunes Brandao <br/> 
2024-202x <br/> 
***
## Introduction

This project is a Numerical Simulation of 2D Wave Propagation using the Finite Differences Method (FDM). It transforms a continuous system of partial differential equations (PDE's) — specifically the wave equation — into a discrete computational model that allows real-time simulation, animation, and data analysis. 

We apply discrete numerical methods to approximate the solution of the second-order wave equation, which describes the dynamic behavior of wave-like phenomena in a 2D medium. These include physical processes like seismic waves, fluid surface oscillations or sound waves, in the case of this Project, it´s intended to map and animate the latter for easier analysis of Sismic Surveys captured by Geophones.


To perform this, the spatial domain (denoted as Ω) is represented as a 2D matrix, where each cell corresponds to a spatial point (x<sub>i</sub>,y<sub>j</sub>) in the discretized grid. The wave function at each point evolves over discrete time steps according to the finite difference approximation of the wave equation.

$\frac{\partial^2 u}{\partial t^2} = 𝑐[\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}] + f(t)$ , where:
* $\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}$ is the Laplacian of u in ℝ
* 𝑢(𝑥,𝑦,𝑡), as the wave amplitude at position (𝑥,𝑦) and time 𝑡
* 𝑐(𝑥,𝑦), as the wave speed (velocity of phenomena, wich can be uniform or spatially varying)
* 𝜓(𝑥,𝑦,𝑡), as the source term (e.g. external force or initial pulse)

## Spatial Domain Constraints

Omega is a non constrained Domain or continuous where the Problem is set, which shows the Differential nature of Dynamic Systems, said represents the continuous space that has been discretized into a finite matrix. Where Ω = [0,L<sub>𝑥</sub>] × [0,L<sub>𝑦</sub>] ⊂ ℝ² and T = [0,T<sub>final</sub>] ⊂ ℝ
where T is our time continuum.
* L<sub>𝑥</sub>, L<sub>𝑦</sub> are the physical lengths of the simulation domain in x and y directions
* Ω is a 2D rectangle in ℝ² area where the wave exists continuously
> Then, we discretize this domain into 𝑁<sub>𝑥</sub>, 𝑁<sub>𝑦</sub> points, giving us Δ𝑥 = L<sub>𝑥</sub> / 𝑁<sub>𝑥</sub>, and in a symmetrical manner, Δ𝑦 = L<sub>𝑦</sub> / 𝑁<sub>𝑦</sub>.

Discretizing this domain gives us a 2D matrix of dimensions 𝑁<sub>𝑥</sub> × 𝑁<sub>𝑦</sub>, corresponding to a bi-dimensional data structure for float pointers float[,]. This structure forms a 2D grid of natural-number pairs that will be used for simulating a grid of pixels as matrix indices in code, this represents a discrete function:

D<sub>h</sub> : ℕ × ℕ → (Bijection) ℕ <br/>
                (i,j) ↦ f(i,j) 

Denotated by the Set D<sub>h</sub> $\leq$(Finite Subset) ℕ × ℕ = {(i,j) ∣ i,j ∈ ℕ}, therefore D<sub>h</sub> = {(i,j) ∈ ℕ × ℕ ∣ 0 ≤ i < 𝑁<sub>𝑥</sub> ^ 0 ≤ j < 𝑁<sub>𝑦</sub>}. 


The Time (T) will also be discretized for reasons of limitations in floating points sizes and for enabling frame-based simulation or real-time computation, T<sub>h</sub>= {tⁿ ∣ nΔt}. Thus, the numerical solution becomes a discrete function:
uⁿ<sub>(i,j)</sub> ≈ u(x<sub>i</sub>,y<sub>j</sub>, tⁿ) ∈ ℝ.

As each value in uⁿ<sub>(i,j)</sub> represents the wave amplitude at time tⁿ and position (x<sub>i</sub>,y<sub>j</sub>), in resume, a snapshot of the wave field at a given time.

### Computational Boundaries and Efficiency

As Ω ⊂ ℝ² and T ⊂ ℝ  are domains over uncountably many points, having a cardinality of ∣Ω∣ = ∣ℝ²∣= \mathfrak{c} (Fraktur C) = $`2^{{ℵ1} Aleph One}`$ , therefore it's not computable in full. You cannot evaluate a function at every point of Ω because it would require infinitely uncountable operations. We discretize the Original Problem to get D<sub>h</sub> ⊂ ℕ² being Finite Cardinality Subset, as to simulate functions they neeed to be computable, countable, finite and representable in memory, so a discrete point sampling, as computation sets limits as:
* Finite memory ​allocation
* Finite number of operations able to perform
* Finite access to data and countable indexes
> This problem is solved by mapping a dense and continuous set into a finite, computable lattice. The Ω Domain is mapped onto ∣ℕ²∣ = ∣ℕ∣ = ℵo (Aleph Null), wich itself has countably infinite cardinality, but will be limited by its Subset ∣D<sub>h</sub>∣ with finite cardinality. The hability to limit this so the matrix is ran in integer increments for i,j comes from the definition of ℕ, oposed to the original problem formed by i,j cointained in ℝ, as they would be able to assume values irrational, transcendental, and non-representable numbers in the latter, which are not computable as these cannot be represented by binary segments. Instead of using ℝ, simulations will operate within the field of:
> 1. Floating-point numbers for values inside in the grid as 𝐹 (float) ⊂ ℚ ⊂ ℝ.
> 2. Integer or Long Integer for values of indexation in the grid, for matters of limitations in the definition in _for_ iterations.

## Matricial Updates
### Discretization — Finite Differences

## Stability — The CFL Condition
To ensure that the simulation remains stable and physically accurate, we must satisfy the CFL condition (Courant–Friedrichs–Lewy Condition). This condition ensures that the Numerical Method's speed is sufficient to capture the physical speed of the wave propagation, as the phenomenon must not travel faster than the grid can simulate it (how far the resolution allows). The CFL is described by the inequality:
$\frac{2𝑐}{sqrt(3)} \leq \frac{\Delta x}{\Delta t}$  , having:
* 𝑐, as the speed of the phenomenon
* Δ𝑥, as the variation in-axis or spatial resolution (grid spacing)
* Δ𝑡, as the variation or time step of the simulation
> Violating this condition results in numerical instability, often causing unrealistic oscillations or the simulation to blow up.

Rearranging this we are able to compute a safe deltat, that being: $\Delta t \leq \frac{\Delta x sqrt(3)}{2𝑐max}$

### Initial and Boundary Conditions

# Optimization
## GPU Instancing
## Shaders
### Resolution, Lights and Baking
### Pre-Rendering and Post-Processing
## Code Complexity — Big-O and Big-Ω

## Final Considerations

https://docs.github.com/pt/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions
https://github.com/github/docs/issues/15727
