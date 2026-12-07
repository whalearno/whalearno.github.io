---
title: "From “Selfish DNA” to the Evolution of Interaction Rules"
date: 2026-11-16
lastmod: 2026-12-07
draft: false
tags: ["Evolutionary Biology", "Gene Regulation", "Noncoding DNA", "Dynamical Systems"]
summary: "Starting from selfish DNA, transposable elements, and shadow enhancers, this manuscript builds a minimally closed model linking cellular dynamics, shared environmental feedback, and population selection, and states falsifiable cross-scale predictions (H1–H6, P1–P3) on how interaction rules reshape evolutionary reachability."
math: true
doi: "10.5281/zenodo.24914888"
concept_doi: "10.5281/zenodo.24914887"
zenodo: "https://zenodo.org/records/24914888"
version: "v1.0-en"
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
---

## A Multiscale Theoretical Manuscript on the Noncoding Genome, Dynamical Reachability, Environmental Feedback, and Population Selection

**Document type:** Interdisciplinary theoretical manuscript: propositions, derivations, evidence, and test designs (not a conceptual essay for general readers)  
**Starting question:** “Could seemingly useless DNA sustain intermediate interaction relationships necessary for other genes to interact with their environment?”  
**Central claim:** Evolution changes not only realized phenotypes and genetic frequencies but also, under specific mechanisms, reshapes the **reachability structure** of dynamical states, regulatory wiring, and genetic variation. Organisms and environments jointly participate in this historical reorganization.  
**Research focus:** Buffering/negative function, channeling of variation, endogenous selection environments, and cross-level mappings; connect three distinct levels of reachability through causal interventions, identifiable quantities, and directional predictions.

---

## Abstract

Only about 1–2% of the human genome directly encodes proteins. Noncoding status neither implies a lack of causal effects nor establishes a host function for every remaining sequence. Starting from selfish DNA, transposable elements, virus-derived regulatory elements, shadow enhancers, and eco-evolutionary feedback, this manuscript examines how noncoding sequences can make measurable causal differences by regulating, buffering, or reorganizing molecular interactions under specified genetic and environmental conditions.

A minimally closed model links cellular and chromatin dynamics, shared environmental feedback, reproductive success, and population updating. Three distinct forms of reachability—dynamical states, regulatory wiring, and population-level evolutionary outcomes—are connected through explicit genotype–dynamics–phenotype–fitness mappings. The Price equation and Lande's selection-response equation are used only under their respective assumptions. Local equilibrium sensitivity and the phenotypic map \(L=\Pi_g-\Pi_zJ^{-1}K\) distinguish the supply of new mutational effects \(M_\phi\) from standing additive genetic covariance \(\mathbf G_\phi\), and show how the directionality of phenotypic effects may arise without implying adaptive benefit.

Three complementary but nonequivalent mechanisms are examined. Regulatory buffering may affect recovery time, noise, or abnormal transition rates while leaving baseline means nearly unchanged. Internal dynamics may selectively amplify or suppress the phenotypic effects of genetic perturbations. Organism-driven changes to a shared environment may make subsequent selection depend on population frequencies and environmental histories. Transgenerational environmental memory and sensitivity near bifurcations provide conditional analytical examples; neither entails cycles, release of cryptic variation, or universal power laws. The terms *salient causal anchor* and *supporting effect* describe intervention-dependent observational roles, not new classes of genes.

Hypotheses H1–H6 and joint cross-scale predictions P1–P3 specify test conditions, directional criteria, and potential failures, while mutational hazard, drift, near-neutral remnants, and negative evidence from chromatin architecture remain explicit alternatives. The potential contribution lies not in a new universal law of evolution, but in identifiable, comparable, and falsifiable cross-scale causal bridges for studying how interaction rules shape the formation, maintenance, and evolutionary reachability of biological functions.

**Keywords:** selfish DNA; noncoding DNA; transposable elements; gene regulatory networks; conditional operators; negative/buffering functions; basins of attraction; equilibrium sensitivity; genetic covariance matrix; Lande equation; Price equation; evolvability; niche construction; reachability; falsifiability.

---

## Core Position: Evolution Acts on “Realized Functions” and Is Constrained by “Reachability Structure”

> **The genetic history of organisms leaves behind not only sequences that directly produce molecular products but also regulatory conditions that molecular systems can realize. Environments change organismal expression; organisms, in turn, change aspects of their environments; and transgenerational variation and selection can alter the rules governing the next generation's responses. Evolutionary inquiry should therefore examine not only expressed traits but also which states and changes are possible to reach.**

This manuscript treats four arguments as links in an indispensable causal chain, **not** as four propositions already established by one mathematical theorem:

1. **The relational character of function:** A sequence's effects depend on genetic background, cellular state, environment, and measurement scale; they are not eternal properties of isolated fragments.
2. **Negative manifestations of robustness:** Some elements may primarily suppress abnormal transitions or shorten recovery from deviations from normal expression; ordinary means alone are insufficient to assess them.
3. **Rewiring as a route to innovation:** Transposable elements can spread regulatory motifs, but they can also be harmful or ineffective. Their historical proliferation may affect subsequent supplies of variation without implying that natural selection necessarily favors “evolvability.”
4. **Multiscale feedback in evolution:** Cellular and developmental systems shape responses to the environment; organismal activity changes some environmental conditions; and population updating through inheritance and selection changes the composition of the next generation's systems.

**The new research emphasis is not to claim that these phenomena have never been observed, but to establish shared, measurable cross-scale bridges and predictions capable of failing.**

In the terminology of this study, **constraining change**, **transmitting change along particular directions**, and **altering the environmental conditions of the next round of change** are three distinct, potentially interacting mechanisms. They correspond, respectively, to dynamical robustness, genotype-to-phenotype effect mapping, and eco-evolutionary closure. Local unobservability across levels is a research clue, not evidence that “all seemingly useless DNA has a hidden function.”

---

## 1. The Starting Question: What Does It Mean to Call a Gene “Useless”?

The discussion began with a common observation: much human DNA does not encode proteins, and roughly half of the genome is traceable to various transposable elements. Much DNA therefore appears to exist largely because it has replicated itself. Combined with examples of ancient viral sequences subsequently repurposed by hosts, this leads to a deeper question: **Could DNA that appears to have no direct function today nevertheless participate in necessary internal interactions of biological systems, with its effects remaining invisible to our current methods of observation?**

This question suggests two related hypotheses.

The first is the **internal interaction-structure hypothesis**: some DNA does not directly correspond to visible biological traits but may contribute to regulation, coupling, redundancy, temporal control, or boundaries on interactions that enable other genes to be expressed under particular conditions. The research question is not which component of another technical system these sequences resemble, but how heritable conditions shape molecular interactions and thereby affect the establishment and maintenance of function.

The second is the **bidirectional organism–environment interaction hypothesis**: evolution should not be imagined solely as environmental elimination of poorly adapted organisms. It should also encompass regulatory-network responses to the environment, organismal modification of environmental conditions, and the transgenerational effects of these responses on population-genetic structure.

Together they motivate the central proposition:

> **Evolutionary outcomes depend not only on which genetic elements directly produce advantageous traits, but also on how regulatory relations among those elements arise, become stabilized, are recombined when environments change, and how organisms themselves modify subsequent conditions of selection.**

This does not reduce modern evolutionary biology to “one-way elimination”; established theory already includes mutation, recombination, drift, migration, and selection. The stronger contention is that **a description limited to “which genes were selected” cannot represent the full causal structure of biological evolution without the mechanisms of gene regulation, development, and ecological feedback.**

### 1.1 Four Terms That Must Be Distinguished

| Term | Precise meaning | Common misunderstanding |
|---|---|---|
| DNA | Hereditary material composed of nucleotides | Calling every segment of DNA a gene |
| Gene | A hereditary unit that produces a functional RNA or protein product; its regulatory organization may be complex | Assuming each gene corresponds directly to one trait |
| Genome | An organism's complete genetic sequence, including genes and other sequences | Confusing “most of the genome is noncoding” with “most genes are useless” |
| Phenotype | Measurable characteristics arising jointly from genotype, development, and environment | Assuming a phenotype is determined directly and entirely by DNA sequence |

Protein-coding sequences account for approximately **1–2%** of the human genome. This does not imply that the remaining **98–99%** lack function. Conversely, transcription or protein binding at a region does not immediately establish that the region is necessary for survival. Different definitions of “function” underlie the debates surrounding ENCODE and its critics. [R4][R26][R27][R28]

---

## 2. The Historical Architecture of the Genome: Selfish DNA, Transposable Elements, and Evolutionary Remnants

### 2.1 “Selfish DNA” Does Not Mean That DNA Has Consciousness or Intent

Richard Dawkins's *The Selfish Gene* (1976) popularized a gene-centered perspective on evolution [R49]. In 1980, Orgel and Crick, and Doolittle and Sapienza, examined how some DNA sequences can proliferate in a genome through their own transmission and replication without providing any evident benefit to the organism as a whole. [R1][R2]

“Selfish” describes **potential conflicts between evolutionary advantages at different levels**, not intention on the part of DNA. Whether an element can increase its copy number within a genome and whether it improves an organism's survival or reproduction are two distinct criteria.

Crucially, **a sequence's historical proliferation through self-replication does not mean it cannot have a host function today; but its historical persistence does not prove that it must be useful today.**

### 2.2 Common Repetitive Elements in the Human Genome

The percentages below are approximate, widely used estimates of genomic composition; they vary with annotation methods and classification conventions. [R3]

| Element | Approximate proportion | Principal evolutionary/molecular characteristics |
|---|---:|---|
| LINE-1 (L1) | ~17% | Some copies encode proteins required for their own retrotransposition |
| Alu (a SINE) | ~11% | Does not encode a complete retrotransposition system; relies on L1 machinery |
| LTR-type retroelements | ~8% | Have structures and evolutionary histories related to retroviruses |
| DNA transposable elements | ~3% | Their characteristic mechanisms may involve cut-and-paste transposition at the DNA level |

LINE-1 and Alu here refer to specific families rather than all LINEs and SINEs. Categories must not be conflated or their percentages arbitrarily summed. Approximately **8%** of the human genome is related to endogenous retroviral (ERV/HERV) sequences. This is an additional classification by evolutionary origin and overlaps with LTR/retroelement categories; **it must not be double-counted in a genomic total**. [R5]

Most ancient transposable-element copies have lost their capacity to move. Replication of the entire genome during cell division is a different process from the additional copying and insertion undertaken by still-active transposable elements.

### 2.3 Why “Seemingly Useless” Is Not a Verdict

Evaluating a DNA segment requires at least four distinct levels:

1. **Biochemical activity:** Is it transcribed, bound by a protein, or marked by a particular chromatin modification?
2. **Cellular causal effect:** Does changing or removing it affect RNA, proteins, chromatin, or cellular responses?
3. **Organismal function:** Do those changes affect development, metabolism, behavior, health, or environmental tolerance?
4. **Evolutionary effect:** Does the effect influence fitness across generations, or indicate a function maintained by natural selection?

A DNA segment may display measurable biochemical activity without any established adaptive function; it may also show no visible effect under ordinary conditions but become causally important under stress. Other sequences may indeed be predominantly nearly neutral remnants or genomic parasites.

A more useful classification than “useful/useless” thus includes **direct action, indirect regulation, conditional dependence, structural action, nearly neutral remnants, potentially harmful sequences, and unresolved cases**. Lynch's mutational-hazard/drift explanation must be retained as a formal null hypothesis: in populations with relatively small effective sizes, where weak selection struggles to purge mildly deleterious sequences, genomes may accumulate substantial amounts of DNA without adaptive host function. A few examples of domestication cannot justify extrapolating necessary hidden functions to most sequences. [R29]

A quantitative constraint is also relevant. If an element is advantageous only in a stress environment occurring with probability approximately \(\pi_E\), conferring a selective advantage \(s\) in that environment and being nearly neutral otherwise, then in a simplified model with weak selection and low costs, the mean selective effect is of order \(s_{\mathrm{eff}}\simeq\pi_Es\). Comparisons with drift often use \(1/(2N_e)\) as an order-of-magnitude reference, not a hard threshold ensuring persistence. Temporal correlations in stress, costs outside stress periods, linkage, and actual effective population-size histories can change the outcome. Nor can this scale be converted directly into an “upper bound on the total amount of functional noncoding DNA.”

---

## 3. From DNA to Biological Function: Underlying Conditions, Interactions, and Functional Realization

Introductory treatments often summarize molecular information flow as:

\[
\mathrm{DNA}\xrightarrow{\text{transcription}}\mathrm{RNA}
\xrightarrow{\text{translation of some RNAs}}\mathrm{Protein}.
\]

But this is only part of molecular information flow. Not all RNA is translated. Proteins are not merely final outputs; many are **transcription factors, signal receptors, enzymes, or structural components** controlling other genes.

For an account of how functions arise, a more useful analytical sequence is **underlying materials and heritable conditions → molecular transformations, coupling, and regulation → observable function**. This is an order of analysis, not an irreversible biochemical assembly line: RNA can itself be functional; proteins, functional RNAs, chromatin, and metabolic states can regulate upstream expression; and external stimuli can alter interactions at every stage. The term *underlying* therefore identifies a starting point relative to the scale of inquiry, not DNA as the sole input to all cellular activity.

The same DNA can give rise to markedly different molecular states in neurons, liver cells, and muscle cells. This is not because each cell type has an entirely different list of genes; it depends on **which genes are activated, where, to what extent, and how they interact**.

### 3.1 Principal Roles in Regulatory Networks

**Promoters** provide sites associated with transcription initiation; **enhancers** can increase gene expression in specified cells and conditions; **silencers** restrict expression; and certain **insulators or boundary elements** affect the range of regulatory interactions. **Transcription factors** recognize DNA sequences and recruit other molecules. **Chromatin states and three-dimensional genome organization** influence whether these sites are accessible and how long-range regulation operates.

In addition, **miRNAs, some long noncoding RNAs, and RNA/protein degradation mechanisms** alter molecular concentrations and the duration of effects after transcription.

A gene regulatory network (GRN) can therefore be understood through the joint action of **heritable regulatory conditions provided by DNA** and **the continually changing states of RNA, proteins, and other cellular components**. The same genome can give rise to different effective regulatory relationships and functional outcomes in different internal and environmental states.

### 3.2 Three Roles in the Formation of Biological Function

