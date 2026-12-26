# TensorScript · A working mathematical reference

[Feynman diagrams and QED](https://github.com/nemonesciat/TensorScript/wiki/Feynman)

[Theories, axioms and proof dependencies](https://github.com/nemonesciat/TensorScript/wiki/Axioms)

[Diagrammatic proof laboratory](https://github.com/nemonesciat/TensorScript/wiki/Diagram-Proof)

[Diagram translator and equivalence](https://github.com/nemonesciat/TensorScript/wiki/Diagram-Translator)

[Additive maps and rank–nullity](https://github.com/nemonesciat/TensorScript/wiki/Rank-Nullity)

[Dimension-independent map laws and linear certificates](https://github.com/nemonesciat/TensorScript/wiki/Linear-Certificates)

[Linear algebra and change of basis](https://github.com/nemonesciat/TensorScript/wiki/Linear-Algebra)

[Scalar extension and nonzero assumptions](https://github.com/nemonesciat/TensorScript/wiki/Scalar-Extension)

[Exact scalar domains](https://github.com/nemonesciat/TensorScript/wiki/Scalar-Domains) · [Mathematical conformance](https://github.com/nemonesciat/TensorScript/wiki/Conformance) · [Exact witnesses and counterexamples](https://github.com/nemonesciat/TensorScript/wiki/Finite-Evidence)

[Predicting the order of gradient updates](https://github.com/nemonesciat/TensorScript/wiki/Schedule-Order)

[Recovering laws from perturbations](https://github.com/nemonesciat/TensorScript/wiki/Reconstruction)

[Write a theorem](https://github.com/nemonesciat/TensorScript/wiki/Theorem-Language) · [Second Bianchi, commutators and proof costs](https://github.com/nemonesciat/TensorScript/wiki/Second-Bianchi)

[First Bianchi from one geometric hypothesis](https://github.com/nemonesciat/TensorScript/wiki/First-Bianchi)

[Proof paths and the minimum cost of a rewrite](https://github.com/nemonesciat/TensorScript/wiki/Proof-Paths)

[Guided language and proof roadmap](https://github.com/nemonesciat/TensorScript/blob/main/ROADMAP.md) · [Studio roadmap](https://github.com/nemonesciat/Tensor-Space/blob/main/ROADMAP.md)

[Studio views and tensor types](https://github.com/nemonesciat/TensorScript/wiki/Studio-Views)

[Shared geometry and typed ports](https://github.com/nemonesciat/TensorScript/wiki/Shared-Geometry)

[Tensor gluing on overlapping regions](https://github.com/nemonesciat/TensorScript/wiki/Tensor-Gluing)

[Geodesic atlas and cut loci](https://github.com/nemonesciat/TensorScript/wiki/Geodesic-Atlas)

[Geodesic neighborhoods and reconstruction](https://github.com/nemonesciat/TensorScript/wiki/Geodesic-Neighborhoods)

[Covariant Taylor expansions and transport](https://github.com/nemonesciat/TensorScript/wiki/Covariant-Taylor)

[Local Geometry Inspector · Taylor comparisons](https://github.com/nemonesciat/TensorScript/wiki/Inspector)

[Intersections and local Jacobians](https://github.com/nemonesciat/TensorScript/wiki/Neighborhoods)

[Topology · sphere eversion](https://github.com/nemonesciat/TensorScript/wiki/Topology)

[Spacetime · light cones and geodesics](https://github.com/nemonesciat/TensorScript/wiki/Spacetime)

[Metric-compatible symbolic geometry](https://github.com/nemonesciat/TensorScript/wiki/Metric-Charts)

[Automatic covariant differentiation](https://github.com/nemonesciat/TensorScript/wiki/Connections)

[Abstract indices and the Bianchi identities](https://github.com/nemonesciat/TensorScript/wiki/Bianchi)

[Mathematical IR and symbolic algebra](https://github.com/nemonesciat/TensorScript/wiki/Algebra)

TensorScript describes a mathematical calculation as named steps. A step records its type, inputs and result. Start with a question you can check by hand. Then change one assumption and inspect what changes.

**[Look up a name](https://github.com/nemonesciat/TensorScript/wiki/Index) · [Browse the library](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Find a worked example](https://github.com/nemonesciat/TensorScript/wiki/Examples) · [Read the design history](https://github.com/nemonesciat/TensorScript/wiki/Provenance)**

[Discover rank and symmetry changes](https://github.com/nemonesciat/TensorScript/wiki/Discovery) · Scan a parameter and refine a transition.

[Compare metric strengths](https://github.com/nemonesciat/TensorScript/wiki/Notebook) · Replay an experiment and preserve observations.

[Build a recurrent laboratory network](https://github.com/nemonesciat/TensorScript/wiki/Live-Labs) · Compare immediate and delayed metric response.

[Explore the soap film](https://github.com/nemonesciat/TensorScript/wiki/Film) · Hold a wire fixed while changing the induced metric, area and local flux.

[Cross a seam](https://github.com/nemonesciat/TensorScript/wiki/Seams) · Follow a vector, a covector and a mixed tensor between coordinate grids.

[Carry a tensor around a Möbius band](https://github.com/nemonesciat/TensorScript/wiki/Holonomy) · Separate transport along a path from its closing identification.

[Run a diagram across geometries](https://github.com/nemonesciat/TensorScript/wiki/Diagrams) · Transport each port before evaluating its node.

[Sculpt a surface in 3D](https://github.com/nemonesciat/TensorScript/wiki/Sculptor) · Compare intrinsic and extrinsic curvature.

[Build a manifold and paint a metric](https://github.com/nemonesciat/TensorScript/wiki/Atlas) · Carry tensors across square edges.

[Draw a path and measure curvature](https://github.com/nemonesciat/TensorScript/wiki/Paths) · Compare transported tensors and shrink a loop to its first point.

## First calculation

A vector carries a displacement. A covector measures it. Can we move the measurement back through a linear transformation and obtain the same reading?

```text
space V = 2
space W = 3
A : V -> W = matrix(1,2,0,1,-1,3)
x : V = vector(2,1)
f : W* = covector(3,-2,1)
y = apply(A,x)
g = pull(f,A)
left = pair(f,y)
right = pair(g,x)
assert left = right
```

In [Tensor Space](https://nemonesciat.github.io/Tensor-Space/), open **Workbench → Labs → TensorScript**, paste the program and run it. Alternatively, use Node 24 in the repository and run `node src/cli.mjs run examples/pullback.tsr`. The file uses the equivalent indexed notation.

The forward route gives y = (4,1,1), then 3·4 − 2·1 + 1·1 = 11. The reverse route gives g = (2,7), then 2·2 + 7·1 = 11. Change the first coordinate of x from 2 to 3. Both readings should become 13. The [theory guide](https://github.com/nemonesciat/TensorScript/wiki/Theory) explains why they always agree.

[Read the notation guide](https://github.com/nemonesciat/TensorScript/wiki/Notation) for Einstein indices, slot order, common diagnostics and differences between evaluators.

## Choose a language section

| What you want to do | Where to start | What the result means |
| --- | --- | --- |
| Construct and contract arrays | [Exact algebra](https://github.com/nemonesciat/TensorScript/wiki/Exact) | Integer components in specified bases |
| Reuse a calculation or prove a map identity | [Definitions and reasoning](https://github.com/nemonesciat/TensorScript/wiki/Definitions) | Typed calls, finite checks or formal cancellation |
| Differentiate polynomials and integrate forms | [Charts](https://github.com/nemonesciat/TensorScript/wiki/Charts) | Exact coefficient operations and separate numerical quadrature |
| Compute a connection or curvature | [Frames](https://github.com/nemonesciat/TensorScript/wiki/Frames) | Real-valued samples at a coordinate point |
| Trace the assumptions of an inequality | [Bounds](https://github.com/nemonesciat/TensorScript/wiki/Bounds) | Conditional consequences in a partial order |

## Work with the implementation

- [Execution and interchange](https://github.com/nemonesciat/TensorScript/wiki/Execution) covers debugging, JSON, Lean, Tensor Space, recurrence and host functions.
- [Commands](https://github.com/nemonesciat/TensorScript/wiki/Commands) lists each command with an invocation. [Implementation directory](https://github.com/nemonesciat/TensorScript/wiki/Implementation) links exported symbols to source.
- [Theory](https://github.com/nemonesciat/TensorScript/wiki/Theory) derives four examples. [Provenance](https://github.com/nemonesciat/TensorScript/wiki/Provenance) links the project history, white paper and evidence policy.

This reference follows the source revision in the same checkout. The displayed development version identifies the language package. Tensor Space has its own release numbering.

[Rotational Ricci flow, cap surgery and Lean matrix import](https://github.com/nemonesciat/TensorScript/wiki/Ricci-Flow)

[Mathematical proof canvas and Lean export](https://github.com/nemonesciat/TensorScript/wiki/Proof-Canvas)

[Live laboratory nodes and connected simulations](https://github.com/nemonesciat/TensorScript/wiki/Live-Labs)

[Arithmetic realizations](https://github.com/nemonesciat/TensorScript/wiki/Arithmetic-Realizations)

---

[Home](https://github.com/nemonesciat/TensorScript/wiki/Home) · [Language index](https://github.com/nemonesciat/TensorScript/wiki/Index) · [Imports](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Examples](https://github.com/nemonesciat/TensorScript/wiki/Examples) · [CLI](https://github.com/nemonesciat/TensorScript/wiki/Commands)

TensorScript 0.54.0-dev.0 · [Maintain this reference](https://github.com/nemonesciat/TensorScript/blob/main/CONTRIBUTING.md)
