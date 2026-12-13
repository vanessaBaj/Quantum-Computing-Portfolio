# Quantum-Computing-Portfolio
Aspiring Researcher | Computational Quantum Physics | BSc Physics | MSc Data Science

# 🔬 Quantum Computational Physics & Data Scientific Simulation Portfolio
BLESSING BAJIE

## 🧭 Research Abstract

This portfolio documents my computational study of quantum mechanical systems using numerical methods, operator discretisation and scientific computing.

I start with systems that have known solutions, so I can test my numerical methods before applying them to harder problems. My aim is to build towards research that connects theoretical quantum mechanics with computational simulation.

## 🎯 Research Problem

Many quantum systems with complex potentials, external fields or boundary constraints have no closed-form solution. The question guiding my work is:

**How can quantum Hamiltonians be discretised and solved numerically while preserving Hermiticity, spectral stability and eigenstate orthogonality?**

## ⚛️ Research Interests

- Quantum spectral theory and eigenvalue problems
- Numerical solutions of the Schrödinger equation
- Finite difference discretisation of quantum operators
- Quantum systems under external potentials and perturbations
- Scientific machine learning for quantum systems (future direction)

## 🧪 Current Computational Projects

### 1. 1D Schrödinger Equation Solver

A matrix Hamiltonian approach to the time-independent Schrödinger equation for a particle in an infinite potential well.

- Finite difference discretisation of the second derivative
- Numerical diagonalisation of the Hamiltonian
- Wavefunction normalisation and visualisation

### 2. Quantum Harmonic Oscillator

A benchmark study using dense and sparse eigensolvers.

- Extraction of quantised energy levels
- Visualisation of eigenfunctions and nodal structure
- Comparison of sparse-solver energies with analytical values

### 3. Wavepacket Time Evolution

Time evolution of a Gaussian wavepacket in a harmonic potential using the split-operator method and FFT.

![Wavepacket time evolution](quantum_evolution.gif)

## 🧰 Computational Methods & Tools

- Python (NumPy, SciPy, Matplotlib)
- Numerical linear algebra
- Finite difference and spectral methods
- Scientific visualisation

## 📊 Numerical Validation

- The first six sparse-solver energies are within 5 × 10⁻⁵ of the analytical values
- Grid refinement moves the ground state energy from 0.499921 (200 points) to 0.499998 (1,200 points), towards the exact value of 0.5

![Convergence of the ground state energy](convergence.png)

## 🚀 Future Research Directions

- Quantum systems under magnetic and vector potentials (Aharonov–Bohm effects)
- Topological quantum systems and phase-dependent spectral behaviour
- Physics-Informed Neural Networks (PINNs) for quantum eigenproblems
- Machine learning for inverse Hamiltonian problems
- Computational condensed matter and quantum materials modelling

## 🧠 Research Vision

My long-term goal is to pursue postgraduate research and contribute to simulation methods for condensed matter physics, quantum information science and emerging quantum technologies.

## 📌 Notes

This repository is a work in progress and will grow as my research skills develop.
