# How the reading shaped the research

This record connects reading to decisions documented in the research notes and
to separately dated recollections from the researcher.
A paper's presence in the collection or final bibliography does not by itself
show that it caused a decision. The links below distinguish documented uses,
comparisons, and questions the available records do not answer.

## Documented connections

### Combining design compression with reinforcement learning

The July 9 direction slides place two ideas together:

- Brown et al.'s *Deep Reinforcement Learning for Engineering Design through
  Topology Optimization of Elementally Discretized Design Domains*: the notes
  describe an agent removing material and using compliance as feedback, along
  with difficulty scaling a grid-based representation.
- Guo et al.'s *An Indirect Design Representation for Topology Optimization Using
  Variational Autoencoder and Style Transfer*: the notes describe compressing
  topology while preserving useful information.

The slides explicitly combine these into a proposal to use VAE dimension
reduction for RL-based topology optimization. This supports a concrete influence:
**the proposed agent would operate on a compressed design rather than directly
on all grid elements**. It does not establish that either paper supplied the
specific PPO algorithm or the eventual network architecture.

Evidence: [July direction slides, numbered slides 1–3](SOURCES.md#s03).
The [week-five notes](SOURCES.md#s15) also name the 2022 RL paper as a prototype
reference, but do not establish line-by-line code derivation.

### World Models as a contemporary VAE-and-control reference

The 2024 research-direction slide deck explicitly lists **World Models (2018)**,
attributed there to David Ha et al., under a section on VAE × RL in AI. The slide
summarizes three components: V for vision/compression using a VAE, M for RNN-based
memory, and C for control. Its introductory point is to compress the situation
with a VAE so an RL agent can make decisions more efficiently.

This records World Models as a **conceptual reference for combining learned
representations with control during the original research**, beyond its presence
in the saved PDF collection. It does not establish adoption of the paper's RNN
memory component in the topology prototype. The same slide also discusses DARLA
and variational state encoding as related representation-learning/RL work.

Evidence: [research-direction slides, section “VAE x RL”, numbered slide 19](SOURCES.md#s03).
The saved PDF is recorded in the [paper inventory](../references/paper-inventory.tsv)
as `misc/no(no)/VAE + RL (any)/Pure/World Models.pdf` inside `Desktop.zip`.

### Implementing the VAE and questioning its generality

Week-four notes explicitly identify the 2018 *An Indirect…* paper as a reference
for compressing topology with a VAE, then describe the implemented model and
reconstruction experiments. This connects Guo et al.'s representation idea to
**the early VAE experiments**, beyond its appearance in the bibliography.

Those notes also compare the limited range of the early model to a restricted
loading example in *Robust Topology Optimization Using Variational Autoencoders*.
The recorded takeaway is that broader generalization would require more varied
data. The earlier July slides also list that paper as an example of low-dimensional
latent optimization with a compliance surrogate. The evidence supports a
**comparison and motivation concerning generalization**, not adoption of its
complete optimization procedure.

Evidence: [week-four notes, opening and evaluation/future-plan sections](SOURCES.md#s14)
and [July slides, numbered slide 5](SOURCES.md#s03).

### Thinking about evaluation and problem families

Week-three notes discuss *Neural Reparameterization Improves Structural
Optimization* and its collection of test problems while considering which
boundary conditions to study. Nearby notes narrow the initial problem family
to beams on rectangular domains. This documents **benchmark/problem-selection
context**, but does not prove that the paper alone caused that restriction.

The July slides' 2022 review discussion emphasizes physical performance,
generalization, and legitimacy of a solver. This records the evaluation concerns
being considered; it does not show that all proposed checks were implemented.

Evidence: [week-three notes, boundary-condition discussion](SOURCES.md#s13)
and [July slides, numbered slide 8](SOURCES.md#s03).

### Moving toward interpolation between existing designs

Later editable notes begin with a discussion with the teaching assistant and a
reflection after a seminar. They contrast prior low-dimensional optimization
and “latent crossover” with the project's emerging aim: use existing optimized
designs to find a design for different conditions. This supports **a recorded
reframing through discussion and comparison with prior work**. The notes do not
identify a precise date or one paper as the cause of ending the RL direction.

The same notes compare candidate interpolators and describe scaled, weighted
k-NN as appealing because it is inexpensive compared with alternatives. The
final report likewise motivates k-NN by local consistency and computational
cost. Thus, **the recorded reason for choosing k-NN is available**, even though
an originating paper for that choice is not established.

Evidence: [later editable notes, opening discussion and interpolation sections](SOURCES.md#s07)
and [final report, section 4.2](SOURCES.md#s16).

## Researcher recollection: why the RL direction was dropped

In November 2026, while organizing this archive, the researcher explained that
his understanding of reinforcement learning in 2024 was not yet sufficient to
carry the proposed RL approach through. This was the reason he dropped that
direction. He continues to find the idea interesting. World Models also appears explicitly
in the original direction slides, as documented above.

This account supplies the personal reason for the change of direction. It is
retrospective testimony from the researcher, separate from the contemporaneous
weekly notes, which document the incomplete prototype. It does not establish a
precise date for the decision or an experimental assessment of the approach's
feasibility.

## Researcher recollection: reviewing the printed papers

On **December 3, 2026**, the researcher reported finding the following printed
papers in his cabinet and supplied short comments while reviewing them. This
confirms a physical reading collection and adds his remembered reasons for its
contents. These are **comments made in 2026**, not transcriptions of annotations
dated during the 2024 project. The printouts and any original annotations have
not been independently inspected for this archive. Titles below are normalized
for readability. Source: [researcher account R01](SOURCES.md#r01).

| Printed paper | Researcher's recalled connection to the project |
| --- | --- |
| *An Indirect Design Representation for Topology Optimization Using Variational Autoencoder and Style Transfer* | Made the research idea seem plausible by showing a VAE-based design representation. |
| *Robust Topology Optimization Using Variational Autoencoders* | Also made the idea seem plausible; the researcher additionally remembers the NVIDIA name as a notable association. This is a recollection, not an independently checked affiliation claim. |
| *Latent Crossover for Data-Driven Multifidelity Topology Design* | Remembered as an evolutionary-algorithm method, similar in its use of vector representations. This identifies a conceptual comparison, without establishing that its evolutionary procedure was adopted. |
| *Efficient Topology Optimization in MATLAB Using 88 Lines of Code* | Associated with Ole Sigmund, whom the researcher regarded as a leading authority in topology optimization. |
| *On the Use of Artificial Neural Networks in Topology Optimisation* | Also associated with Ole Sigmund; the researcher remembers a strongly critical stance toward data-driven optimization. This records his impression of the reading, not a quotation or a claim about Sigmund's personal attitude toward all such methods. |
| *Open-Source Codes of Topology Optimization: A Summary for Beginners to Start Their Research* | Served as a compilation of topology-optimization algorithms, including SIMP. |
| *World Models* | Inspired combining a VAE latent space with an RL optimization method. This personal account complements the explicit reference in the original direction slides. |
| *Variational State Encoding As Intrinsic Motivation In Reinforcement Learning* | Remembered for the idea of making proactive decisions without an immediate reward. This describes the idea the researcher took from the paper, not a claim that the project implemented intrinsic motivation. |
| *A 55-Line Code for Large-Scale Parallel Topology Optimization in 2D and 3D* | Considered a possible route for extending the research to 3D; this was an avenue considered, not a completed extension. |
| *Deep Reinforcement Learning for Engineering Design through Topology Optimization of Elementally Discretized Design Domains* | Regarded as a relevant implementation for the VAE + RL optimization idea. The account does not identify exact reused code or PPO implementation details. |
| *Multi-Fidelity Cost-Aware Bayesian Optimization* | Read as a design-optimization methodology using surrogate models to reduce reliance on costly function evaluations. |
| *Characterising Harmful Data Sources When Constructing Multi-Fidelity Surrogate Models* | Read for design optimization and problems associated with surrogate models. |

Taken together, the comments clarify several different roles: the VAE topology
papers supported the idea's plausibility; World Models supplied inspiration
for latent-space control; other papers offered implementation references,
alternative methods, critical perspectives, or possible extensions. These roles
do not establish one paper as the cause of the final k-NN method.

### Design-optimization laboratory context

The researcher explains that the laboratory where he worked focused on
**Design Optimization**. In his account, that setting helps explain why the
collection includes established topology-optimization methods, Sigmund-related
work, and surrogate-model literature alongside VAE and RL papers. This is his
explanation of the collection's context, not a claim that the laboratory assigned
each paper or selected each method.

The [laboratory website](https://idol.kaist.ac.kr/), checked December 3, 2026,
currently calls it the **AI-based Design Optimization Laboratory (AIDOL)**;
its footer retains **Innovative Design Optimization Laboratory**. That current
page does not establish when any name change occurred. The historical account
therefore uses the researcher's description of its design-optimization focus.
Here, established or traditional methods describe the research context; the
archive does not characterize surrogate modeling as obsolete.

## Recorded reading with thinner decision evidence

The final report cites foundational VAE, β-VAE, SIMP, and topology-optimization
literature. The saved collection also contains broader RL, representation-learning,
and multifidelity papers. These are recorded in the
[bibliography](../references/BIBLIOGRAPHY.md); the December account above clarifies
the remembered roles of several. Where neither contemporary notes nor a labeled
recollection connect a paper to a particular choice, its causal role remains open.

For example, the final study's 16-dimensional latent space and β-labeled model
snapshots document settings, but do not explain why those values were selected.
A β-VAE citation alone cannot supply that missing explanation.

## Remaining historical questions after the physical-paper review

The December 3 review supplied paper-specific influences and confirmed twelve
printouts. It did not resolve the following gaps in the historical account.
These are not proposed research work:

| Question | What is already recorded | What a physical note or recollection could add |
| --- | --- | --- |
| When was the move away from RL made? | The researcher has clarified the reason: his understanding of RL was not yet sufficient to carry the approach through | A dated note locating the decision in the project timeline |
| Which readings most directly changed the later method? | The December account identifies latent crossover as a comparison and the multifidelity papers as surrogate-model reading; later notes discuss GP/BO and alternative interpolators | Any further recollection or dated annotation linking a particular reading to the final k-NN decision |
| Why choose latent dimension 16 and the β settings? | Final settings and named model snapshots | The original tradeoff, trial comparison, or recommendation behind those choices |
| What supplied implementation details? | The December account identifies the elementally discretized RL paper as a relevant implementation; conceptual references and solver credits are preserved | Which tutorials, repositories, or paper algorithms supplied specific model/PPO details, and whether code was reused |

When additional material is available, record **the source, its date if known,
the idea taken from it, the resulting decision, and the affected experiment**.
Keep later researcher recollection labeled separately from contemporaneous
notes. Unanswered questions should remain unanswered rather than being filled
from what the final code happens to contain.
