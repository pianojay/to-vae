# How the reading shaped the research

The researcher found twelve printed papers in his cabinet and reviewed them on
**December 3, 2026**. He subsequently confirmed that the list below is in his
**exact order of encounter**. It is a relative reading chronology, without dates
assigned to individual encounters. Sources: [R01](SOURCES.md#r01) and
[R03](SOURCES.md#r03).

The table records his remembered influences. The sections below connect them
to contemporary notes. Those notes, later recollections, and code inspection
supply different kinds of evidence; a paper's presence alone does not establish
adoption of its method. For the overall story, see
[Project history](../docs/PROJECT_HISTORY.md).

## Researcher recollection: reviewing the printed papers

| Encounter | Paper | Recalled role |
| --- | --- | --- |
| 1 | *An Indirect Design Representation for Topology Optimization Using Variational Autoencoder and Style Transfer* | Made the VAE topology-optimization idea seem plausible. |
| 2 | *Robust Topology Optimization Using Variational Autoencoders* | Further supported that plausibility; the NVIDIA association stood out. NVIDIA is explicitly listed as an affiliation in the saved PDF. |
| 3 | *Latent Crossover for Data-Driven Multifidelity Topology Design* | An evolutionary-method comparison using vector representations. |
| 4 | *Efficient Topology Optimization in MATLAB Using 88 Lines of Code* | Associated with Ole Sigmund, whom the researcher regarded as a leading authority in topology optimization. |
| 5 | *On the Use of Artificial Neural Networks in Topology Optimisation* | A forceful challenge to the computational justification for learned optimization. The researcher found this discouraging but valuable; Sigmund is a coauthor. |
| 6 | *Open-Source Codes of Topology Optimization: A Summary for Beginners to Start Their Research* | A compilation of topology-optimization algorithms, including SIMP. |
| 7 | *World Models* | Inspiration for combining VAE representations with an RL policy to navigate them. |
| 8 | *Variational State Encoding As Intrinsic Motivation In Reinforcement Learning* | The idea of proactive exploration without immediate external reward. |
| 9 | *A 55-Line Code for Large-Scale Parallel Topology Optimization in 2D and 3D* | A possible route toward extending the work to 3D. |
| 10 | *Deep Reinforcement Learning for Engineering Design through Topology Optimization of Elementally Discretized Design Domains* | A relevant implementation reference for the VAE + RL optimization idea. |
| 11 | *Multi-Fidelity Cost-Aware Bayesian Optimization* | Design optimization using surrogate models and cheaper information to reduce costly evaluations. |
| 12 | *Characterising Harmful Data Sources When Constructing Multi-Fidelity Surrogate Models* | Problems and limitations associated with surrogate-model information in design optimization. |

These comments were made in 2026; they are not transcriptions of dated 2024
annotations. All twelve titles have saved digital PDFs in the external
collection. Their first-page identities, byte counts, and hashes were checked
against the [paper inventory](../references/paper-inventory.tsv); see
[verification record V01](SOURCES.md#v01). The physical printouts were reported
by the researcher rather than independently inspected.

## Documented connections

### Combining design compression with reinforcement learning

The July 9 direction slides combine Brown et al.'s element-removal RL approach
with Guo et al.'s VAE design representation. Their proposal is to let an agent
operate on compressed designs instead of directly on every grid element.
Week-five notes also name Brown et al. as a prototype reference. This documents
the conceptual combination; exact code reuse remains unspecified.
Evidence: [direction slides, slides 1–3](SOURCES.md#s03) and
[week five](SOURCES.md#s15).

### World Models as a contemporary VAE-and-control reference

Slide 19 explicitly cites *World Models (2018)* and summarizes VAE-based vision,
RNN memory, and control. It also discusses DARLA and variational state encoding.
This supports the researcher's recollection of latent-space control as an
inspiration. The topology prototype does not establish adoption of the RNN
component. Evidence: [direction slides, “VAE x RL”](SOURCES.md#s03).

### Implementing the VAE and questioning its generality

Week-four notes name Guo et al.'s *An Indirect…* paper when discussing the early
VAE implementation. They compare limited loading coverage with *Robust Topology
Optimization Using Variational Autoencoders* and identify more varied data as
necessary for broader generalization. July slides also discuss that paper's
latent optimization and compliance surrogate. Evidence:
[week four](SOURCES.md#s14) and [direction slides, slide 5](SOURCES.md#s03).

### Thinking about evaluation and problem families

Week-three notes discuss *Neural Reparameterization Improves Structural
Optimization* while considering benchmark boundary conditions. The paper is
additional reading beyond the twelve reported printouts. The July slides'
review discussion emphasizes physical performance, generalization, and the
legitimacy of a solver. Evidence: [week three](SOURCES.md#s13) and
[direction slides, slide 8](SOURCES.md#s03).

### Moving toward interpolation between existing designs

Later notes record discussion with the teaching assistant and reflection after
a seminar. They compare latent optimization and latent crossover with the aim
of using known optimized designs under new conditions. Candidate interpolators
include splines, Gaussian processes, and k-NN. The notes and final report favor
local relationships and computational cost in explaining k-NN. Evidence:
[later notes](SOURCES.md#s07) and [final report, section 4.2](SOURCES.md#s16).

## Researcher recollection: why the RL direction was dropped

The researcher first explained his limited RL understanding during archiving
in November 2026. His fuller December account adds reward-design difficulty,
discouragement from the survey's computational critique, and his experience of
insufficient conceptual support. The [project history](../docs/PROJECT_HISTORY.md#what-made-the-original-ambition-difficult)
presents this account alongside the incomplete prototype recorded in the weekly
notes. No precise pivot date is assigned.

### Design-optimization laboratory context

The researcher describes the laboratory's design-optimization focus as context
for the mix of established numerical, surrogate-model, VAE, and RL reading.
The [laboratory website](https://idol.kaist.ac.kr/), checked December 3, 2026,
uses AI-based Design Optimization Laboratory (AIDOL) and retains an Innovative
Design Optimization Laboratory footer. The page does not date the name change.
Source: [R01](SOURCES.md#r01).

## Researcher recollection: latent dimensions, β, and interpolation

The researcher remembers sixteen dimensions as an arbitrary capacity choice,
and β as a way to encourage meaningful interpolation. He also recalls thinking
about one-variable curves, multi-variable surfaces, and the eventual k-NN
choice. These explanations are recorded with the implementation evidence in
[Development notes](development-notes.md#parameter-choices-and-static-inspection).
Source: [R02](SOURCES.md#r02).

## Remaining historical questions after the physical-paper review

The original tutorial/repository attribution, specific PPO code provenance,
and effective β for each checkpoint remain unresolved. The particular β choice
is not remembered. The archive can retain these uncertainties; reconstructing
them or the precise RL pivot date is not required to understand the project.
The [bibliography](../references/BIBLIOGRAPHY.md) records further reading whose
specific influence has not been established.
