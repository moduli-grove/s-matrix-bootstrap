# The S-Matrix Bootstrap in 1+1 Dimensions

This report is my masters thesis on the *S*-Matrix Bootstrap which is a method of using numerical optimization to find physically consistent and realistic quantum field theories -- given only basic assumptions of reality, even if we don't know the exact equations that describe the underlying theory.

## Overview

The *S*-matrix is a mathematical object that relates incoming particle states into outgoing particle states -- in essence it encodes every possible interaction between particles and the likelihood of each interaction. Usually one would derive the *S*-matrix from the equations describing a quantum field and its associated particle states, but the hope of *S*-matrix theory is to calculate the *S*-matrix directly by only considering the physical constraints that it must obey, without needing to construct a quantum field theory in the first place.

## Physical Constraints

In order for an *S*-matrix to describe a realistic particle interaction, it must obey key laws of physics.

- **The Conservation of Probability:** the total probability of different possible outcomes can never be greater than certainty, or 100%. Quantum Mechanics is not a deterministic theory that calculates the exact outcome of a given physical process, but rather a theory that assigns probabilities to different systems and interactions and tracks how these probabilities evolve in time and space. As a result care must be taken to avoid nonsensical results such as the likelihood of the outcome of a physical process being greater or less than certainty. Mathematically, this is ensured by the imposition of a property called *unitarity*.
  
- **Causality:** causes must precede their effects. This is the same reason that nothing can travel faster than light, nor can things go backwards in time.
  
- **Crossing symmetry**

First we consider the *S*-matrix for two identical massive particles that scatter off each other, assuming that they are both restricted to traveling along one dimension. We show how this restrictive set up along with the conservation of momentum forces the *S*-matrix to depend only on the total center of mass-energy of the particles. Additionally, we find that since the particles cannot travel faster than light or travel backwards in time -- i.e. the scattering must obey causality -- than this is equivalent to implying that the *S*-matrix is an analytic function of complex numbers (in the upper half plane). Because of this we are able to treat it as the real limit of an analytic complex function.
