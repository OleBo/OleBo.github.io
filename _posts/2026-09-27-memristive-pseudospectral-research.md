---
layout: post_notes
title: "Following Stability Along Memristive Network Trajectories"
date: 2026-09-27
---

Can a system escape from a stable equilibrium even when the usual local stability checks show no transient growth? This project explores that question in self-organizing memristive networks.

The repository is an independent, source-aligned computational study. It reconstructs a nonlinear network model with an orthogonal projector, several memristor window functions, and analytic Jacobians. Rather than relying only on the Jacobian at equilibrium, the analysis follows the time-varying tangent dynamics along nonlinear trajectories and tracks quantities such as the numerical abscissa, propagator growth, and resolvent-based diagnostics.

An important part of the work is documenting what the available source material does—and does not—specify. The numerical results are a reproducible reconstruction, not a claim of exact replication of every result in the original paper.

- [Research notes and reproducibility details](https://olebo.github.io/memristive-pseudospectral/)
- [Source code and tests](https://github.com/OleBo/memristive-pseudospectral)

I’m interested in how best to distinguish equilibrium stability from genuinely trajectory-dependent mechanisms. Which diagnostics would you trust most for that comparison?