First are **heritable regulatory conditions**: some noncoding sequences supply transcription-factor binding sites or other regulatory regions, affecting when, where, and under which conditions molecular interactions can occur. These sequences need not encode the eventual functional product.

Second are **dynamically changing internal states**: RNA, proteins, metabolites, chromatin modifications, and signaling activities form configurations that evolve over time. They contribute to subsequent functions and can regulate the expression conditions from which they arose.

Third are **coordinated interactions and robustness conditions**: coupling among components, partial redundancy, chromatin boundaries, and feedback pathways affect whether functions emerge, remain stable under perturbation, or fail under particular conditions.

Each role is realized through specific molecular mechanisms. DNA, RNA, and proteins are not fixed assignments to three abstract computational layers; a given component may participate in several roles depending on context.

---
## 4. How Evolution Repurposes Existing Elements: From Viruses and Transposons to Host Functions

**Evolutionary repurposing (exaptation/co-option)** describes a structure that arose under one set of historical conditions and was later incorporated into new interaction relationships, contributing to different functions. It does not imply that nature anticipated or designed the new use.

### 4.1 Syncytin: Viral Membrane Fusion Repurposed for the Placenta

**Syncytin** is a classic example of a host's utilization of a protein derived from an endogenous retrovirus. A membrane-fusion capability originally associated with the viral *env* gene was incorporated into cellular fusion processes involved in mammalian placental development. [R6]

This shows that evolution can preserve a molecular capability while embedding it within an entirely different biological interaction network. Distinct mammalian lineages independently captured different *syncytin* or syncytin-like viral *env* genes, supporting the observation that similar functions can emerge through repeated repurposing. [R39]

### 4.2 Arc: Retrotransposon-Related Capsid Assembly and Intercellular RNA Transfer in Neurons

The neuronal activity-regulated **Arc** gene is important in research on synaptic plasticity, learning, and memory. Pastuzyn and colleagues reported in *Cell* (2018) that Arc has an evolutionary relationship to retrotransposon Gag proteins, can assemble into virus-like capsids, package RNA, and participate in intercellular RNA transfer. [R7]

**The classification matters: Arc should not simply be described as “a domesticated human endogenous retrovirus.” A more defensible statement is that tetrapod Arc is evolutionarily related to Gag-associated structures from ancient Ty3/gypsy-like retrotransposons.**

Research on *Drosophila* dArc1 and tetrapod Arc supports independent domestication histories rather than one event inherited across all animals. [R40] The experimentally supported mechanism is not equivalent to “packaging an entire memory into a capsid for delivery to another neuron.” Capsid assembly and RNA transfer have experimental support, but the precise necessity of this transfer process in intact neural circuits and human memory must be assessed separately from Arc's other established synaptic functions.

### 4.3 MER41.AIM2: An Ancient Viral Sequence as an Immune-Stimulus Regulatory Interface

In 2016, Chuong and colleagues found that some sequences derived from endogenous retroviruses had become involved in interferon-responsive gene regulation. Specifically, **MER41.AIM2**, located near *AIM2*, contributes to inducible *AIM2* expression in response to IFN-γ. CRISPR-Cas9 deletion of this element substantially disrupted inducible *AIM2* expression and associated inflammasome responses in the studied cells; restoring *AIM2* expression in the deletion background rescued caspase-1 activation, supporting a causal connection between the regulatory element and downstream inflammasome signaling. [R8]

This example is especially close to the present thesis: **a DNA sequence that does not itself encode the AIM2 protein can nevertheless serve as a necessary regulatory interface between an environmental/immune stimulus and host gene expression (within the tested cells and conditions).**

### 4.4 A Shared Structure Across the Three Cases

The three examples do not share one biochemical pathway, but they do exhibit a general evolutionary logic:

> Existing molecular capability or DNA regulatory site → incorporation into a new interaction network → a new functional consequence for the host → possible maintenance by selection under appropriate conditions.

“Reconfiguration of functional modules” is a justified abstraction across these cases. “Every transposable element harbors an important function waiting to be activated” is not a conclusion they support.

---

## 5. Environment-Dependent Effects of Noncoding DNA: Three Distinct Cases with Causal Evidence

### 5.1 Lactase: Changes in Expression Conditions Rather Than in Protein Function

The **LCT** gene encodes lactase, the enzyme that enables humans to digest lactose. Some populations maintain relatively high lactase expression into adulthood. Associated variants may lie in regulatory regions within the nearby **MCM6** gene rather than in the protein-coding region of *LCT*. Enattah and colleagues identified an important variant associated with adult lactase persistence in 2002. [R9]

Evolution can therefore adjust **when and at which developmental stages expression is maintained** without inventing a new lactase enzyme. The dietary environment created by animal husbandry and dairy consumption can affect the selective value of these variants. Distinct lactase-persistence-associated regulatory variants also evolved independently in African populations, demonstrating that related environmental and cultural conditions can produce similar phenotypic outcomes along different sequence-level paths. [R41]

This **does not** mean that drinking milk causes an individual's DNA to rewrite an enhancer in response to digestive error. It is principally a case of gene–culture/diet coevolution across generations.

### 5.2 Shadow Enhancers: Little Apparent Defect Under Normal Conditions, Clear Effects Under Stress

**Shadow enhancers** can produce partially overlapping or similar expression patterns to other enhancers. Some of their value may lie not in increasing mean output under ordinary conditions but in **reducing expression noise and increasing robustness under environmental perturbation**.

Two important 2010 studies must be distinguished rather than conflated:

- **Perry and colleagues (*Current Biology*) studied the Drosophila *snail* gene.** Under ordinary developmental temperatures, retaining one enhancer system can sometimes support normal gastrulation, whereas high temperature or reduced availability of a key regulatory factor makes systems lacking the other enhancer more susceptible to gene-expression and developmental defects. [R10]
- **Frankel and colleagues (*Nature*) studied the Drosophila *shavenbaby* (*svb*) gene.** Loss of secondary enhancers caused comparatively small defects at permissive temperatures but markedly impaired larval epidermal hair formation under extreme temperatures or other genetic perturbations. [R11]

These are strong experimental examples supporting the proposition that **apparently redundant DNA can play an important role under particular conditions**.

The qualification remains important: **contributing** to a system does not mean an element is **indispensable** in every environment. Interactions may become apparent only after simultaneous perturbation of multiple elements.

### 5.3 Cryptic Genetic Variation: Normally Unexpressed Differences Can Alter Environmental Responses

**Cryptic genetic variation** consists of genetic differences that do not appreciably affect phenotype under particular environments or genetic backgrounds but can become apparent under different conditions. This does not mean that the DNA has been deliberately “stored for future stress.” Network buffering, partial redundancy, expression thresholds, and developmental constraints may jointly account for the phenomenon.

The methodological lesson is that **“no effect observed now” is a negative result under the tested conditions, not a functional negation across every conceivable condition**. Research on Hsp90-mediated buffering provides a useful comparison, but it does not prove that “a larger cellular basin of attraction necessarily corresponds to a larger neutral network in genotype space.” The two spaces require an explicit genetic-effect mapping. [R42]

---

## 6. From One-Way Filtering to Bidirectional Coupling: Organisms Both Adapt to and Change Their Environments

Evolution should not be imagined solely as nature setting a fixed examination and eliminating organisms that answer incorrectly. Environments influence which phenotypes are advantageous, but organisms' metabolism, behavior, nutrient cycling, nest building, microbial activities, and even cultural practices also modify the conditions of subsequent selection.

### 6.1 Niche Construction and Eco-Evolutionary Feedback

**Niche construction** occurs when organisms alter the selective environments encountered by themselves or other organisms. **Eco-evolutionary feedback** focuses further on reciprocal causation: changes in population traits affect ecological processes, which then affect subsequent population evolution. [R12][R13]

Beaver dams offer an intuitive illustration, but three-spined stickleback provide a more concrete experimental case. Adult fish from different origins can modify aquatic plankton communities, nutrients, and ecological conditions in different ways; the resulting environmental differences can change the growth and survival of offspring in the next generation. This is empirical evidence for organisms changing environments and those changed environments affecting descendants. [R14]

### 6.2 One Genotype Can Produce Different Phenotypes

**Phenotypic plasticity** is indispensable to understanding bidirectional interactions: the same genotype may produce different phenotypes in different environments through molecular regulation and developmental programs.

Conceptually:

\[
P=\Phi(G,E,\mathcal H),
\]

where \(P\) is phenotype, \(G\) genotype, \(E\) the present environment, and \(\mathcal H\) developmental history and prior states. Phenotypes cannot change arbitrarily; they are constrained by heritable reaction ranges, developmental mechanisms, and physiological limits.

Individual expression responses to stimuli can occur without changes to DNA sequence. Transgenerational evolution, by contrast, involves the inheritance and frequency changes of genetic variants within populations. The two can interact but must not be conflated.

### 6.3 How Can “Short-Term Responses” Become “Transgenerational Regulatory Evolution”?

The central causal question is when short-term responses can, through heritable variation and selection, alter regulatory responses in later generations. A **possible pathway** is:

1. A new environment stimulates an individual's existing developmental or gene regulatory network, yielding different phenotypic responses.
2. Standing or newly arising genetic variation makes those responses differ among individuals.
3. If response differences affect survival and reproduction, selection changes the frequencies of the underlying genetic variants.
4. Over many generations, response thresholds, strengths, stability, or dependence on environmental stimuli may change.
5. In some circumstances, a phenotype initially requiring a particular stimulus may eventually appear even without that stimulus.

These possibilities relate to **genetic accommodation** and, in a specific form, **genetic assimilation**. Crispo (2007) examined the distinction between the Baldwin effect and genetic assimilation and their evolutionary implications. [R24] Waddington's classic experiments and later analyses by West-Eberhard and others supply the historical and theoretical context. [R15][R16][R17]

**Crucial qualification:** What selection changes and may eventually fix are regulatory mechanisms and phenotypic effects with heritable differences—not acquired experiences being directly “written back” into DNA according to an organism's needs. Stress sometimes alters mutation rates or mechanisms, but this does not imply that organisms can anticipate a particular beneficial mutation and precisely generate it. [R18]

### 6.4 Scholarly Disagreements That Must Be Preserved

Bidirectional causal feedback is not merely hypothetical; nevertheless, its proper theoretical status remains debated. Some scholars advocate an **Extended Evolutionary Synthesis (EES)** that foregrounds developmental bias, plasticity, non-genetic inheritance, and niche construction. Others argue that many such phenomena can be adequately handled within established population-genetic and eco-evolutionary models. [R13]

This manuscript does not declare one school to have superseded another. Instead, it identifies mutually recognizable causal phenomena and organizes them into a clearer framework of interactions.

---

## 7. From Underlying Conditions to Functional Expression: Organizing Interactions and Feedback

This manuscript follows an analytical sequence that can be applied across biological scales: **specify the underlying materials and initial conditions, identify transformations, coupling, and regulation among components, and trace how their joint activity produces observable functions**. This is neither a machine-learning algorithm nor an assumption that biological interactions reduce to a fixed, one-way input–output pipeline. Machine learning may serve as one illustration of structured interactions, but establishing correspondences with its technical components is not a research objective here.

| Analytical stage | Biological components and conditions | Causal question |
|---|---|---|
| Underlying materials and heritable conditions | DNA coding sequences, noncoding regulatory regions, available molecular components, and initial states | Which components and interaction conditions can be realized in the specified environment? |
| Molecular transformation and regulation | Transcription, RNA processing, translation, binding, metabolism, and signaling | Which interactions are activated, inhibited, compensated for, or rewired? |
| Coordinated dynamics | RNA, proteins, chromatin, metabolites, and spatiotemporally dependent feedback | How does the system enter, recover, or depart from particular internal states? |
| Functional expression and observation | Cellular responses, development, physiological performance, and specified phenotypes | Which outcomes are observable, and which differences are masked by scale or background? |
| Persistence and modification of interaction conditions | Organismal environmental effects, reproductive success, and transgenerational genetic updates | Which subsequent functions become accessible as environmental and heritable conditions change? |

### 7.1 The Operational Sequence Is Neither a One-Way Pipeline Nor a Fixed Classification of Molecular Layers

DNA→RNA→protein describes an important flow of molecular information. Yet RNA may itself be functional, while proteins and RNAs can regulate gene expression in return; signaling, molecular resources, and environmental change continually alter these processes. **Underlying conditions → interactions → functional expression** is therefore a way to organize causal questions, not a claim that living systems comprise three strictly feedforward layers.

The models in Chapter 8, \(\dot z=\mathcal F_g(z,e)\) and \(\phi=\Pi(z,g,e)\), make this view concrete: genotype and environment shape the dynamical vector field, internal states evolve over time, and a specified observation map yields a phenotype. Organismal outputs can then feed back through the shared environment and reproductive success to affect subsequent generations. Section 11.3 further investigates how genetic variation changes phenotypic effects through those interactions. These models address **how interactions realize function and constrain future change**, not whether biology implements an existing learning procedure.

---

## 8. The Minimally Closed Master Framework: Connecting Cells, Environments, and Populations Within One Model

A cross-scale causal analysis must connect cellular dynamics, environmental interactions, and reproductive success to a population model that updates across generations, rather than merely list these levels. The following equations provide such a model. **Closure here means that, given states, parameters, initial conditions, and a transmission kernel, the equations can evolve self-consistently; it is not a claim that every real biological mechanism is represented.**

### 8.1 Variables, Observations, and Timescales

Let genotype be \(g\in\mathcal G\), with genotype frequency \(p_n(g)\) in generation \(n\). Let \(x_g(t)\) denote molecular state and \(c_g(t)\) chromatin/regulatory state, so that \(z_g=(x_g,c_g)\). The variable \(e(t)\) describes a shared ecological environment. The quantity \(y_g\) is an **output acting on the external environment**, while \(\phi_g\) is the **individual phenotype being tracked**. They need not be identical. The formal model distinguishes environmental output \(y\) from phenotypic measurement \(\phi\); \(P\) is retained only for general conceptual discussion.

Conceptual cellular and chromatin dynamics are:

\[
\frac{dx_{g,i}}{dt}=\sigma_i\!\left[b_i(g,c_g,e)+A_{ij}(g,c_g,e)x_{g,j}
+B_{ijk}(g,c_g,e)x_{g,j}x_{g,k}\right]-\gamma_i x_{g,i}.
\tag{1}
\]

