# Development notes: from RL proposal to interpolation study

This summary connects the proposal, weekly notes, and later research notes to
the material in the repository. It describes the work as recorded at each stage;
ideas listed as plans in old notes are not assumed to have been completed.
For personal motivation and the reasons the question narrowed, read
[Project history](../docs/PROJECT_HISTORY.md).
[Reading influences](READING_INFLUENCES.md) records the reading chronology.

## Proposal and early direction

The proposal's title was **Reinforcement Learning based Topology Optimization
utilizing VAE Latent Vectors**. The goal was to reduce a high-dimensional design
to a small latent vector, then train an agent to change that vector. A finite-element
compliance calculation would provide feedback on the decoded design.

The early direction notes contrast element-by-element design changes with
learning to explore a compressed representation. They also discuss generalization
across loads, supports, and domain dimensions as research concerns.
Sources: [proposal](SOURCES.md#s05), [July direction notes](SOURCES.md#s03),
and [midterm record](SOURCES.md#s04).

## Dataset generation

Week-three notes describe the Python SIMP generator and boundary-condition
classes, including simply supported beams, bridges, cantilevers, MBB beams,
Michell beams, and Michell/Prager trusses. Design densities were saved as CSVs
and grouped figures were used for visual inspection.

The notes describe multiple rectangular grid sizes and initial settings such as
volume fraction 0.4, filter radius 2, and penalization 3. They record that finite-element
data generation was kept on the CPU after experiments with GPU transfers.
The [SIMP data](../data/simp/), [figures](../results/simp/),
[solver](../code/topopt_cholmod.py), and [boundary conditions](../code/bc_options.py)
preserve this work. Source: [week three](SOURCES.md#s13).

## VAE reconstruction and exploration

Week-four notes describe a fully connected VAE with a two-dimensional latent
space, trained for 200 epochs with batch size 32. Six input combinations were
explored: simple beam, bridge, simple+bridge, cantilever, Michell truss, and
cantilever+Michell truss. The notes describe successful visual reconstruction of
training examples along with blur in thin features.

The [earlier notebooks](../notebooks/earlier_vae/),
[input datasets](../data/earlier_vae/), and
[reconstruction outputs](../results/earlier_vae/) show these experiments. These
early settings differ from the final study's 16-dimensional VAE.
Source: [week four](SOURCES.md#s14).

## RL prototype

Week-five notes describe an actor–critic/PPO design. The actor changes a latent
vector, while the critic estimates reward. The notes use a 64×32 Michell truss,
a two-dimensional latent space, and compliance before/after a latent change as
an illustrative comparison.

They explicitly record that the RL agent/environment and the pretrained VAE had
not been completed as one integrated workflow. The archive therefore labels the
[RL notebooks](../notebooks/rl_prototypes/) and
[demo sketch](../code/demo.txt) as prototypes, not the final method.
Source: [week five](SOURCES.md#s15).

## Transition toward interpolation

Later editable notes discuss using existing optimal designs to estimate an
optimum for different conditions. They narrow the problem to a 64×32 simply
supported beam and three variables: load location, angle, and volume fraction.

Candidate interpolation techniques include RBFs, Gaussian processes, splines,
neural approximations, and k-NN. The notes describe a dictionary mapping each
condition tuple to its sample path and latent vector. They also outline the
10,000-base / 2,500-target workflow ultimately described by the final report.

The [September interpolation notebook](../notebooks/earlier_vae/topo_VAE_0925.ipynb)
and [GP example](../code/gp_demo.py) are retained as exploration. The
[final notebook](../notebooks/final_interpolation/topo_VAE_interpolation.ipynb)
and [final-study summary](final-study.md) describe the later k-NN method.
Sources: [later notes](SOURCES.md#s07), [method draft](SOURCES.md#s09), and
[final report](SOURCES.md#s16).

## Parameter choices and static inspection

The following combines the researcher's December 3, 2026 recollection
([R02](SOURCES.md#r02)) with inspection of the preserved source. It supplements
the contemporary record above; no research code or checkpoints were executed.

### Latent capacity and the MNIST reference

The researcher describes sixteen latent dimensions as an arbitrary capacity
choice: extra coordinates seemed to offer room to retain more information. He
remembers thinking two dimensions might suffice for the two initial loading
parameters and tentatively associates that starting point with an MNIST VAE
example. This records his intuition, not a proven minimum latent dimension.

The retained [MNIST example](../references/code/pytorch-mnist-VAE.ipynb) uses two
latent dimensions. Its VAE class structurally matches [VAE.py](../code/VAE.py)
after substituting the topology image's 2048-pixel reshape for MNIST's 784-pixel
reshape. The early topology notebook uses two dimensions, the September
notebook ten, and the final notebook sixteen. The exact upstream tutorial is
not identified by this comparison.

### β intent and effective arguments

The researcher does not recall the particular β selection. His remembered aim
was a representation with sensible interpolation, preferring straighter latent
trajectories. The loss weights KL regularization with β; it contains no explicit
curvature penalty.

The final notebook sets global `beta = 0.5`, but defines
`loss_function(..., beta=1.0)`. Training and testing omit that argument and thus
use **β=1.0 as saved**. The notebook mentions both 1 and 0.5, and artifact names
include 0.5, but nonsequential execution counts prevent reconstructing the
checkpoint training history from the saved source alone. The
[final-study summary](final-study.md) distinguishes reported settings from this
inspection finding.

### From one-variable splines to multi-variable inputs

The researcher recalls thinking about a one-variable latent curve and then a
two-variable surface, reconsidering bilinear interpolation, and choosing k-NN
while working with a larger latent space. He is unsure of the exact decision
sequence.

The September notebook implements `make_interp_spline(c_index, coords)`:
one position index maps to a ten-dimensional latent vector, which is decoded
and evaluated. The final notebook instead maps three condition variables to
sixteen coordinates, searching neighbors in normalized condition space and
averaging their latent outputs. Its randomly drawn samples are scattered rather
than a rectangular grid.

No bilinear implementation was found. Later notes list multivariate and
tensor-product splines and piecewise-linear alternatives; the final notebook
also contains a Gaussian-process alternative. High output dimensionality did
not require k-NN: the earlier spline already had vector-valued outputs.
Two inputs can describe a curved surface; bilinear interpolation is a grid-based
option rather than a requirement for all two-input mappings. The saved notes
and report explain k-NN through local relationships and computational cost.
