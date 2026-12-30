# The S-Matrix bootstrap in 1+1 dimensions

This report is my masters thesis on the *S*-Matrix Bootstrap which is a method of using numerical optimization to find physically consistent quantum field theories given only basic assumptions of reality -- even if we don't know the exact equations that describe the underlying theory.

## Overview

The *S*-matrix is a mathematical object that relates incoming particle states to outgoing particle states following some scattering process. In essence it is an array of complex numbers that encode the likelihood of every way some quantum particles can scatter off each other. It is of central importance since scattering in high energy particle accelerators is the only way to directly observe fundamental physics. Usually one would derive the *S*-matrix from the equations that describe a quantum field. However this approach fails when the quantum field is too strong, and in most cases the equations might be unknown or might not even exist. The hope of *S*-matrix theory is to calculate the *S*-matrix directly by only considering the physical constraints that it should obey, without needing a quantum field theory in the first place. In this thesis we consider the scattering of two identical particles in a single spatial dimension.

### Physical constraints

For an *S*-matrix to describe a realistic particle scattering it must obey some key physical principles, which can be translated into mathematical constraints.

- **Lorentz invariance:** the scattering must obey the space-time symmetries of special relativity.

- **The conservation of momentum:** the total momentum of a scattering process should stay constant at any moment in time. For the scattering of two identical particles restricted to one spatial dimension (i.e. a line), the conservation of momentum along with *lorentz invariance* forces the *S*-matrix to depend only on a single variable: the total center of mass.

- **The conservation of probability:** the total probability of different outcomes of a particle scattering can never be greater than certainty, or 100%. Mathematically, this means that the *S*-matrix is a *unitary* matrix.
  
- **Causality:** causes must precede their effects. Mathematically this forces the *S*-matrix to be *analytic*. *Analyticity* is a nice property of complex functions that allows us to use powerful tools of complex analysis. From the analyticity of the *S*-matrix one can find *dispersion relations* which are a key tool of the numerical bootstrap method.
  
- **Crossing symmetry:** an antiparticle moving forwards in time looks exactly the same as its anti-partner moving backwards in time. Mathematically this means that several different physical scattering processes are in fact described by single analytic function via *analytic continuation*.

So how can we find the set of all the functions that satisfy these constraints? What are it's boundaries? And where can we find the quantum field theories that we already know?

### Translating physics to mathematics

The dispersion relation allows us to relate the key aspects of the physical scattering process to the analytic structure of the *S*-matrix. Physically we are considering the scattering of two identical particles, where the scattering is mediated by some unknown *exchange* particles who's mass and behavior depend on the underlying quantum field.

Through the dispersion relation, we see that every exchange particle manifests as *poles* of the scattering amplitude, which are singularities in the complex function where the value blows up to infinity. The location of the *pole* encodes the mass of the exchange particle while the *residue* of the pole encodes the exchange particles *coupling* or how strongly it interacts.

<!--
![Two poles at z=1 and z=3](cropped_poles.png)
--->

<p align="center">
  <img src="cropped_poles.png" alt="Two poles at z=1 and z=3" width="350">
</p>

### The numerical "bootstrap" or optimization

The dispersion relation lets us build a candidate *S*-matrix from a few ingredients: the masses and coupling strengths of the exchange particles, the value of the *S*-matrix at very high energies, and an unknown function describing what happens when there is enough energy to create new particles. By construction, every candidate is analytic and crossing symmetric.

The remaining challenge is that the unknown function could take infinitely many forms. To handle this on a computer, we approximate it by its values at a finite number of energies, joined together by simple curves. We then ask a numerical optimizer a question such as: *given these particle masses, how strongly can the particles possibly interact without probabilities ever exceeding 100%?*

Repeating this for different masses traces out a boundary. Theories obeying our assumptions must lie within it, while anything outside is ruled out. Remarkably, some well-known theories sit right on the edge. For example, in certain mass ranges the optimizer recovers the *S*-matrix of the lightest "breather" (a bound state) in the sine-Gordon model, without ever being told the equations of that theory.

The name "bootstrap" comes from the idea of pulling yourself up by your own bootstraps. We learn about a theory purely from the requirement that it be self-consistent.