\[
\dot c_{g,\alpha}=\mathcal K_\alpha(c_g,x_g,e;g).
\tag{2}
\]

In Eq. (1), summation applies only to appropriately repeated indices \(j,k\). The free index \(i\), held fixed on both sides, is **not summed**; nor are \(\sigma_i\) and \(\gamma_i x_{g,i}\) automatically summed over \(i\). The indexed coefficients \(A,B\) are not geometric tensors unless their transformation laws have been established. Noncoding sequences may affect these coefficients, the chromatin-dynamics term \(\mathcal K\), or even the choice of state variables. The chromatin vector field \(\mathcal K_\alpha\) differs from the sensitivity matrix \(K=D_g\mathcal F\) in §11.3.

Define two distinct outputs:

\[
\boxed{y_g(t)=\Psi(z_g(t),g,e(t)),\qquad
\phi_g(t)=\Pi(z_g(t),y_g(t),g,e(t);\mathcal H_g(t)).}
\tag{3}
\]

The term \(\mathcal H_g\) represents developmental/environmental history when it must be modeled explicitly. For example, \(y_g\) may be nutrient consumption, metabolism, or nest-building activity, while \(\phi_g\) may be metabolic capacity, growth rate, response speed, or another measurable trait. If a trait itself affects the environment, one may set \(\phi_g=y_g\), but that equality must not be assumed generally.

### 8.2 Endogenizing the Environment and Bridging to Reproductive Success

Within a generation, the population's mean output affects the shared environment:

\[
\dot e=\mathcal F_{\rm env}\!\left(e,\sum_g p_n(g)y_g(t),t;\eta\right),
\tag{4}
\]

where \(\eta\) denotes ecological feedback strength or other parameters. The environmental vector field \(\mathcal F_{\rm env}\) is distinct from the history variable \(\mathcal H_g\) in Eq. (3). An individual-specific microenvironment, if needed, should be represented by a separate \(e_g^{\rm local}\), not conflated with the shared ecological environment \(e\).

The bridge from dynamical trajectories to reproductive success is:

\[
\boxed{
 w_n(g)=\mathcal W_g\bigl[z_g(0{:}T),\phi_g(0{:}T),e(0{:}T);\omega\bigr]>0.
}
\tag{5}
\]

The functional \(\mathcal W_g\) must specify how states and physiological/ecological histories within a generation determine expected offspring contributions—for instance, survival probability multiplied by reproductive rate, or a positive path functional. Fitness thus **ceases to be an independently assigned exogenous parameter disconnected from the cellular model**. The additional parameters of life history and reproduction are denoted \(\omega\).

In a deterministic model, Eq. (5) can be evaluated from the specified trajectory. If developmental initial conditions, molecular noise, or reproductive events are stochastic, \(w_n(g)\) in that equation instead denotes a **conditional expected offspring contribution**, not the realized offspring count along one random path. Let \(\mathscr E_n=e_n(0{:}T)\) be a given shared environmental history and \(\widetilde{\mathcal W}_g\) the offspring contribution of one stochastic trajectory. More explicitly:

\[
w_n(g\mid\mathscr E_n,p_n)
=\mathbb E\!\left[\widetilde{\mathcal W}_g[Z_g(0{:}T),\Phi_g(0{:}T),\mathscr E_n;\omega]\,\middle|\,g,p_n,\mathscr E_n\right]>0.
\]

This expectation covers the specified distribution of individual initial states and individual-level noise. If the shared environment is itself stochastic, conditioning on its realized history is required first; Eq. (6) is then a **conditional mean-field update**. Averaging over different shared environmental histories generally cannot be performed by moving expectations separately into the numerator and denominator of Eq. (6); finite-population sampling likewise requires its own stochastic treatment.

Under asexual reproduction or an effective transmission-kernel approximation, population updating is:

\[
\boxed{
 p_{n+1}(g')=\frac{\sum_g Q_n(g'\mid g,e,p_n)\,p_n(g)\,w_n(g)}{\sum_g p_n(g)w_n(g)}.
}
\tag{6}
\]

For general sexual reproduction, \(Q\) cannot be treated without modification as a complete rule for recombination; mating and gamete kernels may be needed. Sampling drift in finite populations must also be included explicitly. The simplest boundary condition for environmental transmission across generations is:

\[
 e_{n+1}(0)=e_n(T),\qquad z_{g,n+1}(0)\sim\mu_{g,n+1}^{\mathrm{init}}(\cdot\mid e_n(T)).
\tag{7}
\]

Initializing newborn states from a developmental distribution \(\mu^{\rm init}\) avoids incorrectly treating all parental molecular states as inherited genetic information. Under these definitions, Eqs. (1)–(7) constitute a **computable, minimally closed master framework**.

### 8.3 Niche Construction Makes Selection Frequency-Dependent

Equation (4) shows that environmental history depends on the full distribution \(p_n\). Consequently, reproductive success for the same genotype can be written as \(w_n(g;p_n,e_n(0))\). In a statistical representation of environments experienced by individuals, \(\rho(E\mid g,p_n)\) is more appropriate than \(\rho(E\mid g)\) alone. **Organisms are not only selected by their environments; population composition may help determine how environments develop.**

A genotype advantageous when rare may cease to be advantageous once common. Its entire evolutionary trajectory therefore cannot be summarized by one fixed, single-peaked fitness function, nor can all adaptive outcomes be attributed to genotype alone.

### 8.3.1 Limits on “Rewriting the Selective Environment”: Invasion Frequency and Feedback Criticality

Treating the environment as partly an output of organismal activity means that the fitness landscape is not always fixed from outside. Adaptive dynamics already offers a rigorous treatment of a **rare mutant encountering an environment shaped by resident organisms**. [R51] **A mutant's ability to invade an existing environment does not imply that it can substantially modify the population's shared environment at the moment it first appears.**

As a local illustration, use a two-type simplification of Eq. (25). Let mutant frequency be \(p\), resident frequency \(1-p\), and assume a local environmental equilibrium \(e^*(p)\) at fixed \(p\):

\[
0=\varepsilon(e_{\rm ext}-e^*)+\eta\big[(1-p)u_r(e^*)+pu_m(e^*)\big].
\]

Provided the denominator is nonzero, the implicit function theorem gives:

\[
\frac{de^*}{dp}
=\frac{\eta\,[u_m(e^*)-u_r(e^*)]}
{\varepsilon-\eta[(1-p)u_r'(e^*)+pu_m'(e^*)]}.
\]

Locally, away from criticality and with bounded derivatives, a rare mutant changes the shared environment only by \(O(p)\). It can shift selection conditions substantially only after reaching a sufficient frequency, acting through local or collective amplification, or approaching an environmental-feedback instability boundary. **A denominator near zero signals increased local environmental sensitivity; it does not prove a bifurcation of the full system. At that point the complete Jacobian of the coupled fast dynamics must be analyzed.**

The metaphor of “rewriting the exam” thus becomes two experimentally distinguishable stages: **invasion fitness while rare**, and **environmental feedback and possible reversal of advantage after expansion**. They should not be collapsed into a fixed loss function or fixed optimal phenotype. Niche selection, phenotypic accommodation, and actual environmental modification must also be distinguished. [R51]

### 8.3.2 Environmental Memory Across Generations: Full Histories Versus the Quasi-Steady-State Approximation

The closed model of Eqs. (1)–(7) **never required** the environment to equilibrate before each generation ends. The equilibrium \(e^*(p)\) in §8.3.1 is only a local quasi-steady-state approximation used to assess rare-invasion effects. If the environment recovers slowly, its full trajectory \(e_n(t)\) and initial conditions across generations must be retained; the approximation must not be elevated to a requirement of the master framework.

For the environmental equation in Eq. (25), assume a generation length \(T\), with \(e_{\rm ext}\) fixed during that generation, and define \(\bar u_n(t)=\sum_g p_n(g)u_g(t)\). The integrating-factor method yields:

\[
\boxed{
 e_{n+1}(0)-e_{\rm ext}
 =e^{-\varepsilon T}\bigl[e_n(0)-e_{\rm ext}\bigr]
 +\eta\int_0^T e^{-\varepsilon(T-t)}\bar u_n(t)\,dt.
}
\]

The first term is **residual memory** of the previous environmental deviation; the second is **new environmental modification** accumulated from current organismal activity with time-dependent weighting. Equation (7) carries both continuously across generations. For a specified realized trajectory \(u_g(t)\), this integral relationship is exact, but because \(u_g\) also depends on \(e\), it is not an explicitly decoupled closed-form solution. When \(\varepsilon T\lesssim1\), prior deviations may survive for several generations. Even \(\varepsilon T\gg1\) only indicates rapid decay of *uncoupled* environmental memory; whether a quasi-steady approximation is appropriate still depends on the coupled dynamics.

**The research significance is not a prediction that oscillations must occur.** Environmental memory can introduce a time lag between invasion advantage and environmental feedback; endogenous cycles, hysteresis, or other history dependence may appear only in particular parameter regimes. Such behavior must be assessed using joint histories of \((z,e,p)\), comparing fixed-environment, quasi-steady feedback, and transgenerational-memory models. [R14][R51]

### 8.4 Minimal Operational Criteria for Observation Scales and Interactions

For a candidate noncoding element \(R\), define the following on the same observational scale \(Y\) in an ordinary environment \(E_0\) and a stressful environment \(E_1\):

\[
\mathcal I_{R\times E}
=(Y_{\mathrm{WT},E_1}-Y_{\mathrm{WT},E_0})
-(Y_{\Delta R,E_1}-Y_{\Delta R,E_0}).
\tag{8}
\]

The nonadditivity of interventions on two elements \(A,B\) may be defined as:

\[
\mathcal I_{AB}=Y_{\Delta A\Delta B}-Y_{\Delta A}-Y_{\Delta B}+Y_{\mathrm{WT}}.
\tag{9}
\]

However, \(\mathcal I\neq0\) establishes **nonadditivity only at a specified causal level and on a specified measurement scale**. Even with additive underlying input \(u_{ab}=u_0+a\alpha+b\beta\), a nonlinear readout \(Y=f(u)\) can yield \(\mathcal I_{AB}\simeq\alpha\beta f''(u_0)\). Two cases must be distinguished: nonlinearity introduced by instruments, saturation in the readout, or data processing should be calibrated against a measurement model; nonlinearity generated by regulatory, equilibrium, or developmental dynamics is itself a candidate biological mechanism and should not be removed merely to obtain additivity. Phenotype \(\phi\) and fitness \(w(\phi,e)\) may require different causal scales; the scale on which selection acts is not the only valid scale of analysis. Logarithmic, logit, and other link functions require measurement or mechanistic justification. A nonzero interaction at any single scale is insufficient to prove direct molecular binding.

---
## 9. From Conditional Operators to Dynamical Reachability: What Can Noncoding DNA “Prevent”?

### 9.1 Function Is a Conditional Intervention, Not an Isolated Label

Combine Eqs. (1)–(2) as:

\[
\dot z=\mathcal F_g(z,e).
\tag{10}
\]

Under **a shared set of state coordinates and modeling assumptions**, the formal difference associated with removing a candidate DNA element \(R\) is:

\[
\delta_R\mathcal F(z,e)
:=\mathcal F_g(z,e)-\mathcal F_{g\setminus R}(z,e).
\tag{11}
\]

This quantity cannot be read directly from single-cell snapshot data. It requires dynamical identification or intervention experiments. If the deleted sequence produces a noncoding RNA or changes the number of state variables, \(\mathcal F_g\) and \(\mathcal F_{g\setminus R}\) may not even operate on the same space, so Eq. (11) cannot be evaluated point by point. In such cases, comparisons should use projections onto common observables, input–output mappings, or the pushforward of distributions \(\mathcal O_*\mu_g\), rather than forcing an assumed difference between incompatible state vectors.

The **causal object of functional inquiry is therefore a comparative experiment specifying “sequence–background–environment–observable.”** Observable expression differences, dynamical responses, and long-term adaptive effects must be identified at their respective levels.

This creates an important **asymmetry between interventions**. If removing a gene abolishes a specified trait, that identifies a consequential causal locus in the tested background; it does not show that the gene independently produces the entire trait. Conversely, if removing another element leaves the trait mean unchanged, the result establishes only a lack of detectable effect at the chosen background and measurement scale. It does not rule out a role in establishing, buffering, or modifying the response under other conditions. A supporting role must nevertheless be demonstrated by further interventions or dynamical measurements, not simply presumed.

### 9.2 Equilibrium Location and Stability Must Not Be Treated as One Outcome

At fixed \(g,e\), a nondegenerate equilibrium \(z_g^*\) satisfies \(\mathcal F_g(z_g^*,e)=0\). The local Jacobian is:

\[
 J_g=D_z\mathcal F_g(z_g^*,e),\qquad
 \dot\xi\simeq J_g\xi.
\tag{12}
\]

If every eigenvalue has negative real part, the equilibrium is locally asymptotically stable for the smooth continuous-time system. Treating the deletion difference \(\delta_R\mathcal F\) as a small perturbation, the first-order equilibrium displacement is:

\[
 \Delta z^*:=z_{g\setminus R}^*-z_g^*
 \simeq J_g^{-1}\delta_R\mathcal F(z_g^*,e).
\tag{13}
\]

When comparing Jacobians at **the same fixed state point**, indeed \(D_z\mathcal F_{g\setminus R}=D_z\mathcal F_g-D_z\delta_R\mathcal F\). But when comparing the **new equilibria of the two models**, the curvature effect of shifting equilibrium within the original vector field must be retained:

\[
 \Delta J\simeq D_zJ_g[\Delta z^*]-D_z(\delta_R\mathcal F)(z_g^*,e).
\tag{14}
\]

Equations (13)–(14) require a common state space, sufficiently small interventions, invertibility of \(J_g\), and related assumptions. Near bifurcation, \(J_g^{-1}\) can become very large and the local linear approximation may fail.

**A testable “negative function”:** Under a prespecified normal environment and cellular background, removal of \(R\) leaves mean expression nearly unchanged but increases perturbation recovery time, dynamical autocorrelation, or the rate of transitions to abnormal states. This is far more precise than suggesting that “something unspecified may happen after deletion.”

### 9.2.1 Dynamical Function Can Be Observable Even When the Contribution to Mean Output Is Zero

To separate **mean expression, recovery capacity, and noise**, consider an Ornstein–Uhlenbeck (OU) model strictly as a mathematical illustration:

