# AHC Adaptive Step-Limit Update (πₐ clip)

**ID:** `eq-ahc-step-limit`  
**Tier:** derived  
**Score:** 81  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\theta_{R,k}=\theta_{R,k-1}+\mathrm{clip}(r_k,\,-\pi_{a,k-1},\,\pi_{a,k-1})
$$

## Description

Core AHC innovation: clip the residual to adaptive bounds ±πₐ. Prevents single-run glitches from causing a branch jump. The key robustness mechanism.

## Assumptions

- π_{a,k-1} is positive and represents a trusted local phase step-limit.
- Clipping to [-π_a, +π_a] is a valid monotone saturation nonlinearity.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
