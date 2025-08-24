# FEniCS Simulations: Diffusion and Cahn-Hilliard Models

This repository contains a Jupyter notebook (**`Simulations_Fenics.ipynb`**) implementing **numerical simulations** using the **FEniCS finite element library** in Python.The notebook focuses on solving **partial differential equations (PDEs)** for two distinct problems:

- **1D diffusion** with homogeneous Dirichlet boundary conditions
- **2D Cahn-Hilliard equation** for phase separation

---

## Overview

### 1. Simulation of 1D Diffusion with Homogeneous Dirichlet Conditions(and Drift for the other cases )

This simulation models **pure diffusion** in a 1D domain using the **finite element method** with an **implicit Euler scheme**.

#### Objective

Verify the implementation of:

- The **implicit Euler scheme**
- The **weak formulation** of the heat equation using **FEniCS**
- Governing Equation
- 
∂u/∂t = D * ∂²u/∂x² + f(x, t)


Where:

- **Diffusion coefficient**: $\( D = 0.2 \)$
- **Source term**: $\( f(x,t) = 0 \)$

#### Simulation Setup

- **Domain**: $\( x \in [0, 1] \)$
- **Initial condition**: $\( u(x,0) = \sin(\pi x) \)$
- **Boundary conditions**: Homogeneous Dirichlet → $\( u(0,t) = u(1,t) = 0 \)$

#### Numerical Parameters

| Parameter       | Value                |
| --------------- | -------------------- |
| Mesh            | 32 elements          |
| Function space  | Lagrange P1          |
| Time stepping   | Backward Euler       |
| Time step | Δt = 0.1 |
| Number of steps | 5                    |

#### Weak Formulation

Find u ∈ V such that for all v ∈ V:
∫ uⁿ⁺¹ v dx + Δt ∫ D ∇uⁿ⁺¹ · ∇v dx = ∫ uⁿ v dx

---

### 2. Simulation of Cahn-Hilliard Equation

This simulation solves the **Cahn-Hilliard equation**, a **nonlinear PDE** modeling **phase separation**, on a 2D **unit square** domain.

#### Governing System

The Cahn-Hilliard model solves for:

- **Concentration** $\( c \)$
- **Chemical potential** $\( \mu \)$

Derived from a **free energy functional**.

#### Model Parameters

| Parameter       | Symbol         | Value                  |
| --------------- | -------------- | ---------------------- |
| Surface tension |$\( \lambda \)$  | 0.01                   |
| Time step       |$\( \Delta t \)$ | $\( 5 \times 10^{-6} \)$ |
| Theta method    |$\( \theta \)$  | 0.5 (Crank-Nicolson)   |

#### Simulation Setup

- **Domain**: Unit square $ \([0,1] \times [0,1]\)$
- **Mesh**:$ \(96 \times 96\)$ elements
- **Function space**: Mixed FEM (P1 for both $\(c\)$ and $\(\mu\$))
- **Initial condition**: Random perturbation around $\(c = 0.63\)$, $\(\mu = 0\)$

#### Numerical Method

- Nonlinear solver: **Newton method**
- Linear solver: **LU decomposition**
- Convergence criterion: Relative tolerance $ \(10^{-6}\)$
- Time horizon: $\( T = 50 \times \Delta t \)$

#### Output

- Results are saved in **`output.pvd`**
- Visualization can be done using **ParaView**

---

## Requirements

To run the simulations, install the following dependencies:

```bash
pip install fenics mpi4py numpy matplotlib
```

### Dependencies

- **Python** ≥ 3.10
- **FEniCS** (DOLFIN)
- **mpi4py**
- **NumPy**
- **Matplotlib** *(optional, for visualization)*

---

## Running the Simulations

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Open the Jupyter Notebook

```bash
jupyter notebook
```

Then open **`Simulations_Fenics.ipynb`** and run the cells sequentially.

### 3. Visualize Results

- For **Diffusion**: plots are generated directly inside the notebook.
- For **Cahn-Hilliard**: open **`output.pvd`** in **ParaView**.

---

## Outputs

### Diffusion Simulation

- Computes \( u(x,t) \) over 5 time steps.
- Demonstrates **decay** of the initial sinusoidal profile.

### Cahn-Hilliard Simulation

- Saves \( c(x,y,t) \) at each time step in **`output.pvd`**.
- Displays Newton solver iterations and residual convergence.

---

## Notes

- The **diffusion simulation** serves as a simple validation of the FEniCS setup.
- The **Cahn-Hilliard model** is more complex, involving:
  - A nonlinear system
  - Small time steps
  - Fine mesh → ensures numerical stability
- For large-scale simulations, you can enable **parallel execution** using **MPI**:

```bash
mpirun -np 4 python3 Simulations_Fenics.ipynb
```

---

## 📄 License

This project is licensed under the **MIT License**.
