
# Awesome Category Theory, Type Theory & Artificial Intelligence

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg)](CONTRIBUTING.md)
[![Research](https://img.shields.io/badge/Focus-Research-purple.svg)](#research-directions-and-open-problems)

A comprehensive, research-oriented index of **Category Theory, Type Theory, Mathematical Logic, Formal Methods, and their applications to Artificial Intelligence**.

This repository connects mathematical foundations with computational semantics, machine learning architectures, representation learning, probabilistic reasoning, neuro-symbolic systems, automated theorem proving, and formally verified AI.

It covers both established applications and emerging research directions, emphasizing mathematically rigorous contributions, computational implementations, and opportunities for further research.

> **Central research objective:** Understand how categorical structures, type-theoretic foundations, logical systems, and compositional mathematical abstractions can contribute to the design, interpretation, verification, and generalization of artificial intelligence systems.

---

## Table of Contents

- [Awesome Category Theory, Type Theory \& Artificial Intelligence](#awesome-category-theory-type-theory--artificial-intelligence)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Research Scope and Classification](#research-scope-and-classification)
    - [Research maturity](#research-maturity)
    - [Difficulty](#difficulty)
    - [Literature categories](#literature-categories)
    - [Entry metadata](#entry-metadata)
- [Mathematical Foundations](#mathematical-foundations)
  - [3.1 Category Theory](#31-category-theory)
    - [Basic categorical structures](#basic-categorical-structures)
    - [Further reading](#further-reading)
  - [3.2 Higher Category Theory](#32-higher-category-theory)
  - [3.3 Applied Category Theory](#33-applied-category-theory)
  - [3.4 Categorical Logic and Topos Theory](#34-categorical-logic-and-topos-theory)
  - [3.5 Sheaf Theory and Cohomology](#35-sheaf-theory-and-cohomology)
  - [3.6 Categorical Algebra](#36-categorical-algebra)
  - [3.7 Categorical Probability and Causality](#37-categorical-probability-and-causality)
  - [3.8 Differential Categories and Categorical Calculus](#38-differential-categories-and-categorical-calculus)
- [Type Theory and Formal Foundations](#type-theory-and-formal-foundations)
  - [4.1 Foundations of Type Theory](#41-foundations-of-type-theory)
  - [4.2 Dependent Type Theory](#42-dependent-type-theory)
  - [4.3 Homotopy Type Theory](#43-homotopy-type-theory)
  - [4.4 Cubical Type Theory](#44-cubical-type-theory)
  - [4.5 Linear and Modal Type Theory](#45-linear-and-modal-type-theory)
  - [4.6 Refinement Types and Program Logic](#46-refinement-types-and-program-logic)
  - [4.7 Type-Theoretic Semantics](#47-type-theoretic-semantics)
- [Category Theory × Type Theory](#category-theory--type-theory)
    - [Core connections](#core-connections)
    - [Important research resources](#important-research-resources)
    - [AI research connections](#ai-research-connections)
- [Category Theory for Artificial Intelligence](#category-theory-for-artificial-intelligence)
  - [6.1 Categorical Machine Learning](#61-categorical-machine-learning)
  - [6.2 Categorical Deep Learning](#62-categorical-deep-learning)
  - [6.3 Categorical Neural Architectures](#63-categorical-neural-architectures)
  - [6.4 Compositional Machine Learning](#64-compositional-machine-learning)
  - [6.5 Geometric and Topological Deep Learning](#65-geometric-and-topological-deep-learning)
  - [6.6 Representation Learning](#66-representation-learning)
  - [6.7 Graph Neural Networks](#67-graph-neural-networks)
  - [6.8 Knowledge Representation and Ontologies](#68-knowledge-representation-and-ontologies)
  - [6.9 Probabilistic Machine Learning](#69-probabilistic-machine-learning)
  - [6.10 Causal Inference](#610-causal-inference)
  - [6.11 Reinforcement Learning and Decision Processes](#611-reinforcement-learning-and-decision-processes)
  - [6.12 Natural Language Processing and QNLP](#612-natural-language-processing-and-qnlp)
- [Type Theory for Artificial Intelligence](#type-theory-for-artificial-intelligence)
  - [7.1 Automated Theorem Proving](#71-automated-theorem-proving)
  - [7.2 AI-Assisted Formalization](#72-ai-assisted-formalization)
  - [7.3 Neuro-Symbolic AI](#73-neuro-symbolic-ai)
  - [7.4 Program Synthesis and Induction](#74-program-synthesis-and-induction)
  - [7.5 Probabilistic Programming](#75-probabilistic-programming)
  - [7.6 Verified Machine Learning](#76-verified-machine-learning)
  - [7.7 Large Language Models and Foundation Models](#77-large-language-models-and-foundation-models)
  - [7.8 Agentic AI and Multi-Agent Systems](#78-agentic-ai-and-multi-agent-systems)
- [Additional AI Research Domains](#additional-ai-research-domains)
- [Formal Verification, Safety and Trustworthy AI](#formal-verification-safety-and-trustworthy-ai)
- [Software Libraries and Research Tools](#software-libraries-and-research-tools)
  - [10.1 Applied Category Theory](#101-applied-category-theory)
  - [10.2 Type Theory and Proof Assistants](#102-type-theory-and-proof-assistants)
  - [10.3 Formal Verification](#103-formal-verification)
  - [10.4 Machine Learning Frameworks](#104-machine-learning-frameworks)
  - [10.5 Probabilistic Programming](#105-probabilistic-programming)
  - [10.6 AI-Assisted Theorem Proving](#106-ai-assisted-theorem-proving)
  - [10.7 Knowledge Representation and Neuro-Symbolic AI](#107-knowledge-representation-and-neuro-symbolic-ai)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
  - [11.1 Formal Mathematics and Theorem Proving](#111-formal-mathematics-and-theorem-proving)
  - [11.2 Type-Theoretic Machine Learning](#112-type-theoretic-machine-learning)
  - [11.3 Categorical Machine Learning](#113-categorical-machine-learning)
  - [11.4 Benchmarking Principles](#114-benchmarking-principles)
- [Books and Monographs](#books-and-monographs)
  - [12.1 Category Theory](#121-category-theory)
  - [12.2 Applied Category Theory](#122-applied-category-theory)
  - [12.3 Type Theory and HoTT](#123-type-theory-and-hott)
  - [12.4 Higher Category Theory](#124-higher-category-theory)
  - [12.5 Machine Learning and Mathematical Foundations](#125-machine-learning-and-mathematical-foundations)
- [Courses and Lecture Notes](#courses-and-lecture-notes)
  - [13.1 Category Theory](#131-category-theory)
  - [13.2 Type Theory](#132-type-theory)
  - [13.3 Higher Category Theory](#133-higher-category-theory)
- [Research Groups and Communities](#research-groups-and-communities)
  - [14.1 Category Theory and Applied Category Theory](#141-category-theory-and-applied-category-theory)
  - [14.2 Type Theory and Formal Methods](#142-type-theory-and-formal-methods)
  - [14.3 Artificial Intelligence and Formal Reasoning](#143-artificial-intelligence-and-formal-reasoning)
- [Conferences and Workshops](#conferences-and-workshops)
- [Research Directions and Open Problems](#research-directions-and-open-problems)
  - [16.1 Categorical Foundations of Deep Learning](#161-categorical-foundations-of-deep-learning)
  - [16.2 Categorical Representation Learning](#162-categorical-representation-learning)
  - [16.3 Sheaf-Theoretic AI](#163-sheaf-theoretic-ai)
  - [16.4 Dependent-Type-Based AI](#164-dependent-type-based-ai)
  - [16.5 Homotopy-Theoretic and Higher-Categorical AI](#165-homotopy-theoretic-and-higher-categorical-ai)
  - [16.6 Categorical Probability and Causal Learning](#166-categorical-probability-and-causal-learning)
  - [16.7 Proof-Carrying AI](#167-proof-carrying-ai)
  - [16.8 Categorical Agentic AI](#168-categorical-agentic-ai)
  - [16.9 Recursive Self-Improvement and Formal Methods](#169-recursive-self-improvement-and-formal-methods)
  - [16.10 Universal Mathematical Foundations for AI](#1610-universal-mathematical-foundations-for-ai)
- [Recommended Research Pathways](#recommended-research-pathways)
  - [Pathway A — Categorical Foundations of Machine Learning](#pathway-a--categorical-foundations-of-machine-learning)
  - [Pathway B — Type Theory and Formal AI](#pathway-b--type-theory-and-formal-ai)
  - [Pathway C — Categorical Logic and Structured Knowledge](#pathway-c--categorical-logic-and-structured-knowledge)
  - [Pathway D — Higher Category Theory and AI](#pathway-d--higher-category-theory-and-ai)
  - [Pathway E — Categorical Agentic Systems](#pathway-e--categorical-agentic-systems)
- [Contributing](#contributing)
    - [What can be contributed?](#what-can-be-contributed)
    - [Inclusion criteria](#inclusion-criteria)
    - [Preferred source hierarchy](#preferred-source-hierarchy)
    - [Entry format](#entry-format)
- [Citation](#citation)
- [License](#license)

---

## Introduction

Category Theory and Type Theory offer complementary approaches to understanding the mathematical and computational structures underlying artificial intelligence.

Category Theory provides tools for describing:

- Compositionality and modularity.
- Mathematical structures and structure-preserving transformations.
- Functorial representations and invariance.
- Computational semantics.
- Probabilistic and causal models.
- Differentiation and optimization.
- Relationships between local and global structures.
- Higher-order mathematical abstractions.

Type Theory provides tools for describing:

- Computation and logical propositions.
- Dependently typed programs.
- Formal specifications and correctness.
- Proof-carrying computation.
- Computational interpretations of mathematical structures.
- Verified algorithms and software.
- Interactive theorem proving.
- Type-safe representations of structured information.

Their intersection offers particularly interesting opportunities for AI:

1. Compositional and structurally principled machine learning.
2. Categorical semantics for neural network architectures.
3. Type-safe and formally specified AI systems.
4. Proof-carrying AI and verified reasoning.
5. Structured representation learning.
6. Categorical approaches to probabilistic and causal inference.
7. Mathematical foundations for neuro-symbolic systems.
8. Higher-order models of computation and intelligence.

This repository aims to organize these connections into a coherent research knowledge base.

## Research Scope and Classification

### Research maturity

Every application-oriented entry should be classified using the following scheme:

| Classification | Meaning |
|---|---|
| Established | Demonstrated results, reproducible implementations, or sustained research programmes |
| Developing | Substantial theoretical results and initial computational applications |
| Emerging | New proposals, preliminary experiments, or open research directions |
| Foundational | Mathematical results or computational tools relevant to the research area |

These labels describe the maturity of the application, not the mathematical quality of a paper.

### Difficulty

| Level | Description |
|---|---|
| Introductory | Accessible introductions and basic mathematical foundations |
| Intermediate | Undergraduate and early graduate material |
| Advanced | Graduate-level mathematics and theoretical computer science |
| Research | Specialized research papers, monographs, and advanced mathematical developments |

### Literature categories

- **Foundational:** Seminal papers and original mathematical constructions.
- **Theoretical:** Mathematical frameworks, definitions, propositions, and theorems.
- **Applied:** Papers implementing or evaluating mathematical methods in AI.
- **Survey:** Systematic reviews and literature surveys.
- **Emerging:** Recent research and exploratory directions.

### Entry metadata

Where available, each paper should provide:

| Field | Description |
|---|---|
| Title | Full publication title |
| Authors | Authors and collaborators |
| Year | Publication or preprint year |
| Venue | Journal, conference, workshop, or thesis institution |
| DOI | Persistent publication identifier |
| arXiv | Preprint identifier |
| Summary | Brief technical description |
| Mathematical structures | Relevant categorical, logical, or type-theoretic concepts |
| AI domain | Application or research domain |
| Maturity | Established, Developing, Emerging, or Foundational |
| Difficulty | Introductory, Intermediate, Advanced, or Research |
| Code | Implementation or supplementary software, if available |

Missing metadata should be explicitly marked as unavailable rather than guessed.

---

# Mathematical Foundations

## 3.1 Category Theory

### Basic categorical structures

- Categories and morphisms.
- Functors and natural transformations.
- Universal properties.
- Limits and colimits.
- Products and coproducts.
- Adjunctions.
- Monads and comonads.
- Equivalences and categorical invariants.
- Yoneda lemma.
- Kan extensions.
- Representable functors.

### Further reading

- [Category Theory in Context — Emily Riehl](https://emilyriehl.github.io/files/context.pdf)
- [Category Theory for the Sciences — David I. Spivak](https://mitpress.mit.edu/9780262028134/category-theory-for-the-sciences/)
- [Categories for the Working Mathematician — Saunders Mac Lane](https://link.springer.com/book/10.1007/978-1-4757-4721-8)
- [The Joy of Cats — Jiri Adamek, Horst Herrlich and George Strecker](https://www.tac.mta.ca/tac/reprints/articles/17/tr17.pdf)

**AI relevance:** compositional systems, transformations between representations, modular architectures, abstractions of computation, and mathematical semantics.

## 3.2 Higher Category Theory

Topics:

- 2-categories and bicategories.
- Pseudofunctors and pseudonatural transformations.
- Double categories.
- Multicategories and operadic structures.
- n-categories.
- Infinity-categories.
- Higher categorical limits and colimits.
- Higher adjunctions.
- Higher algebra.
- Higher topoi.

Resources:

- [Kerodon — Jacob Lurie](https://kerodon.net/)
- [Higher Topos Theory — Jacob Lurie](https://www.math.ias.edu/~lurie/papers/HTT.pdf)
- [Higher Algebra — Jacob Lurie](https://www.math.ias.edu/~lurie/papers/HA.pdf)
- [nLab](https://ncatlab.org/nlab/show/HomePage)

**AI relevance:** higher-order compositional systems, complex interaction structures, hierarchical abstractions, and semantics of structured computation.

## 3.3 Applied Category Theory

Core topics:

- Applied category theory.
- Symmetric monoidal categories.
- Compact closed categories.
- String diagrams.
- Wiring diagrams.
- Decorated cospans.
- Open systems.
- Compositionality.
- Operads and PROPs.
- Lawvere theories.
- Structured cospans.
- Categorical databases.

Key literature:

- [Seven Sketches in Compositionality — Fong and Spivak (2019)](https://arxiv.org/abs/1803.05316)
- [An Invitation to Applied Category Theory — Fong and Spivak](https://arxiv.org/abs/1803.05316)
- [Applied Category Theory — ACT conference proceedings](https://www.appliedcategorytheory.org/)
- [Categories for the Working Amthematician — Capucci and Gavranović](https://arxiv.org/abs/2203.16351)

## 3.4 Categorical Logic and Topos Theory

Topics:

- Elementary toposes.
- Grothendieck topoi.
- Internal languages.
- Subobject classifiers.
- Heyting algebras.
- Geometric logic.
- Categorical semantics of logic.
- Hyperdoctrines.
- Lawvere doctrines.
- Triposes.
- Geometric morphisms.
- Categorical models of computation.
- Topos-theoretic semantics.

Resources:

- [Sheaves in Geometry and Logic — Mac Lane and Moerdijk](https://link.springer.com/book/10.1007/978-1-4612-0927-0)
- [Sketches of an Elephant — Peter Johnstone](https://www.cambridge.org/core/books/sketches-of-an-elephant/)
- [Categorical Logic and Type Theory — Bart Jacobs](https://www.elsevier.com/books/categorical-logic-and-type-theory/jacobs/978-0-444-51349-0)

**AI relevance:** logical semantics, knowledge representation, contextual reasoning, formal semantics, and local-to-global consistency.

## 3.5 Sheaf Theory and Cohomology

Topics:

- Presheaves and sheaves.
- Cosheaves.
- Cellular sheaves.
- Sheaf cohomology.
- Derived functors.
- Sheaf Laplacians.
- Local-to-global consistency.
- Persistent sheaf theory.
- Sheaf neural networks.
- Sheaf-theoretic signal processing.

Literature:

- [Sheaf Theory: From Deep Geometry to Deep Learning — Ayzenberg et al. (2025)](https://arxiv.org/abs/2502.15476)
- [Sheaf Theory and Applications to Machine Learning — research entry point](https://arxiv.org/abs/2502.15476)
- [Sheaves in Geometry and Logic — Mac Lane and Moerdijk](https://link.springer.com/book/10.1007/978-1-4612-0927-0)

**AI relevance:** distributed representations, heterogeneous information, local-to-global inference, graph-based learning, and consistency constraints.

## 3.6 Categorical Algebra

Topics:

- Monads and comonads.
- Operads and properads.
- PROPs.
- Algebraic theories.
- Polynomial functors.
- Enriched categories.
- Profunctors.
- Distributors.
- Lenses and optics.
- Actegories.
- Algebraic effects.
- Distributive laws.
- Categorical algebraic structures.

**AI relevance:** architecture specification, modular learning, computational effects, structured transformations, and compositional model design.

## 3.7 Categorical Probability and Causality

Topics:

- Markov categories.
- Markov kernels.
- Stochastic maps.
- Bayesian inversion.
- Disintegration.
- Conditional independence.
- Causal models.
- Graphical models.
- Information-theoretic structures.
- Entropy.
- Statistical experiments.
- Probabilistic programming semantics.

Selected literature:

- [Causal Theories: A Categorical Perspective on Bayesian Networks — Fong (2013)](https://arxiv.org/abs/1301.6201)
- [Disintegration and Bayesian Inversion via String Diagrams — Cho and Jacobs (2017)](https://arxiv.org/abs/1709.00322)
- [A Synthetic Approach to Markov Kernels, Conditional Independence and Theorems on Sufficient Statistics — Fritz (2019)](https://arxiv.org/abs/1908.07021)
- [Representable Markov Categories and Comparison of Statistical Experiments — Fritz et al.](https://arxiv.org/abs/2010.07416)
- [Markov Categories and Entropy — Perrone](https://arxiv.org/abs/2212.11719)
- [The d-Separation Criterion in Categorical Probability — Fritz and Klingler (2023)](https://www.jmlr.org/papers/v24/22-0916.html)
- [Probabilistic Programming Interfaces for Random Graphs — Ackerman et al. (2024)](https://doi.org/10.1145/3632903)

## 3.8 Differential Categories and Categorical Calculus

Topics:

- Cartesian differential categories.
- Cartesian reverse differential categories.
- Differential categories.
- Tangent categories.
- Reverse derivative categories.
- Categorical differentiation.
- Automatic differentiation.
- Differentiable programming.
- Differential combinators.
- Categorical optimization.

Selected literature:

- [Cartesian Differential Categories Revisited](https://arxiv.org/abs/1208.4070)
- [Reverse Derivative Categories](https://arxiv.org/abs/1910.07065)
- [Categorical Foundations of Gradient-Based Learning](https://arxiv.org/abs/2103.01931)

---

# Type Theory and Formal Foundations

## 4.1 Foundations of Type Theory

Topics:

- Simply typed lambda calculus.
- Simply typed lambda calculus with products and sums.
- System F.
- System Fω.
- Calculus of Constructions.
- Martin-Löf type theory.
- Intuitionistic type theory.
- Constructive logic.
- Curry–Howard correspondence.
- Propositions as types.
- Computation and normalization.
- Type-theoretic semantics.

References:

- [Intuitionistic Type Theory — Per Martin-Löf](https://archive-pml.github.io/martin-lof/)
- [Programming Language Foundations in Agda](https://plfa.github.io/)
- [Type Theory and Formal Proof — Rob Nederpelt and Herman Geuvers](https://www.cambridge.org/core/books/type-theory-and-formal-proof/)
- [Types and Programming Languages — Benjamin C. Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/)

## 4.2 Dependent Type Theory

Topics:

- Dependent function types.
- Dependent pair types.
- Inductive families.
- Indexed inductive types.
- Universes.
- Identity types.
- Inductive and coinductive types.
- Higher-order dependent type theory.
- Type-level computation.
- Refinement and specification.
- Dependent pattern matching.

References:

- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)
- [Programming Language Foundations in Agda](https://plfa.github.io/)
- [Agda documentation](https://agda.readthedocs.io/)
- [Lean documentation](https://lean-lang.org/)

## 4.3 Homotopy Type Theory

Topics:

- Identity types.
- Paths and path spaces.
- Homotopy equivalences.
- Univalence.
- Higher inductive types.
- Synthetic homotopy theory.
- Truncation levels.
- Propositional truncation.
- Higher inductive quotients.
- Univalent foundations.

References:

- [Homotopy Type Theory: Univalent Foundations of Mathematics (2013)](https://homotopytypetheory.org/book/)
- [The Univalent Foundations Program](https://homotopytypetheory.org/)
- [UniMath](https://github.com/UniMath/UniMath)

## 4.4 Cubical Type Theory

Topics:

- Cubical sets.
- Cubical type theory.
- Computational univalence.
- Cubical Agda.
- Kan operations.
- Composition and transport.
- Higher-dimensional rewriting.
- Computational interpretations of identity types.

Resources:

- [Cubical Agda](https://agda.readthedocs.io/en/latest/language/cubical.html)
- [Cubical Type Theory](https://github.com/agda/cubical)

## 4.5 Linear and Modal Type Theory

Topics:

- Linear logic.
- Linear type systems.
- Affine types.
- Resource-sensitive computation.
- Modal dependent type theory.
- Necessity and possibility modalities.
- Contextual modal type theory.
- Monadic type theory.
- Effect systems.
- Computational modalities.

AI relevance:

- Resource-aware agents.
- Capability-safe tool use.
- Memory and state management.
- Effectful computations.
- Controlled access to external resources.

## 4.6 Refinement Types and Program Logic

Topics:

- Refinement types.
- Liquid types.
- Hoare logic.
- Separation logic.
- Dependent refinement types.
- Program invariants.
- Contract-based programming.
- SMT-assisted verification.
- Specification languages.

Resources:

- [F*](https://fstar-lang.org/)
- [Liquid Haskell](https://ucsd-progsys.github.io/liquidhaskell-blog/)
- [Dafny](https://dafny.org/)
- [Iris](https://iris-project.org/)

## 4.7 Type-Theoretic Semantics

Topics:

- Categorical semantics of type theory.
- Locally Cartesian closed categories.
- Comprehension categories.
- Categories with families.
- Categories with attributes.
- Display map categories.
- Contextual categories.
- Models of dependent type theory.
- Realizability.
- Type-theoretic semantics of computation.

---

# Category Theory × Type Theory

This section focuses on the mathematical interaction between the two disciplines.

### Core connections

1. Curry–Howard–Lambek correspondence.
2. Categorical semantics of dependent type theory.
3. Locally Cartesian closed categories.
4. Topos theory and internal languages.
5. Comprehension categories.
6. Categories with families.
7. Contextual categories.
8. Homotopy Type Theory and higher categories.
9. Univalent foundations.
10. Cubical type theory and higher-dimensional categorical structures.
11. Categorical models of computation.
12. Monads and computational effects.
13. Categorical logic and dependent types.
14. Linear logic and monoidal categories.
15. Modal type theory and categorical modalities.
16. Categorical semantics of programming languages.

### Important research resources

- [Categorical Logic and Type Theory — Bart Jacobs](https://www.elsevier.com/books/categorical-logic-and-type-theory/jacobs/978-0-444-51349-0)
- [Homotopy Type Theory](https://homotopytypetheory.org/book/)
- [Higher Topos Theory — Lurie](https://www.math.ias.edu/~lurie/papers/HTT.pdf)
- [Higher Algebra — Lurie](https://www.math.ias.edu/~lurie/papers/HA.pdf)
- [Kerodon](https://kerodon.net/)
- [UniMath](https://github.com/UniMath/UniMath)
- [nLab](https://ncatlab.org/nlab/show/HomePage)

### AI research connections

- Typed representations of mathematical objects.
- Categorical semantics of neural architectures.
- Type-safe intermediate representations.
- Proof-carrying neural computations.
- Categorical models of agent workflows.
- Dependent types for structured knowledge.
- Topos-theoretic approaches to contextual reasoning.
- Higher-categorical semantics of multi-agent interaction.

---

# Category Theory for Artificial Intelligence

## 6.1 Categorical Machine Learning

**Maturity:** Developing.

This area investigates categorical foundations for machine learning algorithms, learning processes, and model composition.

Research themes:

- Functorial learning.
- Categorical gradient descent.
- Categorical optimization.
- Lenses and learners.
- Reverse-mode differentiation.
- Categorical semantics of supervised learning.
- Categorical probability.
- Invariance and equivalence.
- Categorical representation spaces.
- Categorical foundations of generalization.

Key papers:

| Paper | Authors / Year | Contribution |
|---|---|---|
| [Backprop as Functor](https://arxiv.org/abs/1711.10455) | Fong, Spivak, Tuyéras, 2017/2019 | Compositional categorical account of supervised learning and backpropagation |
| [Lenses and Learners](https://arxiv.org/abs/1903.03671) | Fong and Johnson, 2019 | Connects learners and bidirectional transformations |
| [Reverse Derivative Categories](https://arxiv.org/abs/1910.07065) | Cockett et al., 2019 | Categorical foundations for reverse differentiation |
| [Categorical Foundations of Gradient-Based Learning](https://arxiv.org/abs/2103.01931) | Cruttwell et al., 2021/2022 | Categorical semantics for gradient-based algorithms |
| [Fundamental Components of Deep Learning](https://arxiv.org/abs/2403.13001) | Gavranović, 2024 | Unified categorical account of architectures, differentiation, and learning |
| [Category-Theoretical and Topos-Theoretical Frameworks in Machine Learning](https://arxiv.org/abs/2408.14014) | Jia et al., 2024 preprint / 2025 journal | Survey of categorical and topos-theoretic ML |

## 6.2 Categorical Deep Learning

**Maturity:** Developing.

Research themes:

- Universal algebra of neural architectures.
- Parametric maps.
- Monads and neural architecture specification.
- Weighted optics.
- Bidirectional computation.
- Categorical semantics of backpropagation.
- Compositional neural architectures.
- Algebraic theories of deep learning.

Key paper:

- [Position: Categorical Deep Learning is an Algebraic Theory of All Architectures — Gavranović et al. (ICML 2024)](https://proceedings.mlr.press/v235/gavranovic24a.html)

Additional resource:

- [Fundamental Components of Deep Learning — Gavranović (PhD thesis, 2024)](https://arxiv.org/abs/2403.13001)

## 6.3 Categorical Neural Architectures

Research themes:

- Monoidal neural architectures.
- Parametric neural networks.
- Polynomial neural architectures.
- Recurrent neural networks.
- Categorical models of attention.
- Equivariant architectures.
- Compositional architecture specification.
- Categorical representations of network topology.

Relevant foundations:

- [Categorical Foundations of Gradient-Based Learning](https://arxiv.org/abs/2103.01931)
- [Categorical Deep Learning: An Algebraic Theory of All Architectures](https://proceedings.mlr.press/v235/gavranovic24a.html)
- [Geometric Deep Learning](https://geometricdeeplearning.com/)

## 6.4 Compositional Machine Learning

**Maturity:** Developing.

Topics:

- Compositional learning systems.
- Compositional generalization.
- Diagrammatic reasoning.
- String-diagram representations.
- Compositional semantics.
- Categorical models of learning.
- Modular learning systems.
- Open systems and compositional dynamics.
- Structured neural computation.

Resources:

- [Seven Sketches in Compositionality](https://arxiv.org/abs/1803.05316)
- [Backprop as Functor](https://arxiv.org/abs/1711.10455)
- [Compositional Game Theory](https://arxiv.org/abs/1603.04641)

## 6.5 Geometric and Topological Deep Learning

**Maturity:** Established for geometric deep learning; Developing for categorical and sheaf-based approaches.

Topics:

- Group equivariance.
- Homogeneous spaces.
- Graph and manifold learning.
- Geometric neural networks.
- Cellular sheaves.
- Sheaf neural networks.
- Topological signal processing.
- Persistent homology.
- Equivariant vector bundles.
- Topological deep learning.

Resources:

- [Geometric Deep Learning](https://geometricdeeplearning.com/)
- [Sheaf Theory: From Deep Geometry to Deep Learning](https://arxiv.org/abs/2502.15476)
- [Foundations of Equivariant Deep Learning: Unifying Graph and Sheaf Neural Networks (2026)](https://proceedings.mlr.press/v306/maruyama26a.html)

## 6.6 Representation Learning

**Maturity:** Emerging for explicitly categorical and type-theoretic representation learning; established for general representation learning.

Research themes:

- Structured representations.
- Functorial representations.
- Compositional latent spaces.
- Invariant representations.
- Equivariant representations.
- Representation spaces with algebraic structure.
- Modal representations.
- Sheaf-based representations.
- Type-indexed representations.
- Higher-order representations.
- Representation equivalence and identifiability.

Relevant adjacent literature:

- [Geometric Deep Learning](https://geometricdeeplearning.com/)
- [Fundamental Components of Deep Learning](https://arxiv.org/abs/2403.13001)
- [Learning Structure-Aware Representations of Dependent Types](https://proceedings.neurips.cc/paper_files/paper/2024/file/77c87a15bbf0aad017c53995b832cf84-Paper-Conference.pdf)

Research questions:

1. Can categorical structure constrain the geometry of learned representation spaces?
2. Can functoriality provide inductive biases for compositional generalization?
3. Can sheaf-theoretic constructions model context-dependent representations?
4. Can dependent types represent structured latent variables?
5. Can equivalences between representation spaces be formally characterized?
6. Can higher categorical structures model hierarchical representations?

## 6.7 Graph Neural Networks

**Maturity:** Established for graph learning; Developing for categorical semantics and sheaf-based architectures.

Topics:

- Graph categories.
- Message-passing systems.
- Equivariant graph neural networks.
- Sheaf neural networks.
- Cellular neural networks.
- Graph rewriting.
- Graph transformations.
- Categorical graph models.
- Higher-order graph learning.

Related resources:

- [Geometric Deep Learning](https://geometricdeeplearning.com/)
- [Sheaf Theory: From Deep Geometry to Deep Learning](https://arxiv.org/abs/2502.15476)
- [AlgebraicJulia](https://www.algebraicjulia.org/)

## 6.8 Knowledge Representation and Ontologies

**Maturity:** Established for categorical databases and compositional knowledge representation; Developing for integrated categorical AI architectures.

Topics:

- Categorical databases.
- Functorial data migration.
- Ontologies.
- Knowledge graphs.
- Description logics.
- Semantic interoperability.
- Formal concept analysis.
- Logical theories and models.
- Categorical semantics of data.
- Sheaf-based knowledge integration.

Resources:

- [Categorical Databases — David I. Spivak](https://arxiv.org/abs/0808.3763)
- [Functorial Data Migration](https://arxiv.org/abs/1009.1166)
- [AlgebraicJulia](https://www.algebraicjulia.org/)

## 6.9 Probabilistic Machine Learning

**Maturity:** Developing.

Topics:

- Markov categories.
- Bayesian networks.
- Probabilistic programming.
- Stochastic kernels.
- Bayesian inversion.
- Categorical probability.
- Statistical sufficiency.
- Conditional independence.
- Probabilistic graphical models.
- Categorical semantics of inference.

Key literature:

- [Causal Theories: A Categorical Perspective on Bayesian Networks](https://arxiv.org/abs/1301.6201)
- [Disintegration and Bayesian Inversion via String Diagrams](https://arxiv.org/abs/1709.00322)
- [A Synthetic Approach to Markov Kernels](https://arxiv.org/abs/1908.07021)
- [The d-Separation Criterion in Categorical Probability](https://www.jmlr.org/papers/v24/22-0916.html)

## 6.10 Causal Inference

**Maturity:** Established for categorical causal theories; Developing for integrated machine-learning implementations.

Topics:

- Causal categories.
- Structural causal models.
- Bayesian networks.
- Intervention semantics.
- String-diagrammatic causality.
- Counterfactual reasoning.
- Markov categories.
- Categorical conditional independence.

Resources:

- [Causal Theories: A Categorical Perspective on Bayesian Networks](https://arxiv.org/abs/1301.6201)
- [The d-Separation Criterion in Categorical Probability](https://www.jmlr.org/papers/v24/22-0916.html)

## 6.11 Reinforcement Learning and Decision Processes

**Maturity:** Developing.

Topics:

- Categorical decision processes.
- Markov decision processes.
- Open games.
- Compositional game theory.
- Lenses and control.
- Feedback systems.
- Categorical dynamical systems.
- Compositional reinforcement learning.
- Multi-agent decision systems.

Resources:

- [Compositional Game Theory](https://arxiv.org/abs/1603.04641)
- [Bayesian Open Games](https://arxiv.org/abs/1910.03656)
- [Towards Foundations of Categorical Cybernetics](https://arxiv.org/abs/2105.06332)
- [AlgebraicDynamics.jl](https://github.com/AlgebraicJulia/AlgebraicDynamics.jl)

## 6.12 Natural Language Processing and QNLP

**Maturity:** Developing.

Topics:

- Categorical compositional distributional semantics.
- Pregroup grammars.
- Compact closed categories.
- String diagrams for language.
- Quantum natural language processing.
- Categorical semantics of linguistic composition.
- Tensor-based semantic representations.
- Type-theoretic linguistic semantics.

Resources:

- [Compositional Distributional Models of Meaning](https://arxiv.org/abs/1003.4394)
- [DisCoPy](https://github.com/discopy/discopy)
- [lambeq](https://github.com/CQCL/lambeq)

---

# Type Theory for Artificial Intelligence

## 7.1 Automated Theorem Proving

**Maturity:** Established and rapidly developing.

Topics:

- Automated proof search.
- Interactive theorem proving.
- Tactic generation.
- Premise selection.
- Proof-state representations.
- Reinforcement learning for theorem proving.
- Retrieval-augmented theorem proving.
- Neural-guided proof search.
- Formal mathematical reasoning.

Selected literature:

- [LeanDojo: Theorem Proving with Retrieval-Augmented Language Models (NeurIPS 2023)](https://proceedings.neurips.cc/paper_files/paper/2023/hash/4441469427094f8873d0fecb0c4e1cee-Abstract-Datasets_and_Benchmarks.html)
- [AlphaProof: Olympiad-level Formal Mathematical Reasoning with Reinforcement Learning (2025)](https://www.nature.com/articles/s41586-025-09833-y)
- [LeanDojo-v2](https://leandojo.org/leandojo.html)

## 7.2 AI-Assisted Formalization

**Maturity:** Developing.

Topics:

- Natural-language-to-formal-proof translation.
- Mathematical autoformalization.
- Formal conjecture generation.
- Proof completion.
- Formal statement generation.
- Theorem retrieval.
- Type-directed proof search.
- LLM-assisted Lean programming.
- Machine learning for proof assistants.

Resources:

- [LeanDojo](https://github.com/lean-dojo/LeanDojo)
- [Lean Copilot](https://github.com/lean-dojo/LeanCopilot)
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)

## 7.3 Neuro-Symbolic AI

**Maturity:** Established as a research area; Developing for deeply integrated dependent-type and categorical systems.

Topics:

- Neural-symbolic integration.
- Logic tensor networks.
- Differentiable logic.
- Neural theorem proving.
- Symbolic reasoning with learned representations.
- Type-directed neural computation.
- Knowledge-grounded neural systems.
- Proof-constrained generation.

Related systems and literature:

- [DeepProbLog](https://github.com/ML-KULeuven/deepproblog)
- [Scallop](https://github.com/scallop-lang/scallop)
- [Logic Tensor Networks](https://github.com/logictensornetworks/logictensornetworks)
- [Neural Theorem Provers](https://arxiv.org/abs/1705.11040)

## 7.4 Program Synthesis and Induction

**Maturity:** Established as an AI research area; Developing for type-theoretically guided synthesis.

Topics:

- Type-directed synthesis.
- Program induction.
- Proof-guided synthesis.
- Dependent-type-guided generation.
- Combinatorial program search.
- Program equivalence.
- Semantic program synthesis.
- Typed intermediate representations.

Key resources:

- [DreamCoder: Growing Generalizable, Interpretable Knowledge with Wake-Sleep Bayesian Program Learning](https://arxiv.org/abs/2006.08381)
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)
- [F*](https://fstar-lang.org/)

## 7.5 Probabilistic Programming

**Maturity:** Established.

Topics:

- Probabilistic type theory.
- Measure-theoretic semantics.
- Bayesian programming.
- Probability monads.
- Stochastic computation.
- Typed probabilistic programs.
- Categorical semantics of probabilistic programming.

Tools:

- [Pyro](https://pyro.ai/)
- [NumPyro](https://num.pyro.ai/)
- [Gen](https://www.gen.dev/)
- [PyMC](https://www.pymc.io/)
- [PennyLane](https://pennylane.ai/)

## 7.6 Verified Machine Learning

**Maturity:** Developing.

Topics:

- Formal specifications of ML systems.
- Verification of neural networks.
- Certified robustness.
- Type-safe ML pipelines.
- Verified optimization.
- Formal guarantees for learning systems.
- Refinement types for ML.
- Proof-carrying model execution.
- Verified probabilistic programs.

Research resources:

- [Dafny](https://dafny.org/)
- [F*](https://fstar-lang.org/)
- [Lean](https://lean-lang.org/)
- [Rocq](https://rocq-prover.org/)
- [Isabelle](https://isabelle.in.tum.de/)

## 7.7 Large Language Models and Foundation Models

**Maturity:** Emerging for deep categorical and dependent-type integration; Established for LLM-assisted formal reasoning.

Topics:

- Typed language-model interfaces.
- Formal intermediate representations.
- Type-constrained generation.
- Semantic type checking.
- Structured reasoning.
- Proof-guided decoding.
- Retrieval-augmented formal reasoning.
- Formal semantics of language-model outputs.
- Compositional language understanding.
- Verification of tool calls.

Important research question:

Can type theory provide machine-checkable contracts for LLM outputs, while categorical semantics supplies compositional guarantees for transformations between intermediate representations and executable systems?

## 7.8 Agentic AI and Multi-Agent Systems

**Maturity:** Emerging for categorical and type-theoretic integration.

Topics:

- Typed agent architectures.
- Dependent-type-based agent specifications.
- Formal state machines.
- Agent capabilities and permissions.
- Proof-carrying tool calls.
- Typed workflow intermediate representations.
- Categorical composition of agents.
- Open systems and feedback.
- Multi-agent coordination.
- Formal verification of agent behavior.
- Epistemic state and belief representations.
- Safe memory and state transitions.

Research questions:

1. Can an agent's actions be represented as typed morphisms?
2. Can dependent types express preconditions and postconditions for agent tools?
3. Can monads and algebraic effects provide a principled semantics for agent execution?
4. Can categorical composition preserve local guarantees at the system level?
5. Can proof-carrying execution prevent invalid state transitions?
6. Can modal and epistemic type systems represent agent knowledge and uncertainty?
7. Can higher categories describe nested agent interactions?

---

# Additional AI Research Domains

The following domains are included to ensure that the index does not artificially restrict the relevance of mathematical foundations.

| AI domain | Relevant mathematical connections | Maturity of explicit integration |
|---|---|---|
| Categorical machine learning | Functors, lenses, monads | Developing |
| Categorical deep learning | Actegories, optics, parametric maps | Developing |
| Neural architectures | Monoidal categories, algebraic theories | Developing |
| Representation learning | Invariants, functors, sheaves, types | Emerging |
| Compositional learning | Monoidal categories, operads | Developing |
| Geometric deep learning | Group actions, equivariance, geometry | Established |
| Graph neural networks | Graph categories, sheaves, combinatorics | Established |
| Knowledge representation | Topoi, categorical databases, logic | Developing |
| Automated theorem proving | Dependent types, proof theory | Established |
| Neuro-symbolic AI | Logic, type systems, categorical semantics | Developing |
| Probabilistic programming | Markov categories, probability monads | Established |
| Reinforcement learning | Open games, control, monads | Developing |
| Causal inference | Markov categories, causal theories | Developing |
| Natural language processing | Pregroups, compact closed categories | Developing |
| Large language models | Types, formal semantics, proof systems | Emerging |
| Agentic AI | Typed state machines, effects, compositionality | Emerging |
| Formal verification | Dependent types, refinement types, logic | Established |
| Safe AI | Type systems, contracts, formal methods | Developing |
| Program synthesis | Type-directed synthesis, dependent types | Developing |
| Scientific ML | Differential categories, geometry, algebra | Developing |

A paper should only be classified as a direct application when the mathematical structure is actually used, analyzed, or implemented. Conceptual analogies alone are insufficient.

---

# Formal Verification, Safety and Trustworthy AI

Research themes:

- Formal specification of AI systems.
- Type-safe AI architectures.
- Verified agent execution.
- Formal verification of neural networks.
- Proof-carrying computation.
- Certified machine learning.
- Refinement-type specifications.
- Temporal logic for AI systems.
- Model checking.
- Runtime verification.
- Capability-based security.
- Verified tool orchestration.
- Formal reasoning about AI system states.
- Compositional safety guarantees.

Relevant tools:

- [Lean 4](https://lean-lang.org/)
- [Rocq](https://rocq-prover.org/)
- [Agda](https://agda.readthedocs.io/)
- [Isabelle/HOL](https://isabelle.in.tum.de/)
- [F*](https://fstar-lang.org/)
- [Dafny](https://dafny.org/)
- [Alloy](https://alloytools.org/)
- [TLA+](https://lamport.azurewebsites.net/tla/tla.html)
- [Iris](https://iris-project.org/)

---

# Software Libraries and Research Tools

## 10.1 Applied Category Theory

| Library | Language | Purpose |
|---|---|---|
| [Catlab.jl](https://github.com/AlgebraicJulia/Catlab.jl) | Julia | Applied and computational category theory |
| [AlgebraicJulia](https://www.algebraicjulia.org/) | Julia | Compositional scientific computing |
| [AlgebraicPetri.jl](https://github.com/AlgebraicJulia/AlgebraicPetri.jl) | Julia | Compositional Petri nets |
| [AlgebraicDynamics.jl](https://github.com/AlgebraicJulia/AlgebraicDynamics.jl) | Julia | Compositional dynamical systems |
| [DisCoPy](https://github.com/discopy/discopy) | Python | String diagrams and categorical computation |
| [lambeq](https://github.com/CQCL/lambeq) | Python | Categorical compositional NLP and QNLP |
| [Poly](https://github.com/PolyMathOrg/Poly) | Haskell | Polynomial functors and open dynamical systems |

## 10.2 Type Theory and Proof Assistants

| System | Language / Foundation | Purpose |
|---|---|---|
| [Lean 4](https://github.com/leanprover/lean4) | Dependent type theory | Programming and theorem proving |
| [mathlib](https://github.com/leanprover-community/mathlib4) | Lean | Formal mathematical library |
| [Rocq Prover](https://github.com/rocq-prover/rocq) | Calculus of Inductive Constructions | Proof assistant |
| [Agda](https://github.com/agda/agda) | Martin-Löf type theory | Dependently typed programming |
| [Cubical Agda](https://github.com/agda/cubical) | Cubical type theory | Homotopy type theory |
| [UniMath](https://github.com/UniMath/UniMath) | Univalent foundations | Formalized mathematics |
| [agda-unimath](https://github.com/UniMath/agda-unimath) | Agda | Univalent mathematics |
| [Coq-HoTT](https://github.com/HoTT/HoTT) | HoTT | Formalized homotopy type theory |
| [Isabelle](https://isabelle.in.tum.de/) | Higher-order logic | Formal verification |
| [F*](https://github.com/FStarLang/FStar) | Dependent/refinement types | Verified programming |
| [Idris 2](https://github.com/idris-lang/Idris2) | Dependent types | Typed functional programming |

## 10.3 Formal Verification

- [Dafny](https://github.com/dafny-lang/dafny)
- [Alloy](https://alloytools.org/)
- [TLA+](https://lamport.azurewebsites.net/tla/tla.html)
- [Iris](https://iris-project.org/)
- [Liquid Haskell](https://ucsd-progsys.github.io/liquidhaskell-blog/)
- [Verus](https://github.com/verus-lang/verus)

## 10.4 Machine Learning Frameworks

General-purpose ML frameworks are included when they support research implementations, differentiable computation, categorical semantics, or integration with formal systems.

| Framework | Purpose |
|---|---|
| [PyTorch](https://pytorch.org/) | Deep learning |
| [JAX](https://github.com/jax-ml/jax) | Differentiable and accelerated numerical computing |
| [TensorFlow](https://www.tensorflow.org/) | Machine learning |
| [Keras](https://keras.io/) | Deep learning APIs |
| [Julia](https://julialang.org/) | Scientific computing |
| [Flux.jl](https://github.com/FluxML/Flux.jl) | Julia deep learning |
| [Lux.jl](https://github.com/LuxDL/Lux.jl) | Explicit-state neural networks |

## 10.5 Probabilistic Programming

- [Pyro](https://pyro.ai/)
- [NumPyro](https://num.pyro.ai/)
- [Gen](https://www.gen.dev/)
- [PyMC](https://www.pymc.io/)
- [Stan](https://mc-stan.org/)
- [Bean Machine](https://beanmachine.org/)

## 10.6 AI-Assisted Theorem Proving

- [LeanDojo](https://github.com/lean-dojo/LeanDojo)
- [LeanDojo-v2](https://leandojo.org/leandojo.html)
- [Lean Copilot](https://github.com/lean-dojo/LeanCopilot)
- [DeepSeek-Prover](https://github.com/deepseek-ai/DeepSeek-Prover-V1.5)
- [Pantograph](https://github.com/lenianiva/Pantograph)

## 10.7 Knowledge Representation and Neuro-Symbolic AI

- [Scallop](https://github.com/scallop-lang/scallop)
- [DeepProbLog](https://github.com/ML-KULeuven/deepproblog)
- [Logic Tensor Networks](https://github.com/logictensornetworks/logictensornetworks)
- [OWL API](https://github.com/owlcs/owlapi)
- [RDFLib](https://github.com/RDFLib/rdflib)

---

# Datasets and Benchmarks

## 11.1 Formal Mathematics and Theorem Proving

- [LeanDojo Benchmark](https://leandojo.org/)
- [miniF2F](https://github.com/openai/miniF2F)
- [ProofNet](https://github.com/zhangir-azerbayev/ProofNet)
- [PutnamBench](https://github.com/trishullab/PutnamBench)
- [FIMO](https://github.com/AI4Math/FIMO)
- [Lean Workbook](https://github.com/leanprover-community/lean4-example-projects)

## 11.2 Type-Theoretic Machine Learning

- [Learning Structure-Aware Representations of Dependent Types — NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/77c87a15bbf0aad017c53995b832cf84-Paper-Conference.pdf)

This work is particularly relevant because it investigates machine-learning representations of dependently typed programs and introduces a dataset of Agda program-proofs.

## 11.3 Categorical Machine Learning

- [Category Theory ∩ Machine Learning — Research bibliography](https://github.com/bgavran/Category_Theory_Machine_Learning)
- [Category-Theoretical and Topos-Theoretical Frameworks in Machine Learning](https://arxiv.org/abs/2408.14014)
- [AlgebraicJulia](https://www.algebraicjulia.org/)

## 11.4 Benchmarking Principles

Future benchmark contributions should document:

- Dataset provenance.
- Formal representation.
- Mathematical assumptions.
- Training and evaluation splits.
- Generalization requirements.
- Reproducibility.
- Baselines.
- Limitations.

---

# Books and Monographs

## 12.1 Category Theory

1. [Categories for the Working Mathematician — Mac Lane](https://link.springer.com/book/10.1007/978-1-4757-4721-8)
2. [Category Theory in Context — Riehl](https://emilyriehl.github.io/files/context.pdf)
3. [Category Theory for the Sciences — Spivak](https://mitpress.mit.edu/9780262028134/category-theory-for-the-sciences/)
4. [Sheaves in Geometry and Logic — Mac Lane and Moerdijk](https://link.springer.com/book/10.1007/978-1-4612-0927-0)
5. [Categorical Logic and Type Theory — Jacobs](https://www.elsevier.com/books/categorical-logic-and-type-theory/jacobs/978-0-444-51349-0)

## 12.2 Applied Category Theory

1. [Seven Sketches in Compositionality — Fong and Spivak](https://arxiv.org/abs/1803.05316)
2. [An Invitation to Applied Category Theory — Fong and Spivak](https://arxiv.org/abs/1803.05316)

## 12.3 Type Theory and HoTT

1. [Homotopy Type Theory: Univalent Foundations of Mathematics](https://homotopytypetheory.org/book/)
2. [Types and Programming Languages — Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/)
3. [Programming Language Foundations in Agda](https://plfa.github.io/)
4. [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)

## 12.4 Higher Category Theory

1. [Higher Topos Theory — Lurie](https://www.math.ias.edu/~lurie/papers/HTT.pdf)
2. [Higher Algebra — Lurie](https://www.math.ias.edu/~lurie/papers/HA.pdf)
3. [Kerodon — Lurie](https://kerodon.net/)

## 12.5 Machine Learning and Mathematical Foundations

1. [Geometric Deep Learning](https://geometricdeeplearning.com/)
2. [Fundamental Components of Deep Learning — Gavranović](https://arxiv.org/abs/2403.13001)

---

# Courses and Lecture Notes

## 13.1 Category Theory

- [MIT Category Theory materials](https://ocw.mit.edu/)
- [Applied Category Theory](https://www.appliedcategorytheory.org/)
- [Category Theory in Context](https://emilyriehl.github.io/files/context.pdf)
- [nLab](https://ncatlab.org/nlab/show/HomePage)

## 13.2 Type Theory

- [Programming Language Foundations in Agda](https://plfa.github.io/)
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)
- [Agda documentation](https://agda.readthedocs.io/)
- [Homotopy Type Theory](https://homotopytypetheory.org/book/)

## 13.3 Higher Category Theory

- [Kerodon](https://kerodon.net/)
- [Higher Topos Theory](https://www.math.ias.edu/~lurie/papers/HTT.pdf)
- [Higher Algebra](https://www.math.ias.edu/~lurie/papers/HA.pdf)

---

# Research Groups and Communities

## 14.1 Category Theory and Applied Category Theory

- [Applied Category Theory Community](https://www.appliedcategorytheory.org/)
- [AlgebraicJulia](https://www.algebraicjulia.org/)
- [Mathematically Structured Programming](https://www.strath.ac.uk/)

## 14.2 Type Theory and Formal Methods

- [Lean Community](https://leanprover-community.github.io/)
- [UniMath](https://github.com/UniMath/UniMath)
- [Agda Community](https://agda.readthedocs.io/)
- [Rocq Community](https://rocq-prover.org/)

## 14.3 Artificial Intelligence and Formal Reasoning

- [LeanDojo](https://leandojo.org/)
- [AI4Math](https://github.com/AI4Math)
- [Mathematical Reasoning Research](https://github.com/)

---

# Conferences and Workshops

Relevant venues include:

- [ACT — Applied Category Theory](https://www.appliedcategorytheory.org/)
- [LICS — Logic in Computer Science](https://lics.siglog.org/)
- [POPL — Principles of Programming Languages](https://popl.sigplan.org/)
- [ICFP — International Conference on Functional Programming](https://icfp.sigplan.org/)
- [CPP — Certified Programs and Proofs](https://popl.sigplan.org/)
- [ITP — Interactive Theorem Proving](https://itp-conference.github.io/)
- [CSL — Computer Science Logic](https://csl2025.github.io/)
- [CAV — Computer Aided Verification](https://conferences.i-cav.org/)
- [NeurIPS](https://neurips.cc/)
- [ICML](https://icml.cc/)
- [ICLR](https://iclr.cc/)
- [TYPES — Types for Proofs and Programs](https://types2025.itu.dk/)

---

# Research Directions and Open Problems

This section identifies research opportunities at the intersection of categorical mathematics, type theory, and artificial intelligence.

The directions below are research hypotheses and questions, not claims of established results.

## 16.1 Categorical Foundations of Deep Learning

Questions:

1. Can a unified categorical theory describe the structure of modern neural architectures?
2. Can categorical universal properties guide architecture design?
3. Can monads and algebraic theories characterize neural computation?
4. Can categorical semantics explain the relationship between architecture and optimization?
5. Can compositionality yield principled guarantees for modular neural systems?

Relevant starting points:

- Backprop as Functor.
- Lenses and Learners.
- Categorical Foundations of Gradient-Based Learning.
- Fundamental Components of Deep Learning.
- Position: Categorical Deep Learning is an Algebraic Theory of All Architectures.

## 16.2 Categorical Representation Learning

Questions:

1. Can learned representations be modeled as functors between structured mathematical categories?
2. What conditions guarantee preservation of relevant invariants?
3. Can adjunctions characterize abstraction and information loss?
4. Can categorical equivalences characterize representation equivalence?
5. Can local-to-global consistency be expressed through sheaves?
6. Can enriched categories represent graded similarities and structured relations?
7. Can categorical constructions provide inductive biases for extrapolation?

## 16.3 Sheaf-Theoretic AI

Questions:

1. Can sheaves model contextual representations?
2. Can sheaf cohomology detect inconsistencies in learned representations?
3. Can sheaf neural networks improve heterogeneous information integration?
4. Can cosheaves model information aggregation?
5. Can higher sheaves represent multi-level semantic structures?
6. Can sheaf-based methods support interpretable AI systems?

## 16.4 Dependent-Type-Based AI

Questions:

1. Can dependent types encode the invariants of neural computations?
2. Can dependent types represent structured latent variables?
3. Can type systems constrain generated model outputs?
4. Can typed intermediate representations provide reliable interfaces between LLMs and symbolic systems?
5. Can type-directed generation improve structured reasoning?
6. Can dependent types formalize the state of an autonomous agent?

## 16.5 Homotopy-Theoretic and Higher-Categorical AI

Questions:

1. Can homotopy invariants characterize learned representations?
2. Can higher categories model hierarchical compositionality?
3. Can HoTT provide a foundation for representation equivalence?
4. Can univalence formalize equivalences between computational models?
5. Can higher inductive types represent structured knowledge?
6. Can higher-categorical semantics characterize complex agent interactions?

## 16.6 Categorical Probability and Causal Learning

Questions:

1. Can Markov categories unify probabilistic and causal learning?
2. Can Bayesian inversion be expressed compositionally?
3. Can categorical structures provide principled abstractions for probabilistic programs?
4. Can causal interventions be represented through categorical transformations?
5. Can categorical semantics improve the modularity of causal models?

## 16.7 Proof-Carrying AI

Questions:

1. Can every critical AI action be accompanied by a machine-checkable proof obligation?
2. Can dependent types encode tool preconditions and postconditions?
3. Can proof assistants verify the correctness of AI-generated intermediate representations?
4. Can categorical composition preserve local correctness guarantees?
5. Can formal verification be integrated into agent execution loops?

## 16.8 Categorical Agentic AI

Questions:

1. Can agents be modeled as morphisms in a category of computational processes?
2. Can agent workflows be represented by compositional diagrams?
3. Can monads model agent effects and external interactions?
4. Can lenses model observation, state updates, and feedback?
5. Can dependent types constrain agent capabilities?
6. Can double categories represent interactions between agents and environments?
7. Can categorical semantics provide a foundation for multi-agent orchestration?

## 16.9 Recursive Self-Improvement and Formal Methods

Questions:

1. Can an agent's self-modification be represented as a typed transformation?
2. Can categorical semantics distinguish behavioral equivalence from implementation changes?
3. Can formal contracts constrain recursive updates?
4. Can proof-carrying transformations preserve verified properties?
5. Can dependent types express invariants over evolving agent architectures?
6. Can higher-order categorical structures represent recursive systems?

## 16.10 Universal Mathematical Foundations for AI

Long-term research objective:

Investigate whether category theory, type theory, logic, and higher mathematical structures can provide a common framework for representing:

- Data.
- Computation.
- Learning.
- Reasoning.
- Knowledge.
- Uncertainty.
- Agency.
- Verification.
- Adaptation.
- Self-modification.

The goal is not to assume that a single mathematical formalism can solve every AI problem, but to investigate which mathematical structures provide useful unifying abstractions and under what assumptions.

---

# Recommended Research Pathways

These pathways organize the literature into coherent study and implementation programmes.

## Pathway A — Categorical Foundations of Machine Learning

1. Category Theory in Context.
2. Seven Sketches in Compositionality.
3. Backprop as Functor.
4. Lenses and Learners.
5. Reverse Derivative Categories.
6. Categorical Foundations of Gradient-Based Learning.
7. Fundamental Components of Deep Learning.
8. Categorical Deep Learning: An Algebraic Theory of All Architectures.
9. Implement selected constructions in DisCoPy or Catlab.jl.

## Pathway B — Type Theory and Formal AI

1. Types and Programming Languages.
2. Programming Language Foundations in Agda.
3. Theorem Proving in Lean 4.
4. Homotopy Type Theory.
5. Dependent type theory.
6. Formal specifications.
7. LeanDojo.
8. AI-assisted theorem proving.
9. Proof-carrying AI prototypes.

## Pathway C — Categorical Logic and Structured Knowledge

1. Category Theory in Context.
2. Categorical Logic and Type Theory.
3. Sheaves in Geometry and Logic.
4. Topos theory.
5. Categorical databases.
6. Functorial data migration.
7. Sheaf-theoretic machine learning.
8. Contextual and compositional knowledge representations.

## Pathway D — Higher Category Theory and AI

1. Category Theory in Context.
2. Higher Topos Theory.
3. Higher Algebra.
4. Kerodon.
5. ∞-categories.
6. Higher categorical algebra.
7. Homotopy Type Theory.
8. Higher-order compositional models.
9. Research on higher-categorical representations.

## Pathway E — Categorical Agentic Systems

1. Applied Category Theory.
2. Monoidal categories and string diagrams.
3. Lenses and optics.
4. Monads and algebraic effects.
5. Type theory and dependent types.
6. Formal state machines.
7. Categorical models of open systems.
8. Formal verification of agent workflows.
9. Proof-carrying tool execution.

---

# Contributing

Contributions are welcome from mathematicians, computer scientists, AI researchers, software engineers, and formal-methods researchers.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

### What can be contributed?

- Research papers.
- Books and monographs.
- Surveys.
- Lecture notes.
- Courses.
- Software libraries.
- Proof assistants.
- Datasets.
- Benchmarks.
- Reproducible implementations.
- Research groups.
- Conferences and workshops.
- Open problems.
- Research proposals.

### Inclusion criteria

Every contribution should satisfy the following requirements:

1. The resource must be relevant to at least one repository category.
2. The publication or software project must be verifiable.
3. Bibliographic metadata must be accurate.
4. Links should point to primary sources whenever possible.
5. AI application claims must be technically justified.
6. Research maturity must be classified accurately.
7. Duplicate entries should be avoided.
8. Speculative proposals must be identified as such.
9. Software projects must have identifiable documentation or source code.
10. Contributions should preserve the repository's taxonomy.

### Preferred source hierarchy

1. Official journal or conference publication.
2. DOI publisher page.
3. arXiv or institutional repository.
4. Official project repository.
5. Official documentation.
6. Author-maintained research page.

### Entry format

Use the following template for papers:

```markdown
- [Paper Title](https://doi.org/...)
  - Authors: Author A, Author B.
  - Year: 2025.
  - Venue: Conference or journal.
  - DOI: ...
  - arXiv: ...
  - Summary: Brief technical description.
  - Mathematical structures: Relevant concepts.
  - AI domain: Relevant application.
  - Maturity: Developing.
  - Difficulty: Research.
  - Code: [GitHub](https://github.com/...).
```

Use `N/A` for unavailable metadata.

---

# Citation

If you use this repository in academic work, please cite the repository URL and the original publications linked in the relevant entries.

A `CITATION.cff` file should be added when maintainers and repository metadata have been established.

---

# License

This repository's original curation, descriptions, and metadata are released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

Third-party publications, documentation, datasets, and software remain subject to their respective licenses and copyright conditions.

**Please cite original authors and publications whenever using their work.**

---

**Maintained by the research community.**

Contributions that improve the mathematical rigor, bibliographic accuracy, and practical usefulness of this index are especially welcome.