\[
 dx=-a(x-x^*)\,dt+\sqrt{2D}\,dW_t,\qquad a>0,\;D>0.
\]

At stationarity with constant \(a,D\):

\[
\mathbb E[x]=x^*,\qquad
\operatorname{Var}(x)=\frac{D}{a},\qquad
\tau_{\rm relax}=\frac1a.
\]

If retaining a candidate regulatory element raises \(a\) from \(1\) to \(4\), while \(x^*,D\) remain the same, the mean does not change at all, but recovery time and stationary variance both fall to one quarter of their previous values. **This mathematically establishes that “indistinguishable means” and “no dynamical function” are different propositions; it does not prove that a particular DNA sequence follows an OU model.**

At least three mutually nonequivalent forms of “negative/buffering function” must be distinguished:

1. **Noise buffering:** Reducing fluctuations in a specified observable while ruling out reductions in input-noise intensity itself.
2. **Recovery stability:** Returning faster to a normal state after a fixed perturbation; this need not imply a larger entire basin of attraction.
3. **Restriction of reachability of unfavorable states:** Reducing the probability of escape, abnormal transitions, or arrival at pathological states over a finite time window; this need not be equivalent to a change in Jacobian eigenvalues.

Instead of saying “the purpose of an element's existence is to prevent an event,” the appropriate wording is **“its measurable, interpretable, or selectable effect may reside mainly in lowering the risk of a particular event.”** This avoids assigning intentions to evolution. Waymack and colleagues' work on shadow enhancers and transcriptional noise provides a biological starting point, but does not justify identifying the underlying mechanism as a single recovery coefficient. [R30]

### 9.3 Basins of Attraction, Noise, and Identifiability

In a fixed environment with two experimentally supported stable states, define the normal basin of attraction:

\[
 \mathcal B_N(g,e)
 =\{z_0:\lim_{t\to\infty}z(t;z_0,g,e)=z_N^*\}.
\tag{15}
\]

Stochastic dynamics may instead be represented as:

\[
 dz=\mathcal F_g(z,e)dt+\Sigma_g(z,e)dW_t.
\tag{16}
\]

One must distinguish the **boundary of a deterministic basin of attraction** from **noise-induced escape within a finite time interval**. Changes in noise amplitude may alter transition rates even when basin geometry remains essentially unchanged.

Experimental priorities include **recovery time after known perturbations, single-cell variance, temporal autocorrelation, mean first-passage times between states, and normalized dynamical transition probabilities**. Inferring Jacobians or basins should be attempted only with time-series data, specified perturbation directions, and estimates of noise sources. Static snapshots do not uniquely identify a vector field, and increasing variance is not necessarily evidence of “critical slowing down.” Waymack et al. (2020) provide a suitable empirical starting point through their study of shadow enhancers and transcriptional noise. [R30]

### 9.4 Chromatin Architecture Versus Dynamical Topology: Positive and Negative Evidence

Lupiáñez et al. (2015) showed that disruption of certain chromatin boundaries can cause pathogenic enhancer–gene rewiring. [R19] In contrast, Ghavi-Helm et al. (2019) found that many expression changes following extensive chromosomal rearrangements in *Drosophila* were not directly predicted by altered topologically associating domains (TADs) or long-range contacts. [R31] Acute removal of CTCF by Nora et al. (2017), and removal of cohesin by Rao et al. (2017), likewise showed that pronounced structural changes need not cause transcriptional changes of comparable immediate magnitude. [R32][R33]

Consequently, **“TAD alteration” must not be equated with “inevitable gene misexpression,”** nor may the spatial organization of TADs be identified directly with the topology of basins in state space. **The hypotheses should deliberately withstand these negative cases: some boundaries impose mechanistic constraints, while others provide substitutable, buffered, or condition-dependent regulatory structures.**

### 9.5 Directed, Signed Feedback: Thomas's Rule as an Existing Mathematical Bridge

The signs of \(J_{ij}(z)\) can be used to construct a **directed, signed** interaction graph. Soulé (2003; formally published online in 2004) proved that, under specific regularity and nondegeneracy assumptions, multiple nondegenerate equilibria require a positive feedback circuit in a local interaction graph at some state. [R34]

This is a **necessary, not sufficient, condition for multistationarity**. A positive first Betti number \(\beta_1>0\) of an undirected graph indicates only the presence of a cycle, and cannot replace direction and sign information. Links between negative feedback and sustained oscillation also require additional model assumptions. Above all, Thomas's rule is an **existing mathematical result that this research can use**, not a discovery of the present manuscript.

---

## 10. Transposable Elements: Not Only “Rewiring Materials,” but Potential Influences on Variation Supply and Control Mechanisms

### 10.1 From Individual Cases to Multiple Independent Domestications

Independent capture of Syncytin in different mammalian lineages, independent domestication of tetrapod Arc and *Drosophila* dArc1, and distinct lactase-persistence regulatory variants in human populations represent three different forms of convergent evidence. They **jointly support the possibility of repurposing existing molecular capabilities or regulatory sequences**, but not the claim that every case follows the same insertion, selection, or network-rewiring mechanism. [R39][R40][R41]

A distinctive feature of certain transposable-element (TE) families is their historical ability to spread transcription-factor binding motifs, promoters, or complex regulatory modules across multiple genomic sites. Feschotte (2008), Sundaram et al. (2014), and Chuong et al. (2016) provide concrete cases and mechanistic evidence. [R20][R35][R8]

The approximately 20% TE-derived transcription-factor binding events reported by Sundaram et al. were measured in particular transcription-factor and human/mouse cell datasets. This figure **must not** be interpreted as the “fraction of functional TEs in the entire human genome.” Nor does a binding site or open chromatin by itself demonstrate an adaptive host function. The critique by de Souza et al. (2013) must inform the evidence standards used for H5. [R36]

### 10.2 “Batch Deployment” Is Not Free: Competing with the Mutational-Hazard Hypothesis

Suppose a new regulatory route can emerge through two pathways: **P: local point mutations gradually produce a motif**; **T: a TE insertion introduces an existing motif or composite regulatory module**. T must not be assumed faster in advance. A single short transcription-factor motif can sometimes arise through relatively few substitutions, while TE insertions face positional biases, host suppression, and deleterious loads.

The comparison is especially informative for composite modules requiring **multiple motifs, relative spacing, orientation, and cooperative binding conditions**. At minimum, a model must independently scan \(\mu_{\rm point}\) (point-mutation rate), \(\lambda_{\rm TE}\) (effective insertion rate), \(d_{\rm TE}\) (deleterious fraction), \(q_{\rm motif}\) (probability that a usable regulatory motif is retained after insertion), and cost \(c\). An assumption of “equal mutation costs” must not be selected simply because it favors TE insertion.

The null comparison is that, in populations with finite effective sizes, most accumulated sequences may be dominated by mutation–drift processes, with TE changes contributing no net benefit to evolvability—or causing net harm. [R29]

### 10.3 Genomic Conflict May Also Supply a Regulatory Layer for “Managing Wiring”

TE–host conflict leaves more than DNA motifs; it can also contribute to the evolution of suppressive mechanisms. KRAB zinc-finger proteins (KZFPs) and associated chromatin mechanisms suppress some TE activity, while also regulating TE-derived elements according to cell type and developmental stage. Thus chromatin state \(c\) is not merely passive context; it may carry a conditionally regulatable control structure inherited from a history of both genome defense and domestication. [R43][R44]

This must not be reduced to “all DNA methylation originated from TE defense” or “the host bears zero exploration cost.” A more accurate statement is: **Genomic conflict can change both the material available for rewiring and the mechanisms through which the host suppresses or activates it.**

### 10.3.1 Domestication as “Reconfiguration of Control Structure”: Conflict, Suppression, and Conditional Coupling

“Transfer of control rights” is a suggestive metaphor, but neither TEs nor hosts should be treated as intentional agents. If the effective action of a TE-derived element is separated into structural capability \(F_{\rm TE}\) and a gate \(q\) depending on chromatin and environment, a conceptual model is:

\[
\dot x=F_{\rm host}(x,e)+q(c,e;g)F_{\rm TE}(x,e),
\qquad q\in[0,1].
\]

Here, \(q\) is only an **illustrative effective regulatory coefficient**—not a claim that one KZFP produces an ideal, cost-free binary switch. Evolution may change both the sequence-level capabilities in \(F_{\rm TE}\) and the conditional dependence of \(q\), turning an interaction prone to interference into one limited by cell type, developmental stage, or other signals. **Domestication need not mean disappearance or inactivation of an element; it may involve rearranging the rules governing “when, where, and whom it can affect.”**

This direction has more direct empirical support. Otsuka et al. (2025) observed in their studied germ-cell system that some KZFPs suppress ERV enhancers; as cells progress into meiosis and repression is relieved, those enhancers can become active. [R50] In a 2026 *Perspective*, Davis et al. discussed evidence for context-dependent epigenetic regulatory roles of KZFPs; this synthesis is not independent new experimental proof. [R44] But this does **not** establish that Syncytin, Arc, and MER41.AIM2 each passed through the same three-stage history of “initial loss of control → complete repression → signal-dependent release.” In particular, IFN-\(\gamma\) induction through MER41 has evidence involving STAT1 regulation; it cannot be attributed to a KZFP switch without further experiments. [R8]

A testable question is whether deleting candidate KZFP-binding sites, altering KZFP expression in an isogenic background, and crossing these interventions with developmental stages and environmental stimuli can reconstruct an element's **conditional response curve**, rather than merely observing one on/off state. That is the causal burden of the “control structure” claim.

### 10.4 Reachability of Regulatory Wiring Is Not the Number of Topological Cycles

