# Scholarship Project PIBIC - WavePropagation 🌊
UFRJ Undergrad. Student Jennifer Vercezes Fernandes <br/> 
Professor Diego Nunes Brandao <br/> 
2024-202x <br/> 
***
## Introduction

This project is a Numerical Simulation of 2D Wave Propagation using the Finite Differences Method (FDM). It transforms a continuous system of partial differential equations (PDE's) — specifically the wave equation — into a discrete computational model that allows real-time simulation, animation, and data analysis. 
<br/>
We apply discrete numerical methods to approximate the solution of the second-order wave equation, which describes the dynamic behavior of wave-like phenomena in a 2D medium. These include physical processes like seismic waves, fluid surface oscillations or sound waves, in the case of this Project, it´s intended to map and animate the latter for easier analysis of Sismic Surveys captured by Geophones.
<br/>
<br/>
To perform this, the spatial domain (denoted as Ω) is represented as a 2D matrix, where each cell corresponds to a spatial point (<x<sub>i</sub>>,<y<sub>j</sub>>) in the discretized grid. The wave function at each point evolves over discrete time steps according to the finite difference approximation of the wave equation.
<br/>
$\frac{\partial^2 u}{\partial t^2} = 𝑐[\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}] + f(t)$ 
, where $\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}$ , c is the velocity of the phenomena and f is a known function of time.

## Stability — The CFL Condition
To ensure that the simulation remains stable and physically accurate, we must satisfy the CFL condition (Courant–Friedrichs–Lewy Condition). This condition ensures that the Numerical Method's speed is sufficient to capture the physical speed of the wave propagation, as the phenomenon must not travel faster than the grid can simulate it. The CFL is described by the inequality:
$\frac{2𝑐}{sqrt(3)} \leq \frac{\Delta x}{\Delta t}$  , having:
* 𝑐, as the speed of the phenomenon
* Δ𝑥, as the variation in-axis or spatial resolution (grid spacing)
* Δ𝑡, as the variation or time step of the simulation
> Violating this condition results in numerical instability, often causing unrealistic oscillations or the simulation to blow up.
<br/>

## Spatial Domain, Constraints, Boundaries and Efficiency
Omega is a non constrained Domain or continuous where the Problem is set, which shows the Differential nature of Dynamic Systems, said represents the continuous space that has been discretized into a finite matrix. Where Ω = [0,L<sub>𝑥</sub>]×[0,L<sub>𝑦</sub>] ⊂ ℝ² and T=[0,T<sub>final</sub>] ⊂ R
where T is our time continuum.
* L<sub>𝑥</sub>, L<sub>𝑦</sub> are the physical lengths of the simulation domain in x and y directions
* Ω is a 2D rectangle in ℝ² area where the wave exists continuously
> Then, we discretize this domain into 𝑁<sub>𝑥</sub>, 𝑁<sub>𝑦</sub> points, giving us Δ𝑥 = L<sub>𝑥</sub> / 𝑁<sub>𝑥</sub>, and in a symmetrical manner, Δ𝑦 = L<sub>𝑦</sub> / 𝑁<sub>𝑦</sub>.
<br/>
Discretizing this domain gives us a 2D matrix of dimensions 𝑁<sub>𝑥</sub> × 𝑁<sub>𝑦</sub>, corresponding to a bi-dimensional data structure for float pointers float[,]. This structure forms a 2D grid of natural-number pairs that will be used for simulating a grid of pixels as matrix indices in code, this represents a function: 
> _D<sub>h</sub>_: ℕ × ℕ →(Bijection) ℕ 
<br/>
>                 (i,j) ↦ f(i,j) 
<br/>
, denotated by the Set _D<sub>h</sub>_ = ℕ × ℕ = {(i,j) ∣ i,j ∈ ℕ}. 
<br/>


<br/>
https://docs.github.com/pt/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions
## Conclusions