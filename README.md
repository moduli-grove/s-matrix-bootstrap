# The S-Matrix bootstrap in 1+1 dimensions

This report is my masters thesis on the *S*-Matrix Bootstrap which is a method of using numerical optimization to find physically consistent quantum field theories given only basic assumptions of reality -- even if we don't know the exact equations that describe the underlying theory.

## Overview

The *S*-matrix is a mathematical object that relates incoming particle states to outgoing particle states following some scattering process. In essence it is an array of complex numbers that encodes the likelihood of all the ways some quantum particles can scatter off each other. Usually one would derive the *S*-matrix from the equations that describe a quantum field. However this approach fails if the quantum field is too strongly self-interacting, and in most cases the quantum field theory might be unknown or might not even exist. The hope of *S*-matrix theory is to calculate the *S*-matrix directly by only considering the physical constraints that it should obey, without needing a quantum field theory in the first place.

### Physical constraints

For an *S*-matrix to describe a realistic particle scattering it must obey some key physical principles, which can be translated into mathematical constraints.

- **The conservation of momentum:** the total momentum of a scattering process should stay constant at any moment in time.

- **The conservation of probability:** the total probability of different outcomes of a particle scattering can never be greater than certainty, or 100%. Mathematically, this means that the *S*-matrix is a *unitary* matrix.
  
- **Causality:** causes must precede their effects. Mathematically this forces the *S*-matrix to be *analytic*. *Analycity* is a nice property of complex functions that allows us to use powerful tools of complex analysis. From the analycity of the *S*-matrix one can find *dispersion relations* which are a key tool of the numerical bootstrap method.
  
- **Crossing symmetry:** an antiparticle moving forwards in time looks exactly the same as its anti-partner moving backwards in time. Mathematically this means that several different physical scattering processes are in fact described by single analytic function via analytic continuation.

""""""The central question: *the space of functions satisfying all of these is a convex set. What does it look like? Which corners and boundaries are physically realised?* Studying that space gives you rigorous, non-perturbative bounds, and sometimes it singles out known theories (e.g. the boundary of the allowed region can be saturated by integrable models in 2D, or by the pion S-matrix in the "pion bootstrap" in 4D).""""""""

### Branch cuts, poles, and residues

### Simplifying the setting of the problem

We consider the *S*-matrix for the elastic scattering of two identical particles restricted to only one spatial dimension (i.e. a line), which means the *S*-matrix is a function that depends only on the total centre of mass-energy of the system.

### The numerical "bootstrap" or optimization

Taking these facts together, we can interpret the analytic structure of the two particle scattering amplitude. The dispersion relation