Let the effective regulatory graph be \(\mathscr G(g,e)=(V,\mathcal E(g,e))\). Mutation may cause \(\mathcal E(g,e)\to\mathcal E(g',e)\), but “one extra edge” does not guarantee “one extra function,” nor does “a new cycle” guarantee a new attractor. H5 therefore compares **the probability or first-arrival time of a new function under fixed costs and preregistered functional criteria** across point-mutation and TE-insertion mechanisms, rather than counting arbitrary changes in graph topology as success.

---

## 11. From Molecular Dynamics to Population Selection: Selection Gradients and Genetic Constraints

### 11.1 The Price Decomposition: Statistical Selection and Transmission Are Not a Training Procedure

Let \(\phi\) denote a trait tracked in parents; let \(w\) be each parent's actual contribution to offspring (not automatically normalized as relative fitness), and let \(\Delta\phi\) denote the transmission-related change weighted by that contribution. The Price equation is:

\[
 \boxed{
 \Delta\bar\phi
 =\frac{\operatorname{Cov}(w,\phi)}{\bar w}
 +\frac{\mathbb E[w\Delta\phi]}{\bar w}.
 }
 \tag{17}
\]

This is a statistical decomposition identity. It permits causal tracking of selection and transmission, but **does not mean organisms actually backpropagate errors**. The \(w_n(g)\) in Eq. (6) is an expected reproductive contribution conditional on genotype; \(w\) in Eq. (17) is a contribution at the level of individuals or parental lineages. Their definitions can be made compatible but the symbols must not be used interchangeably. [R21]

### 11.2 The Lande Equation: A Selection Gradient Subject to Genetic Constraints

For multivariate phenotypes, under additive genetic assumptions, short-term response approximations, and suitable selection models:

\[
\boxed{
\Delta\overline{\boldsymbol\phi}\simeq\mathbf G_\phi\boldsymbol\beta.
}
\tag{18}
\]

Here \(\mathbf G_\phi\) is the **additive genetic variance–covariance matrix**, not the molecular regulatory-coupling matrix \(A\) or cellular Jacobian \(J\). The vector \(\boldsymbol\beta\) is the phenotypic selection gradient. [R37][R38] It can be linked to a particular form of \(\nabla\ln\bar w\) only under appropriate assumptions concerning phenotypic distributions and fitness models; the two must not be treated as unconditionally identical.

Define a unit selection direction \(\hat b=\boldsymbol\beta/\|\boldsymbol\beta\|\). Measures of evolvability and directional alignment can be defined by:

\[
 \mathsf{Ev}(\hat b)=\hat b^T\mathbf G_\phi\hat b,
 \qquad
 \cos\theta=\frac{\boldsymbol\beta^T\mathbf G_\phi\boldsymbol\beta}{\|\boldsymbol\beta\|\,\|\mathbf G_\phi\boldsymbol\beta\|}.
 \tag{19}
\]

The former measures additive genetic variation available along a chosen direction (denoted \(\mathsf{Ev}\) to distinguish directional evolvability from the environmental state \(e(t)\)); the latter measures alignment between the direction of selection and the predicted response (when the denominator is nonzero). Hansen and Houle (2008) already established a mature framework for these measures of evolvability and constraint. **The present work does not claim to be the first to examine alignment between \(\mathbf G\) and selection. It asks, more specifically, how DNA regulatory architecture contributes to the origins of \(\mathbf G\).**

### 11.3 The Key Bridge: Connecting Cellular Dynamics to Genotype–Phenotype Mapping

For a genotype \(g\) that admits a locally continuous parameterization, a fixed environment \(e\), and a stable nondegenerate equilibrium, assume:

\[
 \mathcal F(z^*;g,e)=0,\qquad
 J=D_z\mathcal F,\qquad K=D_g\mathcal F.
\]

The implicit function theorem gives:

\[
\boxed{
\frac{\partial z^*}{\partial g}=-J^{-1}K.
}
\tag{20}
\]

For a simplified stationary phenotypic map \(\phi=\Pi(z^*,g,e)\), the chain rule yields:

\[
\boxed{
 L:=\frac{\partial\phi}{\partial g}=\Pi_g-\Pi_zJ^{-1}K.
}
\tag{21}
\]

The term \(\Pi_g\) represents local direct effects. The term \(-\Pi_zJ^{-1}K\) describes indirect effects transmitted through internal dynamical networks. This is a rigorously derivable **local model result**, not a formula applicable without modification to every gene network, especially discrete deletions, bifurcation neighborhoods, nonequilibrium periodic orbits, or models with different state dimensions.

For a covariance matrix \(M_g\) of mutational parameters, a local linear pushforward yields:

\[
 M_\phi\simeq LM_gL^T.
\tag{22}
\]

With additional corresponding approximation assumptions, the additive component of genetic variance already present in a population gives:

\[
\mathbf G_\phi\simeq L C_g^{(A)}L^T.
\tag{23}
\]

Here \(M_\phi\) is the covariance of phenotypic effects induced by the **supply of new mutations**, whereas \(\mathbf G_\phi\) describes **standing additive genetic variation in a population**. These matrices must never be conflated. Nor is \(C_g^{(A)}\) a constant determined by DNA sequences alone: it depends on population history, linkage, selection, drift, and other factors.

These four equations form the core mathematical bridge:

> **Genetic intervention → dynamical sensitivity → phenotypic-effect mapping → genetic variation and directions of selection response.**

### 11.3.1 How a Dynamical Inverse Operator Can Impart Phenotypic Directionality to Undirected Genetic Perturbations

Equations (20)–(23) support a more specific local deduction: **even if the covariance of new mutations is isotropic in genetic-parameter space, their phenotypic effects need not be isotropic.** In explicitly chosen local genetic coordinates with comparable scales, set \(M_g=\sigma_\mu^2 I\). Then:

\[
M_\phi\simeq\sigma_\mu^2LL^T.
\]

With the singular value decomposition \(L=U\Sigma V^T\):

\[
M_\phi\simeq\sigma_\mu^2U\Sigma^2U^T.
\]

Thus the principal directions and relative magnitudes of phenotypic variation are determined by the left singular vectors and singular values of \(L\). As a **purely illustrative** two-dimensional example, let \(J=\operatorname{diag}(-10,-0.2)\), \(K=I\), \(\Pi_z=I\), and \(\Pi_g=0\). Then:

\[
L=-J^{-1}=\operatorname{diag}(0.1,5),\qquad
M_g=I\;\Longrightarrow\;
M_\phi=\operatorname{diag}(0.01,25).
\]

Equal mutational supply in two underlying directions can generate phenotypic variances differing by several orders of magnitude after passing through equilibrium sensitivity. This is a form of **channeling/filtering of variation effects**: some perturbation directions are attenuated and others amplified. It does not mean that cells literally compute matrix inverses, perform “automatic differentiation,” or secretly implement backpropagation. Related attempts to derive evolutionary variability from developmental and regulatory dynamics exist in the evo-devo literature; any incremental contribution of this work must be identified through specific molecular-regulatory maps and testable conditions. [R52]

Four boundaries apply. (i) \(g\) must admit comparable locally smooth parameterization; sequence insertions and large deletions may not. (ii) \(M_g=\sigma_\mu^2I\) is an **illustrative assumption depending on coordinate scaling**, not a claim that natural mutations are uniformly distributed. (iii) For non-normal \(J\), sensitivity cannot be judged from eigenvalues alone; singular values of \(J^{-1}K\) or \(L\) must also be examined. (iv) Local linear pushforward can fail near bifurcation. Most importantly, **directional supplies of variation need not align with directions favored by selection.**

### 11.3.2 Critical Slowing Down and Amplified Genetic Sensitivity: One Conditional Shared Mechanism

The **recovery capacity** in Chapter 9 and the **channeling of variation** here are not necessarily equivalent, but Eqs. (20)–(23) provide a traceable point of intersection. If a progressively slower mode emerges near a stable equilibrium and both the genetic intervention \(K\) and phenotypic readout \(\Pi_z\) project onto that mode, genetic effects on the phenotype may be amplified. Consider a one-dimensional saddle-node normal form as a minimal example:

\[
\dot x=\mu+\alpha g-x^2,\qquad \phi=x^*,\qquad \mu>0.
\]

On the stable branch at \(g=0\), \(x^*=\sqrt\mu\), \(J=-2\sqrt\mu\), and \(K=\alpha\), hence:

\[
\boxed{
\tau=\frac{1}{2\sqrt\mu},\qquad
L=-J^{-1}K=\alpha\tau,\qquad
M_\phi\simeq \alpha^2\tau^2 M_g.
}
\]

As \(\mu\to0^+\), recovery time \(\tau\) grows, together with local genetic-effect sensitivity. This is a **candidate analytical link between critical slowing down and amplification of variation effects**, not a conclusion that realized variation increases without bound. It is valid only locally, with a stable nondegenerate equilibrium and genetic perturbations satisfying \(|\alpha\,\delta g|\ll\mu\). At or beyond bifurcation, nonlinear trajectories and potential state transitions must be examined directly.

The fixed-environment cubic model of Eqs. (25)–(26) also has saddle-node boundaries and can be used for numerical comparison, but **a critical condition at fixed \(e\) is not a bifurcation theorem for the full coupled system \((u,e,p)\)**. In multiple dimensions, the smallest-magnitude eigenvalue or a large \(\lVert J^{-1}\rVert\) alone does not show that \(L\) must increase in a specified phenotypic direction. The actual projection \(\Pi_zJ^{-1}K\) must be examined, with singular-value and transient effects retained for non-normal matrices.

A further **model-specific assumption** separates a candidate anchor parameter \(g_a\) from a supporting parameter \(g_b\), with the latter acting only through a distance-to-criticality control \(\mu(g_b)\). The normal form then becomes \(\dot x=\mu(g_b)+\alpha g_a-x^2\). On the stable branch with \(g_a=0\) and \(\mu>0\), writing \(M_{g_a}\) for the new-mutational variance along the \(g_a\) direction alone gives

\[
\frac{\partial\phi}{\partial g_a}=\alpha\tau,\qquad
M_{\phi,a}\simeq\alpha^2\tau^2M_{g_a},\qquad
\frac{\partial^2\phi}{\partial g_a\,\partial g_b}
=-2\alpha\mu'(g_b)\tau^3,\qquad
\frac{\partial\phi}{\partial g_b}=\mu'(g_b)\tau.
\]

The first three quantities exhibit ideal exponents of 1, 2, and 3 against \(\tau\) **only if** \(\alpha\), \(\mu'(g_b)\), and the relevant mutational supply remain approximately fixed during the sweep, and local perturbations satisfy \(|\alpha\,\delta g_a|\ll\mu\) and \(|\mu'(g_b)\delta g_b|\ll\mu\). When mutations affect both parameters, the full \(LM_gL^T\) must be used rather than the single-parameter term. Importantly, the supporting parameter also has the main effect \(\mu'\tau\), which may become large: a universally small main effect is not implied by this model. These powers are **falsifiable conditional predictions of one local normal form**, not demonstrated mechanisms of shadow enhancers or Hsp90. Disagreement with the exponents would primarily challenge this normal form and its parameter assumptions, not every possible supporting role. [R42][R52][R53]

For standing cryptic variation, the additive genetic covariance \(C_g^{(A)}\) in Eq. (23) must be distinguished from the new-mutational supply \(M_g\) in Eq. (22). The mechanisms of Hsp90 and shadow enhancers require independent tests with prespecified perturbations, noise estimates, and phenotypic readouts; this normal form alone cannot establish a saddle-node mechanism in those systems.

This example also clarifies §8.4: the biological phenotype scale \(\phi=\sqrt{\mu(g_b)+\alpha g_a}\) has a mixed effect, while \(\phi^2=\mu(g_b)+\alpha g_a\) is additive. The difference arises from equilibrium dynamics rather than instrumental saturation. Biological nonlinearity should not be dismissed merely because a transformed scale is additive.

### 11.3.3 Salient Causal Anchors and Supporting Roles: Background-Dependent Experimental Distinctions

The provisional term **phenotypic causal anchor** refers to an intervention-defined role, not to a dynamical **fixed point** (a state satisfying \(\mathcal F(z^*)=0\)). It serves as an analytical label for an element whose intervention produces a large, reproducible difference in a prespecified trait, environment, and genetic background. A **supporting or architectural role**, by contrast, describes an element whose effects are primarily manifested through regulatory context, the effects of other elements, recovery dynamics, or responses to stress rather than through the chosen baseline trait mean. These are **conditional causal roles, not permanent identities**; they do not coincide with the distinction between coding and noncoding DNA.

For two experimentally manipulable elements \(a,b\), fix an environment \(e\) and let \(\phi_{ab}(e)\) denote the same phenotypic readout under each retention/deletion combination (\(1\) = retained; \(0\) = removed). The finite-difference interaction corresponding to Eq. (9) is:

\[
\mathcal I_{ab}(e)
=\phi_{11}(e)-\phi_{10}(e)-\phi_{01}(e)+\phi_{00}(e).
\]

For a prespecified trait, background, and readout scale, the main effect of a single intervention and its combined-intervention or environment interaction can be used as two **observational axes**. “Large” and “small” require preregistered \(\epsilon_Y,\delta_Y\) and adequate statistical power, following the logic of H1; no universal thresholds are implied.

| | Small interaction | Large interaction |
|---|---|---|
| **Large main effect** | Candidate salient causal anchor | Anchor with condition-dependent effects |
| **Small main effect** | No effect identified under tested conditions | Candidate supporting/regulatory effect |

This table is not a comprehensive genomic taxonomy. The lower-left cell does not establish near neutrality, and the lower-right cell does not establish direct molecular coupling. An element can move between cells as conditions, traits, or scales change. Here \(a,b\) label intervention targets, distinct from kinetic parameters in Eq. (25). **If both observational axes are defined only by steady-state means**, an element that changes recovery speed, fluctuations, or switching risk without shifting the mean may still fall in the lower-left cell. Identifying such dynamical support requires the recovery-time, noise, and transition measurements in §§9.2.1 and 9.3; the mean-based 2-by-2 table is not a final verdict.

If removing \(b\) alone has little effect at baseline, but altering \(a\) or the environment reveals a reproducible difference, this supports a **context-dependent causal effect**. The genotype–environment interaction in Eq. (8), the combined intervention in Eq. (9), and the recovery or transition measures of Chapter 9 provide complementary tests. If \(g_a,g_b\) also admit a locally continuous parameterization and the mapping is sufficiently smooth, \(\partial_{g_b}L_{\cdot a}=\partial^2\phi/(\partial g_b\partial g_a)\) describes how one parameter changes the local phenotypic effect of another. But **a finite knockout is not interchangeable with a first or mixed derivative**, and a nonzero phenotypic interaction does not by itself establish direct molecular binding.

Supporting effects need not operate solely by changing \(J\) or \(K\): they may alter \(\Pi_g,\Pi_z\), noise, basin geometry, or unmeasured traits. Thus \(\mathcal I_{ab}=0\) does not exclude support in other contexts. Equally, a failure to detect an intervention effect **does not provide positive evidence that every apparently inactive DNA segment has a hidden architectural function**. An element shared across several functions need not have a small effect on each trait. Genetic background, perturbations, measurement scale, and the proposed mechanism should be specified in advance, and negative findings must constrain the scope of the claim.

This distinction has points of contact with the *core/peripheral gene* model of omnigenic complex traits and with philosophical analyses of difference-making, causal stability, and specificity. However, **a phenotypic causal anchor is not synonymous with an omnigenic core gene**, nor is a supporting effect equivalent to a peripheral gene or to all noncoding DNA. These are analytical terms for organizing falsifiable interventions, not a new genomic taxonomy. [R54][R55][R56]

### 11.4 Two Different Levels of “Modularity”

Modularity in cellular dynamics may appear as an approximately block-sparse Jacobian. But the form most directly relevant to assigning evolutionary effects to genetic changes is **modularity in the genetic-perturbation-to-phenotype map**: whether \(L\) in Eq. (21) has limited cross-module effects and low pleiotropy.

Even if \(J\) is nearly block diagonal, broad nonzero effects of \(K\) across modules can still make \(-J^{-1}K\) widespread. Conversely, a denser \(J\) may generate localized genetic-effect mappings through cancellation or regulatory insulation. TADs, block structure in \(J\), and low pleiotropy in \(L\) must not be identified directly with one another. [R45][R46]

**The distinction between channeling and direction favored by selection.** For a unit selection direction \(\hat b\), \(\mathcal A_\mu(\hat b)=\hat b^TM_\phi\hat b\) measures the supply of new mutational-effect variance in that direction; it can be compared with \(\mathsf{Ev}(\hat b)=\hat b^T\mathbf G_\phi\hat b\) in Eq. (19). They represent, respectively, **directions supplied by new mutations** and **directions of available population response**. One must not treat \(M_\phi\) as identical to \(\mathbf G_\phi\). If directions amplified by these matrices do not align with \(\boldsymbol\beta\), additional variation may even increase the deleterious load. **Channeling of variation is a geometric consequence; advantageous channeling is a distinct evolutionary proposition that must be evaluated using a fitness model.**

### 11.5 Plasticity, Neutral Networks, and the Conditional Nature of the “Selection Landscape”

Phenotypic plasticity can alter an individual's expression and reproductive success during its lifetime, but it may also mask differences among genotypes and slow transgenerational evolution. Hinton and Nowlan (1987) showed that learning can change evolutionary efficiency in a particular sharp-threshold search problem; Ancel (2000) and Paenke, Sendhoff, and Kawecki (2007) emphasized that acceleration **depends on fitness landscape, costs, initial conditions, and learning mechanism**. [R25][R47][R48]

A **neutral network** consists of different genotypes yielding similar phenotypes or fitness in the current environment, possibly with distinct neighborhoods of future mutations. Such a network can preserve currently unexpressed historical variation, but not all neutral variants enhance evolvability. Nor does “an expanded cellular basin of attraction” directly imply “a larger neutral network in genotype space.” That link would require separate derivation and testing through Eqs. (20)–(23). [R22][R23][R42]

### 11.6 Population-Genetic Orders of Magnitude Also Constrain Conditional Functions

Suppose \(R\) confers a benefit \(s_R>0\) only in a stress environment occurring with frequency \(\pi_E\), and selection is absent otherwise. Under a weak-effect approximation:

\[
 s_{\rm eff}\simeq\pi_Es_R,
 \qquad 2N_e|s_{\rm eff}|\sim 1
 \quad\text{marks the order-of-magnitude region where drift and selection compete.}
 \tag{24}
\]

With a maintenance cost \(c\) under ordinary conditions, a rough approximation becomes \(s_{\rm eff}\simeq\pi_Es_R-(1-\pi_E)c\). This is not a hard persistence threshold; rare but temporally clustered environments, frequency-dependent selection, and linkage require more specific models. **The idea that sequences are useful only under extremely rare conditions cannot be extended without limit to explain most noncoding DNA.**

---

## 12. Identifiability and Causal Evidence: What Can Experiments Actually Measure?

We propose the following sequence for converting “strong claims” into experimental responsibilities:

1. **Identify candidate elements:** Use sequence, epigenetic markers, transcription-factor binding, transcription, and genotype data. At this stage the elements remain candidates, not established functional components.
2. **Construct interventions in isogenic backgrounds:** CRISPRi, CRISPRa, precise motif substitutions, and small deletions; avoid large deletions that confound several interactions.
3. **Cross environments with developmental windows:** Ordinary versus stressful conditions, early versus late stages; prespecify response curves and intervals.
4. **Measure molecules and dynamics:** Mean expression, noise, autocorrelation, recovery time, single-cell time courses, switching rates, and downstream physiology.
5. **Control measurement scales:** For Eqs. (8)–(9), compare raw scales, logarithmic transforms, or justified link functions according to the measurement or mechanistic question; calibrate apparent nonadditivity caused by instrument saturation or measurement procedures while retaining and testing nonlinearities arising from biological regulation and dynamics.
6. **Investigate mechanisms and perform rescue:** Restore sites or introduce specific transcription factors or downstream products, distinguishing direct regulation, shared upstream factors, and indirect compensation.
7. **Test across generations:** Estimate genetic variance, responses to selection, environmental feedback, and reproductive contributions in experimental evolution or natural populations.

| Level of claim | Typical observables | What cannot be inferred directly |
|---|---|---|
| Biochemical activity | Transcription, binding, epigenetic marks | Necessarily adaptive function |
| Cellular causal effect | Expression/dynamical differences after intervention | Selective reason for transgenerational persistence |
| Dynamical robustness | Recovery time, transition rates, temporal autocorrelation | Unique identification of the full vector field |
| Organismal performance | Growth, survival under stress, functional performance | Adaptive benefits across every population and environment |
| Population selection | Genetic frequencies, reproductive contributions, \(\mathbf G\) | Direct molecular backpropagation |

When distinguishing a **salient causal anchor** from a **supporting role**, prespecify the focal trait, genetic background, and baseline/stress conditions, then compare single and combined interventions. Neither one negative knockout nor one phenotypic interaction suffices to demonstrate an entire supporting architecture or a direct molecular connection. Reproducing existing observations establishes compatibility with data within the tested domain, not identification of underlying interactions; distinguishing candidate mechanisms requires experiments in which they predict different responses to new environments, targeted perturbations, or time-dependent measurements.

---
## 13. Research Program: H1–H6 and Candidate Cross-Scale Predictions

This manuscript does not accept the proposition that “results in any direction count as support.” Every hypothesis requires an explicit test setting, a predicted direction, and failure conditions. Where multiple directions are possible, the relevant parameter regions and predictions must be **specified and preregistered before testing**, rather than revised after the outcome is known.

### H1: Condition-Dependent Causal Regulatory Effects and Maintenance by Selection

**Proposition.** Within prespecified cells, environments, and stimulus ranges, intervention on a candidate enhancer or TE-derived element \(R\) should alter the slope or activation threshold of a target gene's response, even if the ordinary baseline is nearly identical.

**Directional criterion.** For candidate elements whose mean difference under \(E_0\) is below preregistered tolerance \(\epsilon_Y\), require \(|\mathcal I_{R\times E}|>\delta_Y\) under \(E_1\), with sequence rescue shifting the effect back toward the wild type (WT). **Falsification:** No reproducible interaction in adequately powered, matched-background experiments, or apparent effects arising solely from measurement saturation. A separate claim of maintenance by selection must also be checked against the drift–selection scale in Eq. (24); cellular effects alone do not establish evolutionary function.

### H2: Shadow-Enhancer Noise Buffering at Matched Means

**Proposition.** Where two partially independent regulatory channels can compensate for one another, overall mean output has been experimentally matched, and input fluctuations follow a specified distribution, cells retaining both channels should exhibit lower output variance and functional failure rates in response to target-transcription-factor input noise than cells retaining only one.

**Directional criterion.** Preregister \(V_{\mathrm{two}}/V_{\mathrm{single}}<1\) and developmental failure-rate differences under stress as primary outcomes. Strongly correlated effective noise across both channels should theoretically diminish the buffering advantage. **Falsification:** No buffering despite satisfaction of the specified independence, strength, and mean-matching conditions. This is a conditional prediction, not a universal claim about all shadow enhancers. [R30]

### H3: Frequency-Dependent Evolutionary Deflection Through Shared Environmental Feedback

**Proposition.** In an experimental system where two genotypes produce different environmentally modifying outputs, permitting shared feedback \(\eta\ne0\) should generate a quantifiable difference in rare-genotype invasion fitness relative to the fixed-environment prediction \(\eta=0\).

**Directional criterion.** Within a prespecified positive-feedback parameter region, environmental trajectories and genotype frequencies should exhibit reproducible reciprocal dependence, and the closed model should predict frequencies across generations with lower out-of-sample error than the fixed-environment model. **Falsification:** After initial frequencies and external disturbances are controlled, adding feedback parameters does not improve predictions, or the predicted direction of frequency dependence fails to appear.

### H4: The “Negative Function” of Noncoding Regulatory Elements

**Proposition.** For a set of elements with candidate shadow-enhancer or boundary properties, after WT and intervention-group baseline means have been matched, removing prespecified candidate buffering elements should **lengthen recovery time** after the same perturbation, or **increase abnormal-state transition rates** within a specified time window.

**Directional criterion.** Require \(\tau_{\Delta R}>\tau_{\mathrm{WT}}\) or \(k_{\Delta R}>k_{\mathrm{WT}}\), according to the prespecified primary endpoint under perturbation. Mean shifts may be secondary outcomes, but cannot substitute for a failed dynamical prediction. **Falsification:** In sufficiently powered experiments with defined perturbations, only a mean shift is observed and the preregistered dynamical-stability difference is absent. A change in basin of attraction is a candidate mechanism, not something established by one proxy measurement.

### H5: Boundaries of the Rewiring Advantage of Composite TE Modules

**Proposition.** For a target regulatory task requiring at least two binding motifs and a specified spacing relation, TE insertion carrying a composite module should achieve a shorter **first-arrival time to successful function** than independently accumulating point mutations within a predefined parameter region for effective insertion rates, deleterious fractions, and host suppression. No universal advantage is predicted for simple tasks requiring a single short motif.

**Directional criterion.** Test \(T_{\rm TE}<T_{\rm point}\) only within preregistered complexity and parameter regions, scanning \(\lambda_{\rm TE},d_{\rm TE},\mu_{\rm point},c\). **Falsification:** The TE pathway fails to shorten success time under matched effective population sizes and functional criteria in that region, or any apparent advantage arises chiefly from insertion-site preferences rather than modularity. [R35][R36]

### H6: The Conditionally Predictable Direction of Plasticity's Effect on Evolutionary Speed

**Proposition.** In models with a prespecified sharp-threshold fitness landscape, moderate costs, adequate genetic variation, and plasticity capable of exploring favorable phenotypes, plastic populations should reach a specified genetic-adaptation threshold more quickly than zero-plasticity controls. In a smooth single-peaked landscape, or where plasticity masks genetic differences substantially or incurs high costs, slowing is predicted instead.

**Directional criterion.** Use generations to threshold \(T_{50}\) or improvement over a fixed window as primary endpoints. **Define parameter regions and directional predictions before simulation or experiment.** **Falsification:** Results systematically point in the opposite direction within the preregistered acceleration/deceleration regions. All contrary outcomes must not be reinterpreted after the fact as “another tradeoff” while still claiming support for H6. [R25][R47][R48]

### 13.1 Additional Candidate Cross-Scale Prediction: Dynamical Buffering and Cryptic Genetic Variation

The intuition that “a wider basin of attraction implies a larger neutral network” is **not treated as a general theorem**. Instead, formulate a prediction that can fail: if a regulatory element significantly enhances recovery of a particular cellular state at matched baseline means, and new mutations affect phenotype mainly through that dynamical channel, then the genetic background retaining the element should exhibit lower variance in phenotypic mutation effects over a prespecified neighborhood of small mutations. More cryptic variation might then be revealed by removing the buffering element or applying stress.

But if genetic perturbations primarily act through another pathway—so that \(K\) and \(\Pi_z\) in Eq. (21) do not project through the relevant channel—dynamical robustness and mutational robustness may decouple. **Such decoupling should not be forced into an interpretation of support.** Experiments should jointly measure \(\tau\), mutational-effect covariance \(M_\phi\), diversity in the genotype neighborhood, and phenotypic differences under environmental exposures. [R42]

### 13.2 Two Minimal Models: A Core Closed Model and an Independent TE Comparison Model

**Core closed model (combining the original Models A and C).** Consider two genotypes \(g\in\{0,1\}\), each with an effective bistable cellular state \(u_g\); a shared environment \(e\); and transgenerational genotype frequencies \(p_n(g)\). Within a generation:

\[
\boxed{
\begin{aligned}
\dot u_g &= \lambda_g u_g(1-u_g^2)+\kappa_g e,\quad \lambda_g>0,\\
y_g &= u_g,\\
\dot e&=\varepsilon(e_{\rm ext}-e)+\eta\sum_g p_n(g)y_g,\\
w_n(g)&=\exp\!\left\{\frac1T\int_0^T
\bigl[r_0-q(u_g-u_{\rm opt}(e))^2-\chi_g\bigr]dt\right\}.
\end{aligned}}
\tag{25}
\]

Combining this with the transmission kernel \(Q_n\) and frequency update in Eq. (6), and the environmental carryover in Eq. (7), produces a complete model for within-generation \((u,e)\) dynamics and between-generation updates of \(p_n\). **“Fast–slow” separation is a parameter condition to be checked, not an a priori property guaranteed by this model**: \(e\) may retain intergenerational memory, while recovery of \(u\) may also slow near criticality. Here \(e_{\rm ext}\) is the external environmental background, \(\eta\) feedback strength, \(\kappa_g\) environmental sensitivity, and \(\chi_g\) a phenotypic cost. Noise \(\sigma_gdW\) and more realistic output functions can be added when needed. This is a **deliberately simplified theoretical testbed**, not a direct empirical fit to a gene system.

The model has a useful analytical property: for \(e=0\), \(u_g=\pm1\) are two stable states independently of \(\lambda_g\), while their recovery eigenvalues are \(-2\lambda_g\). Local recovery time can therefore change even while equilibrium locations remain fixed. With a sufficiently strong environmental term, saddle-node-type critical changes can occur; the necessary parameter range for three equilibria is:

\[
 |\kappa_g e|<\frac{2\lambda_g}{3\sqrt3}.
 \tag{26}
\]

The model thus tests H4—“approximately equal means but different recovery times”—while examining how \(\eta\) endogenously changes the environment and thereby affects \(w_n\) and genotype frequencies. If \(e\) varies continuously or noise is present, fixed-\(e\) bistability results must be reexamined rather than treated as a global theorem for the complete fast–slow system.

**Independent TE comparison model (original Model B).** Specify one transcription factor, three target genes, and a preregistered composite regulatory module. Compare point mutation, TE insertion, and a no-function null mechanism on time to first achievement of function, deleterious burden, persistence rate, and phenotypic variation. Use parameter scans rather than an assumption of “equal mutation costs.” This model addresses H5 and must not be substituted for the core closed model of ecological feedback and population updates.

### 13.3 Joint Testing of Three Core Propositions: From Mechanistic Understanding to Directional Predictions

Rather than introduce permanent hypothesis numbers overlapping with H1–H6, we propose three **cross-chapter predictions**, placing mathematics, experimental design, and counterexamples in a single test table:

| Joint prediction | Comparisons and primary observables | What would count as failure? |
|---|---|---|
| **P1: Dynamical buffering rather than mean-output function** (H2/H4) | Match baseline means and input-noise levels; specify perturbation directions; assess \(\tau\), output variance, and abnormal transition rates | Only the mean changes after removal, or preregistered buffering differences disappear after controlling noise inputs |
| **P2: Channeling of variation and directional alignment** (cross-scale interface of H4/H6) | Estimate \(J,K,L\) and mutational-effect covariance in the same genetic background; test agreement of principal singular directions with \(M_\phi\), then compare with an independently estimated selection direction; near criticality, also compare recovery times and direction-specific sensitivities | Observed variation directions systematically disagree with \(LM_gL^T\) within the model's valid local regime; or an alleged critical-slowing mechanism shows no predicted direction-specific covariation; or claimed accelerated adaptation lacks alignment with selection or fitness gain |
| **P3: Separating invasion while rare from environmental feedback after expansion** (H3) | Estimate rare invasion, subsequent \(e(t)\), and frequency-dependent selection separately; compare fixed-environment, quasi-steady feedback, and the transgenerational-memory integral model of §8.3.2 | Keeping environmental history provides no predictive improvement in the prespecified memory regime, or predicted lags/reversals do not appear; absence of oscillations alone does not falsify all environmental feedback |

**Timescale and criticality scans for the joint test:** Add just two scanning dimensions to the shared testbed in Eq. (25): environmental-memory scale \(\varepsilon T\) and a control parameter measuring distance from a local critical point. Compare residual environmental state \(e_n\) across generations, recovery from specified perturbations, genetic-effect mappings, and subsequent invasion fitness. **Mismatches between the two timescales and their interaction must be diagnosed in the fully coupled model. Cycles and release of cryptic variation should not be assumed in advance.**

Any additional test of the ideal 1/2/3 exponents in §11.3.2 must first establish the relevant normal form, coupling projections, local genetic perturbation regime, and approximately fixed coefficients. Outside those assumptions, departures from the slopes do not generally falsify P2 or the concept of supporting effects.

Experiments and simulations alike must prespecify identifiability, timescales, and measurement scales. In particular, full \(J,K\) may not be jointly identifiable in a real biological system for P2. If only observable phenotypic-variation covariance can be obtained, the claim should be limited to **“consistent with a pushforward mechanism,”** not unique reconstruction of molecular dynamics. **Each of the three predictions can independently succeed or fail; together they do not constitute an automatically valid cross-scale theorem.**

---

## 14. The Common Research Object: Three Forms of Reachability and the Limits of Tensorial Interaction Descriptions

The deepest unifying perspective here is **reachability**, but the three forms of reachability concern different spaces, metrics, and observations; they are not one common “invariant.”

| Level | Objects in the relevant space | Operational meaning of reachability | Main bridging equations |
|---|---|---|---|
| Cellular/developmental | Trajectories, equilibria, and basins of \(z\) | Which states can be reached within specified perturbations and time windows | Eqs. (10)–(16) |
| Regulatory rewiring | Genotype \(g\) and effective wiring graph \(\mathscr G\) | Which functional wiring configurations can be generated under specified mutation mechanisms and costs | Eqs. (20)–(23); H5 |
| Population/ecological | Joint histories of \(p_n\) and \(e(t)\) | Which distributions can be reached under transmission, selection, and shared environmental dynamics | Eqs. (4)–(7), (17)–(19) |

These levels are not related by a simple spatial isomorphism. They are connected through **conditional mappings and pushforwards**. Equations (20)–(23) remain the most important mathematical bridge in the current framework. Any future rigorous use of tensor language must specify basis transformations, tensor types, and transformation laws; multiple indices on \(A_{ij},B_{ijk}\) do not by themselves establish a geometric tensor theory.

### 14.1 Many-to-One Mappings and Local Unobservability: Function Is Not a Single Projection

For a purely mathematical abstract mapping chain, let \(\mathcal X_0\xrightarrow{\mathcal T_1}\mathcal X_1\xrightarrow{\mathcal T_2}\mathcal X_2\) denote underlying structure, intermediate dynamical description, and higher-level observations. If the maps are sufficiently smooth:

\[
D(\mathcal T_2\circ\mathcal T_1)_x
=D\mathcal T_2|_{\mathcal T_1(x)}\,D\mathcal T_1|_x,
\qquad
\ker D\mathcal T_1|_x
\subseteq\ker D(\mathcal T_2\circ\mathcal T_1)_x.
\]

An underlying variant may therefore remain invisible at a **specified observational scale, state, and first-order approximation**, yet appear under other stimuli, observation windows, observation functions, or higher-order nonlinearities. Even if two genotypes share the same mean \(\Pi(g)\), their vector fields, recovery times, noise, and neighborhoods of future mutations need not coincide.

This is a more precise vocabulary than “junk DNA is actually a hidden layer”: **local unobservability does not imply complete absence of an effect, but local unobservability alone also does not establish necessary function.** Experiments must specify maps, perturbations, and observables. In particular, “negative function” may be evident when mean projections remain unchanged but temporal correlations or risk-related projections differ. **A conspicuous knockout effect can identify an important causal locus without revealing all the conditions that generate the trait.** Section 11.3.3 relates this asymmetry to combined interventions and local sensitivity.

More generally, **reproducing an observed outcome does not identify the underlying interactions that generated it**. Let candidate dynamics \(\mathcal F_1,\mathcal F_2\) induce input–output maps \(\mathcal M_1,\mathcal M_2\). Even if \(\mathcal M_1(X)=\mathcal M_2(X)\) for every tested condition \(X\in\mathcal D_{\rm obs}\), this shows equivalence **within the specified observational domain**, not equality of the vector fields or of their material molecular mechanisms. Likewise, \(AB=(AS^{-1})(SB)\) for invertible \(S\) illustrates reversible reparameterization freedom in an internal factorization of one linear map; **different factor representations are not, by themselves, different physical mechanisms**. Representational nonuniqueness, mechanistic nonidentifiability under observation, and material causal relations supported by independent interventions must therefore be distinguished. Tensorial or matrix descriptions can express interactions, but successful fitting does not automatically establish that their components are the actual operative units in nature.

Conversely, one must not claim that every cross-level mapping reduces state-space dimension. The transition from genomes to developing organisms may generate enormous numbers of dynamical degrees of freedom. Many-to-one relations concern the **limited ability of a particular observation map to discriminate among underlying mechanisms**, not a universal theorem that the cosmos progressively loses dimensions across levels.

### 14.2 “Constraint–Channeling–Feedback” Are Three Different Operations, Not Three Synonyms

1. **Constraining change:** Robustness or control mechanisms reduce deviations, fluctuations, or escape probabilities under specified perturbations (Chapter 9).
2. **Selectively transmitting change:** \(L=\Pi_g-\Pi_zJ^{-1}K\) determines how local genetic perturbations project onto phenotype; it can amplify, rotate, or attenuate particular directions without guaranteeing adaptation (Chapter 11).
3. **Changing the conditions of future change:** Organismal outputs alter the shared environment, making subsequent reproductive success and invasion conditions functions of population composition and history (Chapter 8).

These are not new fundamental forces or common conserved quantities, but separately testable mechanisms that can be connected causally within particular models. Furthermore, **reachability depends not only on which states are permitted but also on recovery/transition times and how long environmental histories persist**; §§8.3.2 and 11.3.2 give minimal examples of these temporal effects. The key question is: **When is an underlying regulatory variant masked by higher-level observations; when is it revealed through environmental stimulation or dynamical criticality; and can it alter selection at the population level?**

What can be borrowed from other complex-system studies is an **analytical distinction among underlying conditions, interaction rules, dynamic states, observable functions, and updates across timescales**, not a one-to-one mapping of components across systems. Similar mathematical forms, graph cycles, or matrix eigenvalues alone do not establish biological multistability, adaptation, or cross-disciplinary isomorphism. Biological conclusions still require explicit models, interventions, and observations.

A stronger, testable principle is: **Studying biological evolution requires more than listing which states actually occurred; it also requires investigating which states and functions could have occurred, but did not, under specified interaction rules and environmental feedback.**

---

## 15. Conclusion: Evolution Does Not Merely Filter Products; It Continually Changes Its Own Possible Paths

The starting question is whether seemingly useless DNA may have regulatory effects that ordinary baseline phenotypic measurements fail to detect. Existing molecular evidence shows that noncoding regulatory sequences can alter conditions of expression, shadow enhancers can contribute robustness under specified perturbations, and viral or transposon-derived sequences can be repurposed. Such examples do **not** establish that most noncoding DNA has an essential hidden function. Mutational hazard, drift, near-neutral remnants, and disagreements over the definition of function remain indispensable competing explanations.

The more precise causal question concerns the asymmetry between observable intervention effects and complete functional explanations. An element can be a salient **phenotypic causal anchor** for a specified trait without supplying every condition needed to produce it; another element's weak baseline effect does not establish a complete absence of function. These are conditional observational roles, depending on trait, background, perturbation, and scale—not a new genomic dichotomy. Claims about supporting effects must be tested through prespecified individual and combined interventions, environment interactions, and dynamical measurements, with negative evidence allowed to limit the hypothesis.

The framework connects four levels: cellular and chromatin dynamics, organismal effects on the environment, reproductive success computed from within-generation histories, and population updating through a transmission kernel. The Price equation gives a statistical decomposition of selection and transmission; the Lande equation describes selection response constrained by additive genetic covariance under its assumptions; and local sensitivity \(-J^{-1}K\), together with phenotypic map \(L\), provides a testable link among genetic perturbations, dynamics, and phenotypic effects. These results do not mean that biological systems compute matrix inverses, backpropagate errors, or follow a predetermined optimization algorithm.

Three complementary processes organize the inquiry: **dynamical buffering constrains certain unfavorable transitions; internal regulatory dynamics channel the phenotypic effects of genetic variation; and organism–environment feedback can alter subsequent selection conditions**. Environmental memory introduces historical dependence, while sensitivity near criticality provides examples of conditional timescale amplification; neither guarantees cycles, release of cryptic variation, or universal scaling. Observed nonadditivity also requires distinguishing biological dynamical mechanisms from nonlinearities introduced by measurement. Interactions at one scale cannot substitute for evidence of direct molecular mechanisms.

> **Through genetic variation and selection, evolution historically reorganizes the interaction structures that shape its subsequent evolution. These structures may influence not only the appearance of present functions but also their robustness, the expression of genetic effects, and the range of functions reachable by later generations under specified conditions.**

This remains a research program that must withstand counterexamples, not a universal law replacing existing evolutionary theory. The next step is to test identifiable dynamical quantities, variation covariances, and population–environment histories using the closed testbed in Eq. (25) and the directional criteria of H1–H6 and P1–P3. The manuscript will contribute beyond conceptual reframing only if the joint model delivers reproducible predictions beyond existing explanations and its claims are narrowed or rejected when tests fail.

---

## Appendix A: Distinctions Among Important Concepts

| Concept | Key distinction or definition |
|---|---|
| Selfish DNA | A sequence that can proliferate through its own transmission advantage without benefiting host adaptation |
| Transposable element | A genetic element that can move, or once could move, within a genome |
| Endogenous retrovirus | A sequence derived from ancient germline integration of a retrovirus and subsequently inherited |
| Exaptation / Co-option | Evolutionary repurposing of an existing structure or molecular mechanism |
| Cis-regulatory element | A DNA sequence participating in the regulation of gene expression |
| Gene regulatory network | A network of RNA, proteins, DNA regulatory sequences, and other interacting regulators of gene expression |
| Shadow enhancer | An enhancer with partly overlapping action with other enhancers, which may increase expression robustness under certain conditions |
| Cryptic genetic variation | Genetic differences not expressed under certain conditions but potentially revealed in other backgrounds |
| Phenotypic plasticity | The capacity of one genotype to produce different phenotypes under different environments |
| Genetic accommodation | Evolution through selection acting on the genetic basis of existing plastic responses or newly expressed traits |
| Genetic assimilation | Evolutionary reduction in the dependence of a phenotype on the stimulus that initially induced it |
| Niche construction | Modification by organisms of the selective environments faced by themselves or other organisms |
| Eco-evolutionary feedback | Reciprocal interactions between ecological and evolutionary changes |
| Condition-dependent causality | Causal effects of an element depend on cellular, environmental, or genetic background |
| Buffering / negative function | Effects primarily apparent in recovery, noise suppression, or reduced failure risk rather than altered mean output |
| Dynamical sensitivity / mutational pushforward | Local mapping \(L\) transforms genetic perturbations into phenotypic effects, potentially yielding anisotropic variation |
| Endogenous selection environment | Organismal and population activities alter parts of the environment, making later fitness depend on populations and histories |
| Observational kernel | Directions of underlying change indistinguishable under a specified observation map and first-order approximation; not equivalent to zero overall function |

## Appendix B: Six Inferential Leaps to Avoid

1. **Noncoding ≠ nonfunctional.** Conversely, **noncoding ≠ necessarily essential or functional**.
2. **Biochemical activity ≠ adaptive benefit to an organism or population**.
3. **Normal development after deletion ≠ uselessness in all environments**; conversely, **an effect in one environment ≠ indispensability everywhere**.
4. **Origin in a transposable element or virus ≠ ongoing self-replication**, nor does origin alone imply host domestication.
5. **Environmentally altered gene expression ≠ direct conversion of experience into beneficial DNA mutations**.
6. **Structural similarities between biological evolution and machine learning ≠ identical optimization algorithms, gradients, or ontological mechanisms**.

## Appendix C: Strong Claims, Existing Evidence, and What Remains to Be Demonstrated

| Strong claim | Existing basis | What this manuscript still needs to demonstrate |
|---|---|---|
| Some noncoding elements have condition-dependent causal functions | Enhancers, MER41, shadow enhancers | Reproducible dynamical buffering at matched means and cross-condition criteria |
| Regulatory structure changes cellular dynamical reachability | GRN/attractor research; some pathogenic TAD cases | Link particular DNA interventions to recovery time and transition rates while surviving negative TAD results |
| TEs can enable regulatory-module rewiring | Feschotte, Sundaram, Chuong | Shorter time to successful function at matched costs and deleterious fractions |
| Ecology and evolution feed back on each other | Niche construction; stickleback experiments | Quantitative out-of-sample predictive gains from endogenized shared environments |
| Genetic covariance structure constrains selection response | Price, Lande, Wagner–Altenberg, Hansen–Houle | Connect specific regulatory dynamical maps to changes in \(M_\phi,\mathbf G_\phi\) |
| Dynamical buffering may affect expression of cryptic variation | Hsp90, shadow enhancers, and related precedents | Jointly test predicted relationships between \(\tau\) and \(M_\phi\) in one biological system while excluding shared upstream causes |
| Local dynamics can push variation forward into anisotropic effects | Implicit function theorem, local SVD, existing evo-devo dynamical frameworks | Estimate \(L\) and \(M_\phi\) within one system, then compare them independently with selection directions |
| Organisms can alter aspects of subsequent selection conditions | Niche construction, frequency dependence, adaptive dynamics | Distinguish the resident environment at rare invasion from environmental modification after mutant expansion |
| Observational indistinguishability does not imply mechanistic identity | Many-to-one mappings, local kernel spaces, dynamical identifiability | Find environmental, perturbation-direction, and temporal conditions in which equivalence breaks down |

## Appendix D: Boundaries of Mathematical, Topological, and Causal Inference

1. **Conditional operator:** \(\mathcal F_g\) is an effective dynamical mapping, not the DNA sequence itself. Abstract notation cannot replace the material mechanisms of DNA and dynamical systems.
2. **Vector-field differences:** Eq. (11) can be compared directly only in a common state space; models of different dimensions must be compared through observable projections or input–output relationships. Snapshots are generally insufficient to identify the full \(\mathcal F\) uniquely.
3. **Equilibria and Jacobians:** Eqs. (13)–(14) are local first-order approximations; nondegeneracy, small perturbations, and common model dimensions are basic assumptions. Means, stability, noise magnitude, and basins of attraction are distinct.
4. **Three kinds of topology:** Chromatin TADs/spatial contacts, signed directed regulatory graphs, and state-space basins are not the same topology; Thomas's rule supplies a necessary condition, not a one-to-one isomorphism.
5. **No automatic tensor claims:** \(A,B,J,K,L,\mathbf G\) have different domains, indices, and statistical roles. Matrix notation alone does not imply tensorial identity without defined coordinate transformations and mapping types.
6. **Selection gradients:** Price describes a statistical covariance decomposition; Lande describes quantitative selection response under assumptions including additive variation. Evolution does not universally implement per-parameter backpropagation.
7. **Mutation matrices versus the G matrix:** \(M_g\) describes a supply of variation; \(\mathbf G_\phi\) describes additive genetic covariance within a population. Local pushforward does not close the entire evolutionary problem.
8. **Causal levels and scales of interaction:** Difference-in-differences depends on scale. Instrumental or measurement nonlinearities require calibration, whereas nonlinearities generated by biological regulation or equilibrium dynamics may be the very mechanisms under investigation. An additive transformation does not invalidate a genuine interaction on the original phenotype scale. Phenotype and fitness scales must be selected for their distinct causal questions, and log/logit links require measurement or mechanistic justification. Nonadditivity alone does not prove direct molecular coupling.
9. **Conditional selection:** \(\pi_Es\) and \(1/(2N_e)\) are order-of-magnitude comparisons under specific assumptions, not hard functional-persistence thresholds for each DNA segment, and do not determine the total fraction of functional DNA.
10. **Criteria of novelty:** Existing attractor theory, regulatory-network models, EES, Price/Lande equations, and evolvability research require citation. A potential contribution lies in a **shared model + identification strategy + directional predictions beyond established narratives**.
11. **Buffering is not a basin of attraction:** Unchanged mean, lower variance, faster recovery, larger basin, and lower escape rates are different observable phenomena. The OU model is only a local example separating several of these ideas.
12. **An inverse operator is not a learning algorithm:** \(-J^{-1}K\) follows from the implicit function theorem and describes local sensitivity, not cells computing a matrix inverse or performing automatic differentiation. Anisotropic new mutations do not necessarily align with selection gradients.
13. **Rare invasion does not mean immediate environmental transformation:** With smooth, noncritical shared-environment feedback, the direct environmental effect of a rare mutant generally vanishes with its frequency; near-critical and local-niche cases require separate models.
14. **An observational kernel is not proof against “nonfunctional DNA”:** First-order kernel directions under a specified map may emerge under other observations or finite perturbations; they may also genuinely be nearly neutral or lack adaptive host function.

---

## References and Original Research

The references support verification of the text and future formal manuscripts. This is not a systematic literature review. Original sources underlying the newly added mathematical arguments, important counterexamples, and the MER41.AIM2 rescue claim have been checked.

- **[R1]** Orgel, L. E., & Crick, F. H. C. (1980). *Selfish DNA: the ultimate parasite*. **Nature**, 284, 604–607. https://doi.org/10.1038/284604a0
- **[R2]** Doolittle, W. F., & Sapienza, C. (1980). *Selfish genes, the phenotype paradigm and genome evolution*. **Nature**, 284, 601–603. https://doi.org/10.1038/284601a0
- **[R3]** Deininger, P. L., & Batzer, M. A. (2002). *Mammalian retroelements*. **Genome Research**, 12, 1455–1465. https://doi.org/10.1101/gr.282402
- **[R4]** ENCODE Project Consortium. (2012). *An integrated encyclopedia of DNA elements in the human genome*. **Nature**, 489, 57–74. https://doi.org/10.1038/nature11247
- **[R5]** Mao, J., Zhang, Q., & Cong, Y.-S. (2021). *Human endogenous retroviruses in development and disease*. **Computational and Structural Biotechnology Journal**, 19, 5978–5986. https://doi.org/10.1016/j.csbj.2021.10.037
- **[R6]** Mi, S., et al. (2000). *Syncytin is a captive retroviral envelope protein involved in human placental morphogenesis*. **Nature**, 403, 785–789. https://doi.org/10.1038/35001608
- **[R7]** Pastuzyn, E. D., et al. (2018). *The neuronal gene Arc encodes a repurposed retrotransposon Gag protein that mediates intercellular RNA transfer*. **Cell**, 172, 275–288.e18. https://doi.org/10.1016/j.cell.2017.12.024
- **[R8]** Chuong, E. B., Elde, N. C., & Feschotte, C. (2016). *Regulatory evolution of innate immunity through co-option of endogenous retroviruses*. **Science**, 351, 1083–1087. https://doi.org/10.1126/science.aad5497
- **[R9]** Enattah, N. S., et al. (2002). *Identification of a variant associated with adult-type hypolactasia*. **Nature Genetics**, 30, 233–237. https://doi.org/10.1038/ng826
- **[R10]** Perry, M. W., Boettiger, A. N., Bothma, J. P., & Levine, M. (2010). *Shadow enhancers foster robustness of Drosophila gastrulation*. **Current Biology**, 20, 1562–1567. https://doi.org/10.1016/j.cub.2010.07.043
- **[R11]** Frankel, N., et al. (2010). *Phenotypic robustness conferred by apparently redundant transcriptional enhancers*. **Nature**, 466, 490–493. https://doi.org/10.1038/nature09158
- **[R12]** Laland, K., Matthews, B., & Feldman, M. W. (2016). *An introduction to niche construction theory*. **Evolutionary Ecology**, 30, 191–202. https://doi.org/10.1007/s10682-016-9821-z
- **[R13]** Laland, K. N., et al. (2015). *The extended evolutionary synthesis: its structure, assumptions and predictions*. **Proceedings of the Royal Society B**, 282, 20151019. https://doi.org/10.1098/rspb.2015.1019
- **[R14]** Matthews, B., Aebischer, T., Sullam, K. E., Lundsgaard-Hansen, B., & Seehausen, O. (2016). *Experimental evidence of an eco-evolutionary feedback during adaptive divergence*. **Current Biology**, 26, 483–489. https://doi.org/10.1016/j.cub.2015.11.070
- **[R15]** Waddington, C. H. (1953). *Genetic assimilation of an acquired character*. **Evolution**, 7, 118–126. https://doi.org/10.1111/j.1558-5646.1953.tb00070.x
- **[R16]** West-Eberhard, M. J. (2005). *Phenotypic accommodation: adaptive innovation due to developmental plasticity*. **J Exp Zool B**, 304B, 610–618. https://doi.org/10.1002/jez.b.21071
- **[R17]** Schlichting, C. D., & Wund, M. A. (2014). *Phenotypic plasticity and epigenetic marking: an assessment of evidence for genetic accommodation*. **Evolution**, 68, 656–672. https://doi.org/10.1111/evo.12348
- **[R18]** MacLean, R. C., Torres-Barceló, C., & Moxon, R. (2013). *Evaluating evolutionary models of stress-induced mutagenesis in bacteria*. **Nature Reviews Genetics**, 14, 221–227. https://doi.org/10.1038/nrg3415
- **[R19]** Lupiáñez, D. G., et al. (2015). *Disruptions of topological chromatin domains cause pathogenic rewiring of gene-enhancer interactions*. **Cell**, 161, 1012–1025. https://doi.org/10.1016/j.cell.2015.04.004
- **[R20]** Feschotte, C. (2008). *Transposable elements and the evolution of regulatory networks*. **Nature Reviews Genetics**, 9, 397–405. https://doi.org/10.1038/nrg2337
- **[R21]** Price, G. R. (1970). *Selection and covariance*. **Nature**, 227, 520–521. https://doi.org/10.1038/227520a0
- **[R22]** Wagner, A. (2008). *Robustness and evolvability: a paradox resolved*. **Proceedings of the Royal Society B**, 275, 91–100. https://doi.org/10.1098/rspb.2007.1137
- **[R23]** Wagner, A. (2008). *Neutralism and selectionism: a network-based reconciliation*. **Nature Reviews Genetics**, 9, 965–974. https://doi.org/10.1038/nrg2473
- **[R24]** Crispo, E. (2007). *The Baldwin effect and genetic assimilation: revisiting two mechanisms of evolutionary change mediated by phenotypic plasticity*. **Evolution**, 61, 2469–2479. https://pubmed.ncbi.nlm.nih.gov/17714500/
- **[R25]** Hinton, G. E., & Nowlan, S. J. (1987). *How learning can guide evolution*. **Complex Systems**, 1, 495–502. https://www.complex-systems.com/abstracts/v01_i03_a06/
- **[R26]** Graur, D., et al. (2013). *On the immortality of television sets: “Function” in the human genome according to the evolution-free gospel of ENCODE*. **Genome Biology and Evolution**, 5, 578–590. https://doi.org/10.1093/gbe/evt028
- **[R27]** Doolittle, W. F. (2013). *Is junk DNA bunk? A critique of ENCODE*. **PNAS**, 110, 5294–5300. https://doi.org/10.1073/pnas.1221376110
- **[R28]** Kellis, M., et al. (2014). *Defining functional DNA elements in the human genome*. **PNAS**, 111, 6131–6138. https://doi.org/10.1073/pnas.1318948111
- **[R29]** Lynch, M. (2007). *The Origins of Genome Architecture*. **Sinauer Associates**. (A mutational-hazard/drift explanation of genome architecture; see also Lynch’s related 2007 work on genome evolution.)
- **[R30]** Waymack, R., Fletcher, A., Enciso, G., & Wunderlich, Z. (2020). *Shadow enhancers can suppress input transcription factor noise through distinct regulatory logic*. **eLife**, 9, e59351. https://doi.org/10.7554/eLife.59351
- **[R31]** Ghavi-Helm, Y., et al. (2019). *Highly rearranged chromosomes reveal uncoupling between genome topology and gene expression*. **Nature Genetics**, 51, 1272–1282. https://doi.org/10.1038/s41588-019-0462-3
- **[R32]** Nora, E. P., et al. (2017). *Targeted degradation of CTCF decouples local insulation of chromosome domains from genomic compartmentalization*. **Cell**, 169, 930–944.e22. https://doi.org/10.1016/j.cell.2017.05.004
- **[R33]** Rao, S. S. P., et al. (2017). *Cohesin loss eliminates all loop domains*. **Cell**, 171, 305–320.e24. https://doi.org/10.1016/j.cell.2017.09.026
- **[R34]** Soulé, C. (2003). *Graphic requirements for multistationarity*. **Complexus**, 1, 123–133 (formally published online in 2004). https://doi.org/10.1159/000076100
- **[R35]** Sundaram, V., et al. (2014). *Widespread contribution of transposable elements to the innovation of gene regulatory networks*. **Genome Research**, 24, 1963–1976. https://doi.org/10.1101/gr.168872.113
- **[R36]** de Souza, F. S. J., Franchini, L. F., & Rubinstein, M. (2013). *Exaptation of transposable elements into novel cis-regulatory elements: is the evidence always strong?* **Molecular Biology and Evolution**, 30, 1239–1251. https://doi.org/10.1093/molbev/mst045
- **[R37]** Lande, R. (1979). *Quantitative genetic analysis of multivariate evolution, applied to brain:body size allometry*. **Evolution**, 33, 402–416. https://doi.org/10.1111/j.1558-5646.1979.tb04694.x
- **[R38]** Hansen, T. F., & Houle, D. (2008). *Measuring and comparing evolvability and constraint in multivariate characters*. **Journal of Evolutionary Biology**, 21, 1201–1219. https://doi.org/10.1111/j.1420-9101.2008.01573.x
- **[R39]** Dupressoir, A., Lavialle, C., & Heidmann, T. (2012). *From ancestral infectious retroviruses to bona fide cellular genes: role of the captured syncytins in placentation*. **Placenta**, 33, 663–671. https://doi.org/10.1016/j.placenta.2012.05.005
- **[R40]** Ashley, J., et al. (2018). *Retrovirus-like Gag protein Arc1 binds RNA and traffics across synaptic boutons*. **Cell**, 172, 262–274.e11. https://doi.org/10.1016/j.cell.2017.12.022
- **[R41]** Tishkoff, S. A., et al. (2007). *Convergent adaptation of human lactase persistence in Africa and Europe*. **Nature Genetics**, 39, 31–40. https://doi.org/10.1038/ng1946
- **[R42]** Rutherford, S. L., & Lindquist, S. (1998). *Hsp90 as a capacitor for morphological evolution*. **Nature**, 396, 336–342. https://doi.org/10.1038/24550
- **[R43]** Rosspopoff, O., Trono, D., & Feschotte, C. (2025). *Mix-and-match between transposable elements and zinc finger proteins fuels genic and regulatory innovation*. **Current Opinion in Genetics & Development**. https://doi.org/10.1016/j.gde.2025.102414
- **[R44]** Davis, J., et al. (2026). *The role of KRAB zinc-finger proteins in expanding the domestication potential of transposable elements*. **Nature Genetics**, 58, 492–502. [Perspective]. https://doi.org/10.1038/s41588-025-02498-3
- **[R45]** Wagner, G. P., & Altenberg, L. (1996). *Complex adaptations and the evolution of evolvability*. **Evolution**, 50, 967–976. https://doi.org/10.1111/j.1558-5646.1996.tb02339.x
- **[R46]** Pavlicev, M., Cheverud, J. M., & Wagner, G. P. (2011). *Evolution of adaptive phenotypic variation patterns by direct selection for evolvability*. **Proceedings of the Royal Society B**, 278, 1903–1912. https://doi.org/10.1098/rspb.2010.2113
- **[R47]** Ancel, L. W. (2000). *Undermining the Baldwin expediting effect: does phenotypic plasticity accelerate evolution?* **Theoretical Population Biology**, 58, 307–319. https://doi.org/10.1006/tpbi.2000.1484
- **[R48]** Paenke, I., Sendhoff, B., & Kawecki, T. J. (2007). *Influence of plasticity and learning on evolution under directional selection*. **The American Naturalist**, 170, E47–E58. https://doi.org/10.1086/518952
- **[R49]** Dawkins, R. (1976). *The Selfish Gene*. Oxford University Press.
- **[R50]** Otsuka, K., Sakashita, A., Maezawa, S., Schultz, R. M., & Namekawa, S. H. (2025). *KRAB zinc-finger proteins regulate endogenous retroviruses to sculpt germline transcriptomes and genome evolution*. **Genome Research**, 35, 417–431. https://doi.org/10.1101/gr.279924.124
- **[R51]** Brännström, Å., Johansson, J., & von Festenberg, N. (2013). *The Hitchhiker’s Guide to Adaptive Dynamics*. **Games**, 4, 304–328. https://doi.org/10.3390/g4030304
- **[R52]** González-Forero, M. (2024). *A mathematical framework for evo-devo dynamics*. **Theoretical Population Biology**, 155, 24–50. https://doi.org/10.1016/j.tpb.2023.11.003
- **[R53]** Scheffer, M., et al. (2009). *Early-warning signals for critical transitions*. **Nature**, 461, 53–59. https://doi.org/10.1038/nature08227
- **[R54]** Boyle, E. A., Li, Y. I., & Pritchard, J. K. (2017). *An expanded view of complex traits: from polygenic to omnigenic*. **Cell**, 169, 1177–1186. https://doi.org/10.1016/j.cell.2017.05.038
- **[R55]** Waters, C. K. (2007). *Causes that make a difference*. **The Journal of Philosophy**, 104, 551–579. https://doi.org/10.5840/jphil2007104111
- **[R56]** Woodward, J. (2010). *Causation in biology: stability, specificity, and the choice of levels of explanation*. **Biology & Philosophy**, 25, 287–318. https://doi.org/10.1007/s10539-010-9200-z
