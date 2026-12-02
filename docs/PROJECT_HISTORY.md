# Project history

This project was undertaken through the **2024 Summer/Fall KAIST Undergraduate
Research Program (URP)**. Its ambition was to reuse experience from solved
structural-design problems so that related new problems could be solved with
less effort.

This account combines the original proposal and research notes with the
researcher's retrospective explanations given during archiving in 2026.
Original records establish what was proposed and implemented; recollections
explain his motivation and experience. The latter are catalogued as
[R01](../research/SOURCES.md#r01), [R02](../research/SOURCES.md#r02), and
[R03](../research/SOURCES.md#r03).

## Original direction: reinforcement learning in latent space

The original pitch was **VAE × RL for topology optimization**. A variational
autoencoder would compress structures into latent vectors; a policy would
navigate that representation, decode candidate structures, and receive feedback
from their mechanical performance. The hope was that learning to solve problems
in this smaller representation would make difficult design problems easier.
The submitted proposal was titled **Reinforcement Learning based Topology
Optimization utilizing VAE Latent Vectors**. Sources:
[proposal](../research/SOURCES.md#s05) and
[direction slides](../research/SOURCES.md#s03).

The researcher recalls that the VAE topology papers made the idea seem plausible.
*World Models* inspired the connection between learned representations and
control, and is explicitly referenced in the original slides. The project did
not implement the complete World Models architecture. The
[reading record](../research/READING_INFLUENCES.md) places these influences within
the researcher's confirmed encounter order for twelve papers.

## A challenge to the motivation

The researcher remembers *On the Use of Artificial Neural Networks in Topology
Optimisation*, coauthored by Ole Sigmund, as a particularly discouraging and
valuable reading. It sharpened a question that stayed with him: why spend
computation generating examples and learning an approximate solver if the new
problem could instead be solved directly?

This is his account of the argument he took from the survey and its effect on
his morale. The lesson concerns the total computational cost and reliability of
learned methods compared with direct optimization. It does not assume that a
conventional topology optimizer guarantees a global optimum.

The laboratory's design-optimization focus helps explain the mix of established
numerical methods, surrogate modeling, and newer representation-learning ideas
in the collected reading. The researcher later explored multifidelity methods
and their limitations as part of that context.

## What made the original ambition difficult

Early work generated SIMP designs and explored VAE reconstruction and small
latent spaces. Week-five notes describe an actor–critic/PPO prototype, but
explicitly record that it had not been fully integrated with the pretrained
VAE. The [development notes](../research/development-notes.md) connect these
stages to the preserved datasets and notebooks.

In his retrospective account, the researcher says his understanding of RL was
not sufficient to realize the idea. Reward design was one concrete difficulty.
He was also unfamiliar with using ChatGPT as an aid at the time. He recalls
feeling that the conceptual support available from the laboratory and teaching
assistant did not match what the proposed approach needed, which further
lowered his morale. This describes his experience of the advising relationship.
The contemporary notes also record discussion with the teaching assistant and
reflection after a seminar; those discussions appear in the later reframing.
Sources: [week five](../research/SOURCES.md#s15),
[later notes](../research/SOURCES.md#s07), and [recollection](../research/SOURCES.md#r03).

These technical and personal constraints explain his decision to narrow the
question. Its exact date remains unspecified.

## Later direction: interpolate between known designs

The eventual question was smaller: could existing optimized designs be encoded,
combined for a new set of conditions, and decoded into a useful candidate
structure? In the researcher's retrospective phrasing, this was generating a
“solution-shaped shape” through latent interpolation.

The experiments went beyond visual resemblance by comparing structural
compliance. The September notebook explores one-variable spline interpolation
of latent vectors. The final study uses a 64×32 simply supported beam with three
varying conditions: load location, angle, and volume fraction. It finds neighbors
in condition space, averages their latent vectors, and decodes the result.
Sources: [later notes](../research/SOURCES.md#s07),
[September notebook](../notebooks/earlier_vae/topo_VAE_0925.ipynb), and
[final report](../research/SOURCES.md#s16).

## Outcome and perspective

The final report, **Topology Optimization Utilizing VAE Latent Vector**, describes
10,000 base designs and 2,500 target cases, comparing neighbor counts of 1, 3, 5,
and 10. It reports many compliance ratios near one and worsening extreme errors
with larger neighbor counts. The [final-study summary](../research/final-study.md)
retains the reported findings, evaluation limitations, and later code-inspection
qualifications.

The completed work is an exploratory interpolation study. The original ambition
to learn a latent-space optimization policy remained unfinished. The researcher
continues to find that ambition interesting, while retaining the survey's
challenge about whether learned methods justify their cost and approximation.

The original repository ends with a December 27, 2024 commit. Archive organization
began in November 2026, and the researcher added recollections in December 2026.
Code, notebooks, datasets, and saved results remain historical artifacts.
