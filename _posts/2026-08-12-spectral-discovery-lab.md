---
layout: post_notes
title: "A Small Research Lab for Spectral Conjectures"
date: 2026-08-12
---

What would it take to make computational exploration of matrix-spectral conjectures more systematic and reproducible? **Spectral Discovery** is an early Python framework for experimenting with that question.

The pipeline generates candidate conjectures, runs matrix experiments, checks resolvent and pseudospectral properties, and searches for counterexamples. When it finds one, a shrinking step aims to reduce it to a smaller, easier-to-inspect example. Experiments and provenance are recorded in SQLite, and the project includes a Lean-verifier component as a starting point for formalization attempts.

The current demo uses a deterministic mock language-model provider, so it is a research harness for testing the workflow—not a claim that an AI has independently proved new mathematics.

- [Source code, tests, and setup](https://github.com/OleBo/spectral-discovery)

How should a computational conjecture-discovery tool communicate the difference between an interesting experimental pattern and a verified theorem?
