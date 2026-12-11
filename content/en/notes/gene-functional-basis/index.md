---
title: "Genes Are More Than Inputs"
date: 2026-12-11
draft: false
tags: ["Evolutionary Biology", "Gene Regulation", "Neural Networks", "Tensors"]
summary: "Drawing on the insight from machine learning that inputs, internal representations, and outputs need not share coordinates, this note uses tensor coordinate transformations and higher-order joint action to distinguish genes as constituent units from units of functional description, showing that the conditions for future functions may change even when present functions do not."
math: true
doi: "10.5281/zenodo.25084512"
concept_doi: "10.5281/zenodo.25084511"
zenodo: "https://zenodo.org/records/25084512"
version: "v1.0-en"
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
---

## Hidden Layers, Combinatorial Relationships, and Tensor Representations: Rethinking How Life’s Forms and Functions Emerge through Evolution

Chih-Ming Wang (王志明)

**Research Note**

## Abstract

Machine learning shows us that the original inputs, internal representations, and functional outputs need not share the same coordinates. This insight offers a way to rethink genes and evolution. Genes are important units of inheritance and function, yet the most natural basis for describing biological traits may not consist of separate gene coordinates. Instead, it may consist of combinatorial relationships formed by genetic elements, molecular reactions, regulatory states, and the environment. Some genetic structures not only supply the materials required for a function but also participate in establishing effective rules of interaction. Constituent units provide physically meaningful intervention coordinates, but they need not constitute the most natural basis for describing a function. Drawing on internal representations in machine learning, tensor coordinate transformations, and higher-order joint action, this note distinguishes constituent units from units of functional description, and separates functional sensitivity, the generation of genetic variation, population-level genetic responses, and evolutionary accessibility. Even when present functions remain unchanged, the conditions governing which functions life may exhibit in the future may already have changed.

**Keywords:** genotype and phenotype, internal representation, joint action, tensors, developmental buffering, evolutionary accessibility

## Preface

The role of genes in the emergence of biological traits through evolution is much like that of inputs in relation to outputs in machine learning. But if this analogy stops at inputs and outputs, it may cause us to overlook what is most worth exploring.

In machine learning, combinations and transformations of numerical operations can give rise to capabilities that were not specified individually in advance. Adjusting parameters, changing representations, or reorganizing the computational architecture may all alter the output. Yet the coordinates of the original inputs need not be the most suitable coordinates for describing internal operations, and the same output may arise from different internal combinations.

Looking back at life from this perspective, the question is not simply how a particular gene affects a particular trait. Rather, within what kind of interaction architecture does a gene participate in generating a function? Might some genetic structures be better understood in terms of the combinatorial operations of hidden layers? Could the basis that most naturally corresponds to biological traits consist of combinatorial relationships rather than genes themselves?

Life, however, is not a numerical model that can be arbitrarily reset. Its combinations and transformations must be realized through actual physical and chemical processes. Its capacity for adjustment has limits, and the environment also changes the conditions under which these interactions are effective.

