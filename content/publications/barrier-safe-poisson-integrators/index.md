---
title: "Barrier-Safe Poisson Integrators for Collision Avoidance via Symplectic Realizations"
authors:
  - D. Martín de Diego
  - me
date: "2026-12-05T00:00:00Z"
publication_types: ["manuscript"]
publication:
  name: "arXiv preprint arXiv:2612.08798"
summary: "Preprint."
featured: false
math: true
links:
  - type: preprint
    label: arXiv
    url: https://arxiv.org/abs/2612.08798

# Abstract source: https://arxiv.org/abs/2612.08798
abstract: |-
  Obstacle avoidance in Hamiltonian systems is often enforced by modifying the Hamiltonian,
  projecting the computed state, or altering the equations of motion. We instead encode a regular
  barrier function $b$, where $b>0$ is the safe zone, directly into the Poisson geometry.
  Using a Riemannian splitting into normal and tangential directions, we construct a smooth
  $b$-Poisson tensor on a cotangent bundle for which every Hamiltonian flow satisfies
  $\dot b=b\thinspace a_H$ near the obstacle boundary, for $a_H$ described in the text.
  Consequently, each connected component of $\lbrace b\neq0\rbrace$, and in particular the safe
  region $\lbrace b>0\rbrace$, is invariant independently of the Hamiltonian.

  At the discrete level, we build on the Karasev–Hamilton–Jacobi framework of
  [Cabrera, Martín de Diego, and Vaquero](https://arxiv.org/abs/2409.04342) to construct a method
  that is exactly safe and preserves the Poisson geometry to any prescribed finite order $n$.
  The construction extends to disjoint neighborhoods of obstacle boundaries, and numerical
  experiments confirm the predicted orders and demonstrate the prevention of barrier crossings.
---