This was one of the starting points for my essay [Evolution Reshapes Life's Possibilities (演化改寫的，是生命的可能性)](https://whalearno.github.io/en/essays/evolution-reshapes-possibilities/). This note develops that perspective further, drawing on what machine learning teaches us about representation and joint action. It brings together established biological research, directly checkable mathematical examples, and research perspectives arising from them. The aim is not to propose a new law of evolution but to clarify the levels of interaction that warrant further inquiry.

The main line of thought can be followed through the prose and illustrations without working through every mathematical formula. Key ideas are highlighted in bold; the mathematical examples and notes allow interested readers to examine the relationships, conditions of validity, and differences between representations in greater detail.

## 1. From Inputs to an Interaction Architecture

### 1.1 Looking beyond Inputs and Outputs to the Interactions in Between

Treating the genotype as input and the phenotype as output is a useful starting point. It reminds us that an entire set of regulatory and developmental processes lies between genes and biological traits: traits are generated, not simply attached to genes as labels.

In machine learning, a feature of an image is usually not represented by an individual pixel in isolation but by relationships among multiple pixels. Through successive levels of combination, the original inputs can be transformed into internal representations better suited to describing a particular function. Gene expression in living organisms likewise cannot be understood merely as a list of components. When and where a gene is activated, how much it is expressed, and which reactions its products can participate in are all influenced by other molecules, regulatory states, and the environment.

![Figure 1: From the input–output analogy to joint action and feedback in living systems](figures/01-input-and-relations.svg)

*Figure 1. The upper panel shows the initial input–output analogy; the lower panel incorporates genetic structure, joint molecular action, environmental conditions, and intergenerational feedback. The figure illustrates levels of interaction, not a one-to-one correspondence between neural network components and biological molecules.*

Treating genes solely as independent input coordinates can obscure the fact that the function carried by some genetic structures lies precisely in how they organize other interactions. Groups of enhancers jointly contribute to regulation, transcription factors recognize specific sequences, and proteins form complexes. All involve conditional chemical and regulatory relationships.

The functional role of some genetic structures may therefore be closer to that of units carrying combinatorial operations in a hidden layer than to that of isolated original input values.

### 1.2 Internal States and Rules of Interaction

The hidden layer itself can be further distinguished. Consider a simple neural network:

$$
h=\sigma(Wx+b).
$$

Here \( x \) is the input, \( h \) is the current internal representation, and \( W \), \( b \), and the activation function \( \sigma \) together determine how the layer transforms its input. An internal state is not the same as the rules that generate it.

In living systems, genetic structures may likewise play different roles at different levels of description: contributing to the formation of molecular materials, influencing internal regulatory states, or altering effective reaction relationships through their products.

![Figure 2: Multiple roles of genetic structures](figures/02-gene-roles.svg)

*Figure 2. The upper panel distinguishes inputs, internal states, and transformation rules in machine learning. The lower panel illustrates three levels of action in which genetic structures may participate, with internal states and environmental conditions also contributing to the formation of effective parameters. These roles may overlap; they are not three fixed categories of genes.*

For example, in a single-enzyme reaction to which the Michaelis–Menten approximation applies, the initial reaction rate can be expressed as

$$
v=\frac{k_{\mathrm{cat}}[E][S]}{K_m+[S]}.
$$

Here \( [E] \) is the total enzyme concentration and \( [S] \) is the substrate concentration. Some genetic variants affect the level of enzyme expression, whereas others may alter catalytic properties such as \( k_{\mathrm{cat}} \) or \( K_m \). The former can change the molecular state participating in a reaction; the latter can change the effective reaction relationship. In a coarse-grained model that treats enzyme concentration as fixed, the former can also change an effective rate parameter. The distinction depends on the level at which we model the system.

**Some genetic structures carry not only the materials required for a function but also conditions governing how that function is generated.**

The genotype can, of course, be defined as the input to a genotype–phenotype map. The question here is not whether this definition is legitimate, but whether treating the genotype as a research input warrants treating genes themselves as the natural descriptive coordinates of every function. Hidden layers provide a reference for distinguishing roles in an interaction architecture, not a new biological classification.

### 1.3 From the Role of Input to the Role of Parameter

When we observe individual development under the same genetic background, the genome is closer to a set of relatively fixed structural parameters: environmental signals and initial molecular states enter the developmental process, while genetic structure helps determine how that process unfolds. Conversely, when studying phenotypic differences across genotypes, genotypes become the input variables of the comparison. When a transcription factor recognizes a cis-regulatory sequence, DNA is once again a physical object that is actually read and bound.

Equating the genome directly with neural network weights, however, omits an important level. Weights are typically numerical values used directly by a model; genetic sequences participate in establishing effective interactions through processes such as transcription, translation, molecular folding, binding, and catalysis. At a chosen scale of description, this can be illustrated as

$$
\theta_{\mathrm{eff}}=\Theta(g,z,e).
$$

Here \( g \) is genetic structure, \( z \) is the internal state, \( e \) is the environment, and \( \theta_{\mathrm{eff}} \) denotes the effective interaction parameters of the chosen model. This does not assume that all biological interactions can be fully represented by a finite set of parameters, nor does it imply that fundamental physical constants vary with genes. It points out that the same genetic background can give rise to different effective interaction conditions in different states and environments.

The participation of states in generating effective interaction coefficients can also be observed in machine learning. Self-attention, for example, constructs an attention matrix from the current input representation. With that matrix fixed, the weighting of the value matrix is linear, but the complete self-attention mapping is generally nonlinear. [1] A hypernetwork, in turn, uses one network to generate weights used by another. [2] These examples show how an internal state or output at one level can become an effective interaction coefficient at another. The distinction between state and rule must be made relative to the level of description; these numerical operations are not to be equated directly with biological chemical mechanisms.

The endpoint of this argument is therefore not to move genes from the input layer to the position of weights, but to understand how genetic structures participate in generating rules of interaction. **The role a gene plays depends on the level of interaction we are describing.**

## 2. From Numerical Emergence to Physical Manifestation

Machine learning makes it easy to see how combinations of numerical operations can produce capabilities absent from the original inputs or any individual operation. Some capabilities are not specified one by one by the designer but arise through the model's computation and learning. This offers one way to understand emergence, although not every model output constitutes emergence.

In a numerical model, parameters can be repeatedly adjusted, representations changed, and architectures redesigned to achieve a particular input–output relationship. This flexibility is both the power of simulation and a limitation on its explanatory force: different sets of internal parameters may produce similar outputs. A successful fit does not automatically establish that the model uses the generative mechanism of the real world. Numerical models can, of course, also be constructed subject to physical constraints and faithfully describe parts of a generative process.

Interactions in living systems must be realized through actual material and energetic processes. Their capacity for adjustment is subject to several important constraints:

- **Chemical constraints:** Molecular binding requires suitable structures, energies, and reaction conditions.
- **Developmental constraints:** Interactions have temporal ordering, cellular locations, and tissue contexts.
- **Pleiotropy and costs:** Changes in one genetic element may affect multiple functions simultaneously, sometimes imposing competing demands. [3]
- **Historical constraints:** New interactions must arise within existing structures and conditions through actual variation, recombination, or other evolutionary routes.

Constraints, however, do not mean that interactions are entirely fixed. Overlapping enhancers, chromatin states, regulatory networks, and molecular chaperones can all influence the responses and stability of a system within a given genetic background.

| Aspect | Machine learning | Biological systems |
| --- | --- | --- |
| Internal operations | Numerical operations, parameters, and representations | Molecular reactions, energy, and regulation |
| Capacity for adjustment | Constrained by architecture, data, and learning rules | Constrained by physicochemical conditions, development, and history |
| Combinations | Can be reorganized through training or design | Require actual conditions for formation and maintenance |
| Mechanisms of change | Parameter updates, learning, or architectural adjustments | Individual regulation; intergenerational variation, inheritance, selection, and drift |
| Objectives and feedback | Often have specified objectives; closed loops can also be designed | No predefined global objective; life and the environment actually affect one another |

**Life's capacity for adjustment exists within physical and historical constraints.** What is worth studying is the range between being entirely fixed and being arbitrarily adjustable: which combinations can form, which are constrained, and which previously attainable functions cease to be manifested when conditions change?

## 3. Constituent Units Need Not Be Units of Interaction

A DNA segment can be identified, sequenced, edited, and traced through its history of inheritance. None of these facts guarantees that it is the most suitable independent coordinate for describing a particular biological function.

**An identifiable constituent unit is not necessarily an independently describable unit of interaction.**

| Level of description | Question of interest |
| --- | --- |
| Unit of inheritance | Which genetic structures can be transmitted and altered? |
| Material unit | Which molecules actually participate in reactions? |
| Unit of interaction | Which joint relationships give rise to effective interactions? |
| Functional basis | Which combinatorial directions are suitable for describing a particular function and its variation? |
| Evolutionary accessibility | Which interactions and functions can arise and persist along actual historical paths? |

A gene knockout or mutation experiment can provide a clear causal anchor: under the conditions studied, intervening at that point changes the outcome. This is important causal information, but it is not a complete generative mechanism. Conversely, the absence of an observed change following an intervention does not, on its own, establish the absence of a function. The effect may be compensated for by other pathways or emerge only under other conditions.

A function may depend on the joint action of molecules, shaped by their concentrations, binding partners, temporal ordering, and cellular locations. This note uses “functional basis” to mean a set of combinatorial coordinates or features suitable for describing a particular function, without assuming that it must be a globally unique, linearly independent mathematical basis.

**Constituent units provide physically meaningful intervention coordinates, but they need not constitute the most natural basis for describing a function.** Such interventions need not be independent or complete, and knocking out a gene does not simply change a single molecular concentration. The distinction reminds us that both causal anchors and the supporting relationships that enable causal effects need to be understood. When a unit has a clear and stable effect, the original gene coordinates may already work well. When a function depends strongly on combinations, a more suitable representation must be sought.

## 4. From Coordinate Rotation to Higher-Order Joint Action

### 4.1 Coordinates Can Change without Changing the Underlying Relation

Consider a simplified model consisting of two linear transformations:

$$
h=Bx,\qquad y=Ah.
$$

For any invertible matrix \( R \) of compatible dimensions, let

$$
h'=Rh,\qquad B'=RB,\qquad A'=AR^{-1},
$$

so that

$$
y=A'B'x=ABx.
$$

**We have changed the internal representation without changing the overall input–output mapping.** For a general neural network with elementwise nonlinear activations, arbitrary rotations need not be symmetries of a fixed architecture. The exact equivalence above applies to a linear intermediate representation.

The same idea arises in tensor coordinate transformations: the components of a representation can change without changing the relation being described.

> **Mathematical note:** For linear operators, similarity transformations preserve eigenvalues and trace. For general tensors or mappings between different spaces, invariants must be discussed in accordance with the transformation rules and metrics involved. In layers with identical elementwise activations and connectivity that permits corresponding rearrangements, hidden units can still be permuted. For ReLU, positive homogeneity also allows the incoming weights and bias of a unit to be multiplied by a positive scalar and its outgoing weights to be divided by the same scalar. These are reparameterization symmetries of specific architectures, not arbitrary rotational symmetries.

### 4.2 Joint Directions and Joint Action Are Different Things

Suppose \( x_1,x_2 \) are two appropriately scaled, nonnegative absolute activity levels, such as the concentrations of two molecules. Zero here means that the corresponding activity level is zero, not that its deviation from a reference state is zero. Besides the original coordinates, we may define

$$
r_+=\frac{x_1+x_2}{\sqrt{2}},\qquad
r_-=\frac{x_1-x_2}{\sqrt{2}}.
$$

This is an orthogonal coordinate transformation (the orientation of one of the chosen axes can also be reversed). It allows us to shift from observing individual units to observing their joint variation and relative difference.

But if a function requires the participation of both molecules, another potentially more meaningful descriptor is

$$
r_{12}=x_1x_2.
$$

When one activity level is zero, the other may still be present, but this second-order combination term vanishes. This is not simply a rotation of the original coordinates; it incorporates joint action into a new feature representation.

![Figure 3: Linear coordinate transformation and second-order joint action](figures/03-rotation-and-product.svg)

*Figure 3. The left panel changes the orthogonal descriptive axes of the same state; the right panel takes the product of the two units as a second-order combinatorial feature. The values are mathematical illustrations, not measurements of a biochemical reaction.*

**Coordinate transformations help us identify directions of interaction anew; higher-order tensor representations allow us to describe joint action directly.** These are complementary, not identical, operations.

### 4.3 The Order of an Observed Response Need Not Equal the Order of Its Generative Interaction

The same joint action need not manifest primarily as a second-order response near a reference state. Let the reference activity levels be \( c_1,c_2>0 \), and write \( x_i=c_i+\delta_i \). We have the exact expansion

$$
(c_1+\delta_1)(c_2+\delta_2)
=c_1c_2+c_2\delta_1+c_1\delta_2+\delta_1\delta_2.
$$

For sufficiently small perturbations, provided that the first-order terms do not cancel, functional changes are generally dominated by the first-order response. Yet the coefficient of \( \delta_1 \) is precisely its partner's reference activity \( c_2 \), and the coefficient of \( \delta_2 \) is \( c_1 \). The local sensitivity of a single unit already carries information about the conditions under which other units participate in the interaction. For example, when the reference state changes from \( (1,1) \) to \( (1,3) \), the first-order response changes from \( \delta_1+\delta_2 \) to \( 3\delta_1+\delta_2 \), while the original product rule remains unchanged.

More generally, for a quadratic form \( \phi(x)=x^{\mathsf T}Bx \) (\( B=B^{\mathsf T} \)), near \( x=c+\delta \) we have

$$
\phi(c+\delta)=c^{\mathsf T}Bc+2c^{\mathsf T}B\delta+\delta^{\mathsf T}B\delta.
$$

Even if the environment changes only the reference state \( c(e) \), the local first-order coefficient can become \( L_e=2c(e)^{\mathsf T}B \). This results from contracting the original second-order coefficient with the reference state, and echoes the state-dependent effective parameters in Section 1.3. **The order of an observed local response need not equal the order of its generative interaction.** This does not mean that the original second-order relation has disappeared.

From a tensor perspective, \( x\otimes x \) contains second-order product components, while \( x^{\otimes 3} \) contains third-order product components. If a functional readout \( \phi_a \) is sufficiently smooth near a reference point \( c \) in continuous state coordinates, a finite-order Taylor expansion in the local deviation \( \delta \) can be written as

$$
\begin{aligned}
\phi_a(c+\delta;e)={}&\phi_a(c;e)+\sum_i A_{ai}(e)\delta_i\\
&+\sum_{ij}B_{aij}(e)\delta_i\delta_j\\
&+\sum_{ijk}C_{aijk}(e)\delta_i\delta_j\delta_k+o(\|\delta\|^3).
\end{aligned}
$$

Here we assume three continuous derivatives, with the factorials absorbed into the coefficients. The variable \( e \) denotes environmental conditions, and the coefficients are evaluated at the chosen reference point. If that point changes with the environment, this dependence is also included in the coefficients. If \( \delta'=R\delta \), the first-order coefficient becomes \( AR^{-1} \), each of the two input indices of the quadratic coefficient is transformed by \( R^{-1} \), and the cubic coefficient is transformed analogously. With the reference point and all relevant components transformed consistently, the function being described remains the same.

This local representation does not assume that real biological systems are globally polynomial, nor does it treat discrete DNA sequences directly as differentiable variables. Second- and higher-order terms may arise from joint molecular action, internal dynamics, nonlinear readouts, or combinations of these factors. Their physical origin cannot be determined from the coefficients alone.

From the perspective of dimension–order transformation, the question is whether relationships originally distributed among individual variables can be lifted into higher-order descriptive objects that are easier to identify. This does not introduce new independent physical degrees of freedom, since the components of \( x\otimes x \) are still determined by \( x \).

Listing multiple constituent units in a single vector provides coordinates for the original state, but does not necessarily provide a complete function basis for describing their joint action. Some combinations formed at a lower level, such as molecular complexes, can become effective single state variables in a higher-level reaction network. If these intermediate levels of interaction are omitted, the flattened functional map may require more complicated relationships to describe. Even when the final functions are identical, they may not reveal the actual generative pathways.

For example, in an idealized combinatorial feature model, let \( C=x_1x_2 \) and \( \phi=C^2 \). Flattening the representation gives

$$
\phi=(x_1x_2)^2=x_1^2x_2^2.
$$

In terms of the intermediate variable \( C \), the function is quadratic; in terms of the original constituent coordinates, it is quartic. This contrasts with local contraction discussed above: localization may make a lower-degree response dominant, while flattening may increase the polynomial degree required for description. Here \( C \) is only a mathematical combinatorial feature, not a concentration model of an actual molecular complex. **Tensor order, the degree of a combinatorial feature, and the generative hierarchy of actual interactions need not correspond one to one.**

### 4.4 Cross Terms Can Disappear, but Physical Constraints Must Remain

We can take the previous example one step further. Rewriting \( x_1x_2 \) in the combined coordinates gives

$$
x_1x_2=\tfrac12(r_+^2-r_-^2).
$$

What was a cross term between two units in the original coordinates becomes a second-order effect along each of two combined directions. The corresponding quadratic-form coefficient matrices are

$$
B=\tfrac12\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad
B'=\tfrac12\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
$$

This tells us that the presence or absence of cross terms is not a coordinate-independent criterion. Eliminating a cross term does not mean that the original physical interaction has disappeared; conversely, a cross term does not necessarily imply direct binding between two molecules. **Simplifying a representation and identifying a mechanism are different tasks.**

> **Mathematical note:** For a general quadratic form \( x^{\mathsf T}Bx \), only the symmetric part \( (B+B^{\mathsf T})/2 \) of \( B \) contributes; diagonal terms are curvature coefficients along the chosen coordinate directions, not cross terms between distinct units. If \( x'=Rx \), then \( B'=R^{-\mathsf T}BR^{-1} \). By Sylvester's law of inertia, real symmetric quadratic forms preserve their rank and the numbers of positive, negative, and zero eigenvalues under invertible linear congruence transformations. If \( R \) is orthogonal, the ordinary matrix eigenvalues, including their multiplicities, are also preserved.

More importantly, the presence or absence of a substance has a special physical meaning. If \( x_1,x_2 \) here are appropriately scaled **absolute nonnegative concentrations** (rather than the local deviations \( \delta_i \) in the previous section), the original constraints \( x_1,x_2\geq0 \) become

$$
r_+\geq |r_-|.
$$

Here \( x_1=0 \) corresponds to \( r_-=-r_+ \), and \( x_2=0 \) corresponds to \( r_-=r_+ \). By contrast, \( r_-=0 \) means that the two concentrations are equal, not that one substance is absent. This condition may also be realized through a joint intervention, but it is not the removal of a single substance.

![Figure 4: Coordinate transformation of cross terms and physical constraints](figures/04-coordinate-constraints.svg)

*Figure 4. The upper panel shows two representations of the same quadratic form. The lower panel transforms the admissible region of nonnegative concentrations and the two absence boundaries into combined coordinates. The illustration does not assume that every admissible concentration can be independently realized within a cell.*

Combined coordinates can therefore simplify functional descriptions, but do not automatically provide new physical degrees of freedom. The new representation must still account for the original admissible states, interventions, and other constraints on interactions. This is a central issue to examine when moving from constituent units toward a functional basis.

## 5. How the Environment Changes Effective Interactions

### 5.1 Environmental Dependence in Drosophila Shadow Enhancers

In 2010, Frankel and colleagues studied the regulatory region of *shavenbaby* (*svb*), a gene involved in the formation of larval trichomes in Drosophila. When a region containing two secondary enhancers, Z and DG2, was deleted, the flies exhibited only relatively minor trichome defects at 25°C, but the defects increased markedly at 17°C and 32°C. At extreme temperatures, a transgene in which the Z enhancer drove *svb* cDNA restored lateral trichome numbers to wild-type levels, while restoration in the dorsal region was weak or absent (Frankel et al., 2010, Fig. 3). The researchers also used a background heterozygous for a loss-of-function allele of *wingless* at 25°C; combining the enhancer deletion with this background significantly reduced trichome numbers (Frankel et al., 2010, Fig. 4). [4]

The study shows that **the same genetic intervention can have different phenotypic consequences in different environments.** Studying its function under only one condition could lead us to mistake a small effect under that condition for an absence of function. The study supports the contribution of enhancers to developmental robustness, but does not by itself demonstrate that the topology of the regulatory network must have been reorganized. Temperature is an external environmental condition, whereas other genes constitute an internal genetic context of interaction. The two need not act through the same mechanism, but both may influence how the function of a given element is manifested.

Research on Hsp90 offers another perspective: when the function of this molecular chaperone is disrupted, previously inconspicuous morphological variation can become apparent in different genetic backgrounds of Drosophila. [5] Whether genetic variation exists and whether the internal architecture allows it to be expressed are two different questions. Research on cryptic genetic variation similarly examines how genetic or environmental perturbations reveal previously inconspicuous differences. [6]

### 5.2 The Environment Is More Than Another Input Value

Consider a conceptual dynamical-system representation:

$$
\dot z=F(z;g,e),\qquad z(0)=z_0(g,e),\qquad
\phi=\Pi(z;g,e).
$$

Here \( g \) is genetic structure, \( z \) is the developmental or molecular state, and \( e \) denotes environmental conditions, which may vary with time. The function \( F \) describes the generation and evolution of the state, while \( \Pi \) describes the functional readout. With \( g \) fixed, these can be regarded as effective dynamics \( F_g \) and a readout \( \Pi_g \) indexed by genetic structure. This is precisely the parameter role discussed in Section 1.3. Both genetic structure and the environment can influence the initial state, effective dynamics, and readout; they do not occur only at the front end of the model.

When we say that the environment changes interactions, we can consider at least four possibilities:

| Mode of change | Difference being described |
| --- | --- |
| Change in regulatory strength | Reaction rates or regulatory responses change along the same pathway. |
| Switching of interaction pathways | A previously secondary pathway begins to dominate functional generation. |
| Weakened or failed compensation | Previously buffered variation becomes apparent. |
| Change in readout threshold | Similar internal states may yield different functional outcomes. |

![Figure 5: Four ways the environment may alter effective interactions](figures/05-environment-mechanisms.svg)

*Figure 5. Four possible modes of change, with dashed and solid lines distinguishing conditions. These categories are not mutually exclusive, nor are they four mechanisms derived directly from Frankel's experiments. All curves are schematic.*

The same phenotypic change may have different underlying sources. The local product expansion in Section 4.3 also shows that if the environment alters the activities of jointly participating molecules, local sensitivity may change even if the underlying rule remains unchanged. This provides a simple mathematical illustration of context dependence, but does not claim that the buffering mechanism in Frankel's experiments is this product model. Distinguishing actual mechanisms requires not only phenotypic measurements but also observations of molecular states, the timing of interactions, and the results of targeted interventions.

A distinction is particularly important here: a mathematical coordinate transformation merely changes the representation, whereas a change in effective biological interactions involves actual changes in molecular states, dynamics, or readout conditions. The latter does not mean that fundamental physical or chemical laws are rewritten. If the environment is incorporated into a complete microscopic model, the system can also be described using the same underlying rules. Different effective rules are descriptions made at a chosen scale.

## 6. The Same Function, Different Futures

### 6.1 Functional Stability Does Not Imply an Unchanged Internal Architecture

In machine learning, different internal combinations may produce the same output. The underspecification discussed by D’Amour and colleagues (2022) describes how multiple models can perform similarly on an existing evaluation distribution but behave differently in deployment or under new conditions. [7] This concerns model selection and evaluation and is not equivalent to historical changes in biological generative mechanisms, but it provides a useful conceptual comparison. In living systems, developmental buffering also means that some genetic differences need not immediately manifest in function. Developmental system drift in evolutionary developmental biology more directly addresses the phenomenon in which homologous traits retain similar phenotypes while their underlying genetic or developmental mechanisms gradually diverge. [8]

This leads us to ask: if present functions are the same, does that also imply the same capacity to exhibit functions in the future?

Suppose the effective functional maps of two interaction architectures are \( H_A \) and \( H_B \), and that in common, compatible perturbation coordinates and a reference environment \( e_0 \),

$$
H_A(0;e_0)=H_B(0;e_0).
$$

The equality above does not imply that the following equality of local derivatives holds:

$$
D_x H_A(0;e_0)=D_x H_B(0;e_0).
$$

Nor does it guarantee that their outputs remain equal in another environment \( e_1 \). The simplest example is \( H_A(x)=1+x \) and \( H_B(x)=1+3x \): both have the same readout at \( x=0 \), but their responses to new perturbations differ.

![Figure 6: Principal response directions for the same input coordinates under different conditions](figures/06-environment-directions.svg)

*Figure 6. The same two perturbation coordinates can have different principal directions and magnitudes of functional response in two environments. The ellipses schematically represent local sensitivity structures, not observed distributions of variation.*

![Figure 7: The same function, different future responses](figures/07-same-function-different-future.svg)

*Figure 7. Two hypothetical interaction architectures exhibit similar functions under their original conditions but may diverge under new environments or perturbations. The response plot on the right uses the two linear toy functions above, not experimental results.*

If, however, the two architectures are merely different coordinate representations of the same physical system, with all interventions and readouts transformed correspondingly, then they do not have genuinely different futures. What is at issue here is the possibility of substantively different generative relationships, not merely freedom of representation.

**Evolution may already have changed the conditions under which life can exhibit other phenotypes in the future, even before the currently observed phenotype changes.**

### 6.2 Functional Responses Have Directionality

Near a fixed genetic background, environment, and reference state, if meaningful continuous perturbation coordinates can be defined, the local response can be written as

$$
\delta\phi\approx L_e\,\delta x.
$$

With explicitly scaled coordinates and metrics for both input and output, we can further perform a singular value decomposition:

$$
L_e=U_e\Sigma_e V_e^{\mathsf T}.
$$

The columns of \( V_e \) give combinatorial directions of input perturbation, while \( U_e \) gives corresponding directions of functional response. Nonzero singular values describe the magnitude of the local response along these directions. Perturbations of the same magnitude can produce markedly different results in different directions.

For example, if two singular values are 25 and 0.01, the ratio of local response magnitudes for their respective unit input directions is

$$
\frac{25}{0.01}=2500.
$$

If the input variances in the two directions are equal, the ratio of the corresponding output variances is \( 2500^2=6\,250\,000 \). These numbers are intended solely to illustrate differences in directionality and magnitude; they are not parameters of actual biological systems. The singular values and directions themselves also depend on the chosen metrics, observables, and reference state.

**Functional sensitivity has directionality.** The combinatorial directions discussed here need not be coordinates of individual genes or molecules; they can be directions in which multiple interaction states change together. This takes the question of functional adjustability beyond a single numerical value toward a description with both direction and scale.

## 7. From Functional Responses to Evolutionary Accessibility

**A direction in which a function changes readily is not necessarily a direction that evolution can readily reach.**

A local response answers the question: given a perturbation, how will the function change? Evolutionary accessibility must also address how that perturbation arises, whether new structures can form, whether intermediate states can survive and reproduce, whether the differences have a heritable basis, and under which environmental, selective, and drift conditions they persist. Research on developmental bias and genotype–phenotype maps has already provided important foundations. [3, 9–10]

### 7.1 From Genetic Variation to Functional Variation

To distinguish sources of variation from the generation of functional effects, we can use \( u \) to encode particular genetic variants, such as allele substitutions or well-defined mutational interventions. For discrete genetic variation, the following is a local linear approximation or finite-difference model defined relative to a chosen reference background, small-effect regime, and encoding; it is not direct differentiation of DNA sequences.

$$
\delta x\approx J_e\delta u,\qquad
\delta\phi\approx L_e\delta x+K_e\delta u.
$$

Here \( J_e \) describes how genetic variation changes selected internal states, \( L_e \) describes the local functional responses to those states, and \( K_e \) accounts for genetic effects not mediated by \( x \) at this level of description, such as changes in effective rules or readouts. If the state description already includes the relevant mediating processes, \( K_e \) may not need to be listed separately. Combining the expressions gives

$$
D_e=L_eJ_e+K_e,\qquad \delta\phi\approx D_e\delta u.
$$

This decomposition separates contributions according to the chosen variables; it does not assume that the three operators can be identified independently from phenotypic data. If the source of perturbation is \( \delta u \), with covariance \( C_u \), and we neglect other perturbations and higher-order residuals, then

$$
C_\phi(e)\approx D_e C_u D_e^{\mathsf T}.
$$

Only in the simplified case where \( K_e=0 \) and \( C_x\approx J_eC_uJ_e^{\mathsf T} \) does this reduce to \( C_\phi\approx L_eC_xL_e^{\mathsf T} \). **The sources of variation and the generative relationships jointly determine the resulting functional variation.**

### 7.2 Directions of Sensitivity and Variation Generation

Consider two scaled state directions, with

$$
L=\begin{pmatrix}4&0\\0&1\end{pmatrix},\qquad
C_x=\begin{pmatrix}0.01&0\\0&1\end{pmatrix}.
$$

Although the response to a unit perturbation in the first direction is four times that in the second, the output covariance is

$$
LC_xL^{\mathsf T}=\begin{pmatrix}0.16&0\\0&1\end{pmatrix}.
$$

The principal direction of variation is instead the second direction. A perturbation that can be amplified need not be one that is generated in abundance.

![Figure 8: Sources of variation and functional sensitivity jointly determine output variation directions](figures/08-variation-directions.svg)

*Figure 8. In this toy model, the first direction has a greater response magnitude but a smaller input variance, so the principal direction of output variation remains the second. The ellipse semiaxes are proportional to standard deviations; they are not population evolutionary trajectories.*

This distinction has a direct connection to quantitative genetics. The classical \( G \) matrix describes additive genetic covariance in a population, while the \( M \) matrix describes genetic variance and covariance supplied by new mutations, typically normalized with respect to generations and mutation rates. Under conditions in which the multivariate breeder's equation applies, the short-term response of mean traits to selection can be expressed as

$$
\Delta\bar\phi=G\beta,
$$

where \( \beta \) is the selection gradient. [11] Given a chosen scaling and unit direction \( b \), \( b^{\mathsf T}Gb \) describes evolvability along that direction. The direction corresponding to the largest eigenvalue of \( G \) is the genetic line of least resistance studied by Schluter. [12–13] It influences the response to selection but does not guarantee that long-term evolution will follow that direction.

| Level | Question to be answered |
| --- | --- |
| Functional sensitivity | Given a perturbation, how much does the function change? |
| Generation of mutational variation | Which phenotypic differences are more frequently produced by new mutations? |
| Population-level genetic response | How does existing additive genetic variation respond to selection? |
| Evolutionary accessibility | Which functions can arise and persist along actual intergenerational paths? |

The \( C_\phi \) in this note denotes the general covariance of functional readouts and is not directly equivalent to \( G \) or \( M \). A correspondence can be established only when the sources of perturbation, genetic components, and normalization satisfy the relevant definitions. Local covariance alone cannot determine long-term accessibility either. Studies of developmental bias and regulatory networks have long investigated how generative mechanisms influence directions of variation. From the perspective of representation and decomposition of interactions, this note raises a question for further investigation: as environmental conditions and genetic backgrounds change, how do the sources of variation and the effective generative mapping each change, and how do they jointly shape future variation? [9]

### 7.3 From Individual Function Back to Intergenerational Evolution

The environment of living organisms is not an eternally fixed examination paper. Life can alter soils, gases, habitats, and ways of living, and these altered environments become conditions for subsequent biological activity and evolution. Individual plasticity and intergenerational evolution are not the same. Changes in evolutionary paths can only be discussed once variation, inheritance, and population processes are taken into account.

Machine learning often adjusts parameters using specified loss functions and update rules. Natural evolution, by contrast, has no predefined global training objective spanning all environments and generations. Natural selection can alter the genetic composition of populations, but not every change is caused by selection, and evolution cannot be equated directly with gradient descent. More extensive formal work already connects evolution and learning theory, including studies of learning in evolution and the capacity of developmental networks to generalize. [14–15] These works offer starting points for deeper reading without requiring a one-to-one correspondence between neural network parameter updates and biological evolution.

Thus, when considering the reuse of existing genetic elements, cryptic variation, and convergence across different histories, we should attend not only to which functions have been retained but also to which generative relationships and conditions of accessibility have changed.

This is precisely the point of *Evolution Reshapes the Possibilities of Life*: evolution does not merely take place within existing possibilities; it may also change the structure of those possibilities themselves.

## 8. How to Identify Interaction Relationships More Clearly

### 8.1 Identical Phenotypic Statistics Cannot Uniquely Determine Internal Structure

**Observing only the statistical distribution of phenotypes is often insufficient to determine a complete mechanism.** Consider the simplified case \( K_e=0 \) in Section 7.1, retaining the covariance matrix \( C_x \) of state perturbations. In an approximation that neglects additional observation noise and other sources of variation,

$$
C_\phi\approx L_e C_x L_e^{\mathsf T}.
$$

Let \( W=L_e C_x^{1/2} \). For any orthogonal matrix \( Q \) of compatible dimensions,

$$
(WQ)(WQ)^{\mathsf T}=WW^{\mathsf T}.
$$

Consequently, this covariance factorization alone cannot distinguish all possible \( W \). If \( C_x \) is known and positive definite, we can also construct \( L'_e=WQ C_x^{-1/2} \) to obtain the same covariance. Biochemical constraints, known reaction networks, or intervention data may nevertheless rule out many of these candidates. Statistical nonuniqueness of this kind is not proof that an actual biological system possesses arbitrary rotational freedom.

Likewise, two different internal generative mechanisms may yield similar outcomes within a finite range of observations. Pure coordinate equivalence, nonidentifiability under limited data, and genuinely different physical mechanisms must be distinguished.

### 8.2 Formulating Testable Questions about Combinatorial Relationships

If combinatorial relationships are indeed better suited than individual gene coordinates to describing a function, this perspective should produce testable differences, such as more reliable cross-condition predictions or a better explanation of combined interventions.

| Research approach | Relationship to be identified |
| --- | --- |
| Time series and molecular state measurements | How the system changes and recovers after perturbation, distinguishing internal dynamics from the final readout. |
| Targeted and combined interventions | Whether individual effects are additive and which combinations exhibit nonadditive effects. |
| Replication across environments | Which directions of interaction remain stable and which change with conditions. |
| New mutations or combinations not used in modeling | Whether the combinatorial model provides additional, falsifiable predictions. |

For example, for two binary interventions \( a,b\in\{0,1\} \), we can first compare a contrast within the same environment and on the same phenotypic scale:

$$
I_{12}(e)=\phi_{11}(e)-\phi_{10}(e)-\phi_{01}(e)+\phi_{00}(e).
$$

Here \( \phi_{ab}(e) \) denotes the mean functional readout for the corresponding intervention combination. If \( I_{12}(e) \) differs from zero beyond experimental error, the effect of the double intervention on that scale cannot be obtained simply by adding the two individual effects. This can serve as a starting point for identifying combinatorial relationships, but the expression alone cannot establish direct molecular binding. Nonlinear readouts and other indirect mechanisms may also produce such an outcome. This is a nonadditivity contrast under a fixed background and readout scale; it is related to research on epistasis, but is not directly equivalent to statistical epistasis defined in terms of population allele frequencies. [16] Research on global epistasis also demonstrates that even additive genetic effects on a latent trait may produce apparent nonadditivity after a nonlinear mapping. [17]

The local product expansion in Section 4.3 provides a minimal example of this test. If the two absolute activity levels change from \( c_1,c_2 \) by amounts \( a,b \), respectively, and all four states are realizable, their four-point difference is exactly

$$
(c_1+a)(c_2+b)-(c_1+a)c_2-c_1(c_2+b)+c_1c_2=ab.
$$

This difference eliminates the constant and individual first-order terms. Appropriate combined perturbations can therefore test for nonadditivity without reducing an activity level to absolute zero. The distinctive value of complete removal is that it also examines the boundary condition of material absence; an actual gene knockout need not be equivalent to setting a single activity level to zero. When both perturbations are reduced by the same factor, the nonadditive signal \( ab \) decreases by the square of that factor. With limited measurement precision, moderately increasing the perturbations or using complete removal may still improve experimental discrimination, provided that additional physiological responses and physical constraints are taken into account.

The next questions are whether physically meaningful combinatorial directions can be identified, which measurable relationships remain invariant under different coordinate representations, and which directions actually change across environments. If adding combinatorial terms does not increase testable explanatory power, the resulting representation remains merely a redescription.

### 8.3 What Makes a Combination a Good Functional Basis?

A functional basis should do more than fit the data. This note favors the following criteria for examining candidate representations:

| Criterion | Desired property |
| --- | --- |
| Physical compatibility | Respects realizable material states and intervention constraints; abstract features should also be accountable in terms of the original constraints. |
| Consistency with interventions | Explains the effects of individual and combined interventions and identifies the conditions supporting an interaction. |
| Cross-condition prediction | Provides testable predictions for new environments, mutations, or combinations not used in modeling. |
| Representational simplicity | Describes functions using appropriate combinatorial features and orders, avoiding unnecessary complexity. |
| Ability to identify structure | Distinguishes different generative mechanisms as far as possible, rather than merely reproducing the same output. |

**Physical compatibility is the basic requirement; combined interventions and cross-condition prediction are the primary criteria for discrimination.** Abstract coordinates need not be directly and independently manipulable. What matters is that their corresponding physical states and interventions can be accounted for. Stability across environments also does not mean that the coefficients must always remain unchanged; rather, the representation should be able to describe how effective interactions change with conditions.

Representational simplicity and simplicity in describing constraints need not go hand in hand. As Figure 4 illustrates, combined coordinates diagonalize the functional quadratic form but turn previously separate nonnegativity restrictions into a joint constraint between the two directions. When selecting a functional basis, we should consider not only whether the functional map itself is simple but also whether admissible states and intervention relationships can be described clearly. Sometimes retaining the correspondence between material coordinates and functional representations is more suitable than seeking a single unified basis. These are research criteria, not an established method for solving for a unique basis.

### 8.4 Directions for Further Exploration

Three interconnected questions can guide further investigation. First, how do genetic structures establish effective interaction parameters through actual molecular processes? Second, which higher-order relationships manifest as lower-order effective rules through contraction with reference states or through intermediate levels of interaction? When choosing coordinates and tensor orders, how can functions, physical constraints, and interventions be described together? Third, how do the sources of genetic variation, internal generative mappings, and environmental conditions jointly change future functional variation and accessibility?

One could begin with a regulatory system for which well-defined molecular measurements and combined-intervention data are available, compare unit coordinates with combinatorial representations, and evaluate their explanatory power using the same data, interventions, and previously unseen conditions. If a more complex representation provides no additional testable insight, its mathematical form alone is no reason to prefer it. Existing research in quantitative genetics, developmental bias, epistasis, and evolutionary learning offers entry points for investigating these questions in the literature.

## Conclusion: From Constituent Units to Generative Relationships

![Figure 9: The conceptual path from internal representation to evolutionary possibilities](figures/09-thought-path.svg)

*Figure 9. The conceptual path of this note, not a causal sequence of developmental or evolutionary events.*

Once we can identify the constituent units of a system, it is natural to use them as the starting point for describing that system. Yet the basic units that constitute a system need not be the basic units best suited to describing its interactions.

Constituent units provide physically meaningful intervention coordinates, while a functional basis may consist of another set of combinatorial directions. Cross terms may disappear through a change of representation, but the original physical constraints cannot disappear as a result. A local first-order response may also encode higher-order joint action; simplifying the functional representation need not simplify the overall interactions and constraints. Machine learning shows us the differences between original inputs, internal representations, and functional outputs. Tensors allow us to recast joint action distributed among units into relationships that can be directly described and compared. Life further shows us that these relationships must form within actual physicochemical conditions, environments, and historical constraints.

Our understanding of genes should not stop at what they are and what they can encode. It should extend to the kinds of interactions in which they can participate, and the conditions under which those interactions can form, persist, and manifest.

Starting from insights into machine learning is not an attempt to translate life into a neural network, but a way to identify anew life's own generative relationships. It is precisely because combinatorial relationships can change within physical constraints that the future functional possibilities of life need not be forever determined by its present form.

**What evolution rewrites is not only the functions life exhibits today, but also the conditions governing which forms of joint action can arise in living systems and which functions life can exhibit in the future.**

---

## References and Further Reading

1. Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762).
2. Ha, D., Dai, A. M., & Le, Q. V. (2017). HyperNetworks. *International Conference on Learning Representations (ICLR)*. [arXiv:1609.09106](https://arxiv.org/abs/1609.09106).
3. Wagner, G. P., & Zhang, J. (2011). The pleiotropic structure of the genotype–phenotype map: the evolvability of complex organisms. *Nature Reviews Genetics*, 12, 204–213. [doi:10.1038/nrg2949](https://doi.org/10.1038/nrg2949).
4. Frankel, N., Davis, G. K., Vargas, D., Wang, S., Payre, F., & Stern, D. L. (2010). Phenotypic robustness conferred by apparently redundant transcriptional enhancers. *Nature*, 466, 490–493. [doi:10.1038/nature09158](https://doi.org/10.1038/nature09158).
5. Rutherford, S. L., & Lindquist, S. (1998). Hsp90 as a capacitor for morphological evolution. *Nature*, 396, 336–342. [doi:10.1038/24550](https://doi.org/10.1038/24550).
6. Gibson, G., & Dworkin, I. (2004). Uncovering cryptic genetic variation. *Nature Reviews Genetics*, 5, 681–690. [doi:10.1038/nrg1426](https://doi.org/10.1038/nrg1426).
7. D’Amour, A., et al. (2022). Underspecification presents challenges for credibility in modern machine learning. *Journal of Machine Learning Research*, 23(226), 1–61. [Full article](https://jmlr.org/papers/v23/20-1335.html).
8. McColgan, Á., & DiFrisco, J. (2024). Understanding developmental system drift. *Development*, 151, dev203054. [doi:10.1242/dev.203054](https://doi.org/10.1242/dev.203054).
9. Uller, T., Moczek, A. P., Watson, R. A., Brakefield, P. M., & Laland, K. N. (2018). Developmental bias and evolution: A regulatory network perspective. *Genetics*, 209, 949–966. [Full article](https://academic.oup.com/genetics/article/209/4/949/5930979).
10. Ahnert, S. E. (2017). Structural properties of genotype–phenotype maps. *Journal of the Royal Society Interface*, 14, 20170275. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550974/).
11. Lande, R. (1979). Quantitative genetic analysis of multivariate evolution, applied to brain:body size allometry. *Evolution*, 33, 402–416. [doi:10.1111/j.1558-5646.1979.tb04694.x](https://doi.org/10.1111/j.1558-5646.1979.tb04694.x).
12. Schluter, D. (1996). Adaptive radiation along genetic lines of least resistance. *Evolution*, 50, 1766–1774. [doi:10.1111/j.1558-5646.1996.tb03563.x](https://doi.org/10.1111/j.1558-5646.1996.tb03563.x).
13. Hansen, T. F., & Houle, D. (2008). Measuring and comparing evolvability and constraint in multivariate characters. *Journal of Evolutionary Biology*, 21, 1201–1219. [doi:10.1111/j.1420-9101.2008.01573.x](https://doi.org/10.1111/j.1420-9101.2008.01573.x).
14. Watson, R. A., & Szathmáry, E. (2016). How can evolution learn? *Trends in Ecology & Evolution*, 31, 147–157. [PubMed](https://pubmed.ncbi.nlm.nih.gov/26705684/).
15. Kouvaris, K., Clune, J., Kounios, L., Brede, M., & Watson, R. A. (2017). How evolution learns to generalise: Using the principles of learning theory to understand the evolution of developmental organisation. *PLoS Computational Biology*, 13, e1005358. [doi:10.1371/journal.pcbi.1005358](https://doi.org/10.1371/journal.pcbi.1005358).
16. Phillips, P. C. (2008). Epistasis—the essential role of gene interactions in the structure and evolution of genetic systems. *Nature Reviews Genetics*, 9, 855–867. [doi:10.1038/nrg2452](https://doi.org/10.1038/nrg2452).
17. Otwinowski, J., McCandlish, D. M., & Plotkin, J. B. (2018). Inferring the shape of global epistasis. *PNAS*, 115, E7550–E7558. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC6094095/).

**Related articles:** [Evolution Reshapes Life's Possibilities (演化改寫的，是生命的可能性)](https://whalearno.github.io/en/essays/evolution-reshapes-possibilities/) and its theoretical companion, [*From “Selfish DNA” to the Evolution of Interaction Rules*](https://whalearno.github.io/en/notes/selfish-dna-interaction-rules/) (從「自私 DNA」到作用規則的演化).
