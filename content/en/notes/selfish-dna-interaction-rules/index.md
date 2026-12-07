---
title: "From “Selfish DNA” to the Evolution of Interaction Rules"
date: 2026-11-16
lastmod: 2026-12-07
draft: false
tags: ["Evolutionary Biology", "Gene Regulation", "Noncoding DNA", "Dynamical Systems"]
summary: "Starting from noncoding DNA and fruit fly shadow enhancers, this article examines how regulatory networks maintain functional robustness, channel the expression of genetic variation, and let organisms alter later environments and selective conditions, linking these processes to three scales of evolutionary reachability through a common model."
math: true
doi: "10.5281/zenodo.24914888"
concept_doi: "10.5281/zenodo.24914887"
zenodo: "https://zenodo.org/records/24914888"
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
---

## A Multiscale Study of the Noncoding Genome, Biological Function, and Evolutionary Possibilities

**Author:** Chih-Ming Wang  
**Document status:** Theoretical research article (not peer reviewed)  
**Companion essay:** *Evolution Reshapes Life's Possibilities*

## Abstract

How do heritable materials, molecular interactions, and environmental conditions jointly give rise to biological functions? Starting from noncoding DNA and studies of fruit fly shadow enhancers, this article examines three connected processes: how regulatory networks maintain functional robustness, how they shape the directions in which genetic variation is expressed, and how organisms alter the environments and selective conditions of later generations. A common model of genotype, cellular dynamics, phenotype, and population updating connects these processes to three scales of evolutionary reachability. It motivates research questions that can be tested through interventions, time series, and intergenerational observations. The main text develops the argument through biological cases and fundamental mathematical relationships; the appendices provide the models, derivations, and experimental designs.

**Keywords:** noncoding DNA; gene regulation; dynamical robustness; phenotype mapping; genetic variation; eco-evolutionary feedback; reachability.

## The Main Ideas

The tiny hairs on the surface of fruit fly larvae provide a useful starting point. Some genes directly affect the formation of these hairs, while some regulatory sequences help preserve normal development when it is disturbed. This seemingly modest distinction opens a broader question about how biological functions arise.

Four connected ideas guide this article:

1. A function depends on its constituent components and on the conditions that allow them to act together.
2. Some effects are difficult to detect in ordinary phenotypes but become visible in fluctuations, recovery, or responses to environmental stress.
3. Genetic changes can be amplified or attenuated along particular phenotypic directions as they pass through internal interactions and regulation.
4. Organisms alter their surroundings, potentially changing the selective conditions of the next generation.

Each idea has foundations in previous research. The aim here is to bring them together through a connected set of mathematical relationships and examine how evolution alters the conditions under which biological functions are realized.

## 1. Starting with “Useless DNA”

Deoxyribonucleic acid (DNA) carries heritable sequence information, but only approximately 1–2% of the human genome directly encodes proteins. The rest includes regulatory regions, sequences associated with functional ribonucleic acids (RNAs), repetitive elements, and remnants of evolutionary history.

In 2012, the Encyclopedia of DNA Elements (ENCODE) project reported detectable biochemical activity across a large fraction of the human genome, prompting debate about how extensively noncoding DNA is functional. Subsequent discussions emphasized that molecular activity, observable effects of interventions, and functions maintained by natural selection constitute different levels of evidence. [1][2][3][4]

The idea of *selfish DNA* offers another perspective: a sequence can increase its copy number through its own transmission capabilities, even without benefiting its host. Repetitive elements such as long interspersed nuclear element-1 (LINE-1) and Alu preserve traces of such activity in the human genome. Population genetics also provides important explanations for genomic architecture through genetic drift and the accumulation of mildly deleterious mutations. [5][6][7][8]

Rather than asking simply which DNA sequences are useful, we can ask a more specific question: **Which heritable conditions, acting through which relationships, enable biological functions to arise, persist, or change?**

## 2. Fruit Fly Hairs: From Underlying Conditions to Function

The formation of tiny hairs, or trichomes, on fruit fly larvae depends on the *shavenbaby* (*svb*) gene and its downstream developmental network. Enhancers are DNA elements that regulate gene transcription. Enhancers whose spatial or temporal activities partly overlap are known as shadow enhancers.

In 2010, Frankel and colleagues removed a genomic region containing two secondary enhancers, Z and DG2. Larval trichomes showed minor defects at favorable temperatures but substantially greater defects at unusually high or low temperatures. A transgene using Z to drive *svb* expression restored normal trichome numbers in a specific affected region. Research published that same year on the fruit fly gene *snail* likewise showed that shadow enhancers can maintain developmental robustness under unfavorable conditions. [9][10]

This example helps us understand the variables used later in the article:

| Variable | Meaning in the fruit fly example |
|---|---|
| \(g\): heritable conditions | Enhancer configurations, *svb*, and other relevant genes |
| \(z\): internal state | Gene expression, chromatin, and related molecular activities |
| \(e\): environment | Developmental temperature and other conditions |
| \(\phi\): phenotype | Trichome number or distribution in a specified region |
| \(\tau\): recovery time | The timescale of recovery after perturbation of an internal state (a proposed measurement in this study) |

DNA is transcribed into RNA, and some RNAs are translated into proteins. Proteins, functional RNAs, chromatin, and other molecular components interact to form continuously operating regulatory networks. The same genome can give rise to distinct functions in different cells because their molecular states and effective interactions differ.

A useful analytical sequence for understanding how function arises is:

> **Underlying materials and heritable conditions → molecular transformation, coupling, and regulation → dynamic cellular states → functional expression.**

Feedback occurs throughout this sequence. It is not a one-way pipeline. With \(z\) representing the internal state, the fundamental mathematical relationships are

\[
\dot z=\mathcal F_g(z,e),\qquad \phi=\Pi(z,g,e).
\]

The first equation describes how the system operates; the second describes how those interactions give rise to the traits we observe. The complete model also incorporates developmental histories and outputs acting on the environment (Appendix A.1).

### 2.1 Causal Anchors and Supporting Relationships

When changing a gene produces a substantial change in a trait, we have identified an important point of causal influence under those conditions. This article calls such a role a **causal anchor**. Realizing its effect at the appropriate time and location and under particular environmental conditions often involves other molecular and regulatory relationships. These may provide **supporting effects**.

In the fruit fly example, *svb* illustrates a key point of influence on trichome formation, whereas the shadow-enhancer experiment reveals the condition-dependent importance of supporting relationships. An initially small phenotypic effect can become conspicuous when conditions change. Anchor and support describe causal roles in specified experiments, rather than permanent identities of genes. This perspective has connections to the omnigenic model and to work on causal difference-making. [11][12][13]

### 2.2 Interaction Capacity, Conditions, and Observable Outputs

Why might a component appear to have no effect under one condition yet become important under another? Tensors offer a simple mathematical way to represent this possibility: they describe relationships among components, conditions of interaction, and output directions together, rather than relating each component to just one output.

Suppose a system has two component values \(x_1,x_2\), two observable output components \(r_1,r_2\), and an environmental or regulatory condition \(h\). Consider the following illustrative model (the notation in this section is local to this example):

\[
\begin{pmatrix}r_1\\r_2\end{pmatrix}
=\begin{pmatrix}1&wh\\0&1\end{pmatrix}
\begin{pmatrix}x_1\\x_2\end{pmatrix},
\qquad
r_1=x_1+whx_2,\quad r_2=x_2.
\]

Here \(w\) represents an existing coupling strength. Set \(w=1\), \(x_1=2\), and \(x_2=3\). When \(h=0\), the first output is 2; when \(h=1\), it becomes 5. Neither the component values nor the coupling strength has changed; only the condition has changed. Moreover, even when \(h=0\), \(x_2\) still contributes to the second output. Observing only the first output would miss that contribution.

In tensor notation, this example can be written as \(r^i=T^i{}_{jk}x^j q^k\), where \(q=(1,h)\) represents the conditions, \(T\) describes how components and conditions act jointly to produce each output component, and repeated indices are summed. **An interaction structure can exist while its effective contribution along a particular output direction still depends on the conditions at hand.**

Machine learning offers another accessible illustration. In a trained model, weights can remain fixed while different inputs activate different internal pathways: a pathway contributing nothing to one output under one input may become important under another. Training can also change the weights, enabling existing components to form new output relationships. In the example above, changing \(h\) illustrates a change in conditions, whereas changing \(w\) illustrates a change in interaction structure. Biological evolution changes heritable regulatory structures across generations through variation, selection, and drift; machine learning updates models through training. What these examples illustrate in common is conditional interaction and the modification of interaction structures.

Returning to fruit flies, the different phenotypic effects of shadow enhancers at different temperatures show why the conditions of interaction matter. When an effect is absent from an observed output, it is worth examining whether it appears under other conditions, in other output directions, or during the system's dynamics. The next section considers this question in terms of the robust maintenance of function.

## 3. Sustaining Function: Dynamical Buffering

Suppose a cellular state has a normal value \(x^*\). After a disturbance, it gradually returns to that value. If two regulatory configurations share an equilibrium but recover at different rates, their difference cannot be detected simply by comparing their final states.

A simple mathematical illustration is the Ornstein–Uhlenbeck (OU) process, a linear stochastic recovery model:

\[
dx=-a(x-x^*)\,dt+\sqrt{2D}\,dW_t.
\]

Here \(a>0\) is the recovery rate, \(D\) is the noise intensity, and \(W_t\) is standard Brownian motion. The long-run mean is \(x^*\), the relaxation time is \(1/a\), and the stationary variance is \(D/a\). At the same noise intensity, quadrupling the recovery rate leaves the mean unchanged while reducing both the recovery time and the variance to one quarter.

This example illustrates an essential aspect of supporting effects: **the ordinary expression of a function and the robust maintenance of that function are distinct observables.** Studies of shadow enhancers show that particular regulatory configurations can reduce the influence of input noise on gene expression. [14] In investigating such effects, measurements of fluctuations, recovery trajectories, and abnormal-state transitions complement observations of mean outcomes.

Another important example is heat shock protein 90 (Hsp90), a molecular chaperone that helps other proteins maintain appropriate conformations. Perturbing Hsp90 can reveal previously cryptic genetic differences as morphological variation. [15] This observation leads us to a further question: how do internal conditions shape the expression of genetic variation?

### 3.1 Identifying Effects Experimentally

We can compare the main effect of a single-element intervention with its interaction effects under combined interventions or different environments (Appendix A.2):

| | Small interaction | Large interaction |
|---|---|---|
| Large main effect | Salient causal anchor | Anchor with condition-dependent effects |
| Small main effect | No effect identified in the current test | Candidate supporting or regulatory effect |

In the fruit fly case, comparing favorable and extreme temperatures provides evidence of condition-dependent effects. Assigning a complete observational role requires a specified phenotype, comparison background, and effect thresholds. With mean-only readouts, a component affecting recovery or fluctuations may fall into the lower-left cell. Dynamic measurements therefore provide an important additional way of detecting supporting effects.

## 4. How Interaction Networks Channel Genetic Variation

Genetic changes become observable differences through molecular interactions and regulation. Even if new mutations have no directional bias in a specified set of genetic coordinates, the resulting phenotypic variation may concentrate along particular directions.

Near a stable equilibrium, let \(J\) describe the local dynamics of the internal state and \(K\) the influence of genetic parameters on those dynamics. Implicit differentiation and the chain rule give

\[
L=\underbrace{\Pi_g}_{\text{direct effect}}-\underbrace{\Pi_zJ^{-1}K}_{\text{effect through internal dynamics}}.
\]

The mapping \(L\) describes how small genetic changes are transmitted to the phenotype. The first term arises from the direct dependence of the effective phenotype function on genetic parameters; the second arises through changes in cellular states. We can then express the covariance of new mutational effects as

\[
M_\phi\simeq LM_gL^T.
\]

If \(M_g\) is the covariance of new mutations in genetic parameters, \(M_\phi\) describes the covariance of their phenotypic effects. For example, with equal mutational variance in two genetic directions and local sensitivities of 0.1 and 5, the corresponding phenotypic variances can differ by a factor of 2,500. This is an illustrative calculation developed in Appendix A.3, not a measurement from the fruit fly experiment.

Consider rain falling on a landscape: even when the rainfall is uniform, the terrain shapes the direction of water flow. We use **channeling of variation** to describe how internal interactions alter the distribution of mutational effects. This idea connects to previous work on evolvability and developmental bias. Whether the amplified directions are advantageous depends on the selective environment. [16][17][18]

For evolutionary analysis, we must also distinguish the supply of new mutational variation from heritable variation already present in a population. It is the latter that directly enters the description of short-term response to selection; the corresponding mathematical relationships appear in Appendix A.3. [19]

### 4.1 Similar Outcomes Can Arise from Different Internal Interactions

The combination \(J^{-1}K\) has another important implication. For an invertible matrix \(S\),

\[
(SJ)^{-1}(SK)=J^{-1}K.
\]

Multiplying an entire vector field by a positive constant, for instance, preserves its equilibria and equilibrium sensitivities while changing recovery speeds. This is the phenomenon discussed in Section 3. To identify the interactions underlying phenotypic effects, we should therefore combine directional genetic interventions on internal states with time series of recovery after perturbations, rather than comparing final outputs alone. [20]

## 5. New Interactions from Existing Components

Evolution can recruit molecular capabilities that already exist and alter the conditions under which they act. Transposable elements (TEs) and sequences of viral origin offer several particularly instructive examples.

**Syncytin** derives from a viral envelope protein. The membrane-fusion capability of the ancestral viral protein was recruited into cell fusion during mammalian placental development. Different mammalian lineages independently recruited related viral genes. [21][22]

**Arc (activity-regulated cytoskeleton-associated protein)** is associated with neuronal synaptic plasticity and has an evolutionary relationship to retrotransposon Gag (group-specific antigen) proteins. It can assemble capsid-like structures involved in RNA transfer. Tetrapod and fly Arc proteins have distinct domestication histories. [23][24]

**MER41** is an endogenous retrovirus-derived sequence. An element near *AIM2* (absent in melanoma 2) contributes to gene induction by interferon gamma (IFN-γ). Its removal impaired AIM2 induction and the associated inflammasome response in the studied cells; re-expressing AIM2 restored downstream caspase-1 activation. [25]

The first two examples show existing molecular capabilities entering new functional pathways; the third shows a change in regulatory conditions. Host mechanisms that repress and conditionally activate transposable elements also contribute to regulatory-network evolution. These include zinc-finger proteins containing a Krüppel-associated box (KRAB), known as KRAB zinc-finger proteins (KZFPs). [26][27][28][29]

In a mathematical model, such changes can be represented by new coupling coefficients or interaction modules. Identifying functional recruitment of a sequence requires molecular activity, intervention results, and evolutionary evidence to be considered together. [30]

## 6. Organisms Also Alter the Conditions of Evolution

So far, we have focused on interactions within cells. Widening the perspective reveals that the products of biological activity can become conditions for other biological activity.

Niche construction research examines precisely this reciprocal process. In experiments with sticklebacks, adult fish of different origins altered aquatic ecological conditions, which in turn affected the growth and survival of subsequent juveniles. [31][32]

Human lactase persistence offers another example. Continued expression of lactase in adulthood is associated with regulatory variants within *MCM6* (minichromosome maintenance complex component 6), near the lactase gene (*LCT*). As some populations developed dairy farming and adult milk consumption, such variants acquired new adaptive value. African and European populations have also reached similar phenotypes through distinct regulatory variants. [33][34]

As population composition changes, the environment may change with it. Rare mutants usually first encounter surroundings largely shaped by resident individuals. If environmental recovery is slow, effects left by earlier generations may persist into later ones. [35]

An important consequence is that evolutionary conditions themselves have histories. Individual phenotypic plasticity and heritable adaptation across generations can interact within such environments. [36][37][38][39]

## 7. Bringing the Three Processes into One Model

Buffering, channeling, and environmental feedback can now be connected in a loop spanning cells and populations. Figure 1 distinguishes within-generation interactions from intergenerational updating.

![The loop linking genotype, cellular dynamics, environmental output, reproduction, and population updating. Dashed arrows indicate intergenerational population feedback and environmental transmission.](figure-evolutionary-feedback-en.png)

Let \(g\) be a genotype and \(p_n(g)\) its frequency in generation \(n\). The model contains four connected relationships:

\[
\begin{aligned}
\dot z_g&=\mathcal F_g(z_g,e),\\
y_g&=\Psi(z_g,g,e),\quad \phi_g=\Pi(z_g,y_g,g,e;\mathcal H_g),\\
\dot e&=\mathcal F_{\rm env}(e,\bar y_n,t;\eta),\\
p_{n+1}&=\mathcal U(p_n,w_n,Q_n).
\end{aligned}
\]

The first line describes the formation of cellular states. The second distinguishes the observable phenotype \(\phi_g\) from environmental output \(y_g\) and allows for developmental history \(\mathcal H_g\). The third feeds the population's aggregate output \(\bar y_n=\sum_g p_n(g)y_g\) back into the shared environment. The last updates genotype frequencies through reproductive contributions \(w_n\) and inheritance kernel \(Q_n\).

If the environment has a recovery timescale, deviations inherited from the previous generation decay while current biological activity continues to leave new effects. Equation (7a) in Appendix A.1 expresses these two contributions explicitly. Appendix A.4 provides a minimal model suitable for simulation.

The resulting loop provides a common setting for studying how functions arise, how genetic differences are expressed, and how those outcomes alter subsequent selective and heritable conditions.

## 8. How Can the Framework Be Tested?

Our concern is not only whether a model reproduces familiar results but whether it predicts changes under different interventions, environments, and population conditions. Three joint predictions correspond to the three processes developed above:

| Prediction | How to test it | What would count against it |
|---|---|---|
| P1 Dynamical buffering | Match means and noise inputs; measure recovery times, fluctuations, and abnormal-state transitions | The prespecified dynamic differences do not appear |
| P2 Channeling of variation | Combine time series, directional genetic interventions, and new mutational-effect data to predict directions of variation | Systematic disagreement with independent observations within the local model's domain |
| P3 Environmental history | Compare intergenerational predictions from fixed-environment models and models with feedback and memory | The specified feedback or memory mechanism provides no predictive improvement |

In fruit flies, for example, developmental outcomes could be compared across enhancer configurations and temperatures, followed by time-series measurements and directional interventions to identify potential buffering and transmission of genetic effects. Population–environment feedback requires systems with a shared environment, such as the stickleback experiments. Appendix C retains six research hypotheses and more specific experimental conditions.

**Scope of the study.** This article integrates established biological evidence with tools from dynamics and population genetics to offer models for comparison. Their additional explanatory value depends on experiments and out-of-sample predictions. Selfish replication, genetic drift, and the accumulation of mildly deleterious sequences remain important competing explanations. Experiments that reveal no effect should be interpreted in light of their specified conditions and power; studies of chromatin structure and gene expression also include both positive findings and counterexamples. [40][41] Such evidence helps determine which interactions belong in a model.

## 9. Conclusion: Evolution Reshapes What Becomes Possible Next

From fruit fly hairs to regulatory networks, and from populations to environments, three connected levels of inquiry emerge:

| Level | What reachability asks |
|---|---|
| Cellular dynamics | Which states can be reached after disturbances, and how long does recovery take? |
| Regulatory networks | Which new interactions can form given existing genetic materials and mutational pathways? |
| Populations and ecology | Which genetic compositions and environmental conditions can arise through reproduction, selection, and feedback? |

Biological function is the outcome of underlying conditions acting together across several levels. Understanding a function requires identifying important points of causal influence as well as the relationships that enable their effects to arise and persist. Mathematical models make these relationships precise; dynamical measurements and experimental interventions help identify the mechanisms that produce them.

**Evolution changes not only the biological functions already realized but also the relationships through which functions arise: which disturbances are buffered, which variations are amplified, and which environments and selective conditions the next generation will encounter.**

This is the research perspective the article seeks to establish.


## Appendix A. Mathematical Models and Derivations

This appendix retains the equation numbers for verification. The simplified mappings in the main text follow from the models below.

### A.1 Molecular Dynamics, Environment, and Population Feedback

Let \(g\) denote genotype and \(p_n(g)\) its frequency in generation \(n\). Let \(x_g\) and \(c_g\) denote molecular and chromatin states, respectively, and write \(z_g=(x_g,c_g)\); \(e\) represents the shared environment. An effective equation allowing linear and nonlinear interactions is:

\[
\frac{dx_{g,i}}{dt}=\sigma_i\!\left[b_i(g,c_g,e)+A_{ij}(g,c_g,e)x_{g,j}
+B_{ijk}(g,c_g,e)x_{g,j}x_{g,k}\right]-\gamma_i x_{g,i}.
\tag{1}
\]

Here \(b_i\) is basal drive, \(A_{ij}\) describes linear interactions, \(B_{ijk}\) describes second-order interactions, \(\sigma_i\) is the regulatory response, and \(\gamma_i\) is a loss rate. Repeated indices \(j,k\) are summed; \(i\) is free. Chromatin dynamics are represented by:

\[
\dot c_{g,\alpha}=\mathcal K_\alpha(c_g,x_g,e;g).
\tag{2}
\]

The function \(\mathcal K_\alpha\) describes chromatin-state dynamics. Together these equations form the vector field \(\mathcal F_g\) used in the main text. Environmental output and observed phenotype are defined separately:

\[
\boxed{y_g(t)=\Psi(z_g(t),g,e(t)),\qquad
\phi_g(t)=\Pi(z_g(t),y_g(t),g,e(t);\mathcal H_g(t)).}
\tag{3}
\]

The variable \(\mathcal H_g\) represents developmental or environmental history where required. A history-dependent implementation must also specify how that history is updated. Environmental dynamics depend on aggregate population output:

\[
\dot e=\mathcal F_{\rm env}\!\left(e,\sum_g p_n(g)y_g(t),t;\eta\right),
\tag{4}
\]

The parameter \(\eta\) represents environmental coupling. The internal states, phenotypes, and environmental histories experienced over a generation of length \(T\) determine reproductive contribution:

\[
\boxed{
 w_n(g)=\mathcal W_g\bigl[z_g(0{:}T),\phi_g(0{:}T),e(0{:}T);\omega\bigr]>0.
}
\tag{5}
\]

Here \(\omega\) parameterizes the reproductive functional. If individual trajectories include random initial states and noise, \(w_n(g)\) denotes expected individual reproductive contribution conditional on genotype, population state, and the realized shared environmental history. The next-generation frequencies are:

\[
\boxed{
 p_{n+1}(g')=\frac{\sum_g Q_n(g'\mid g,e,p_n)\,p_n(g)\,w_n(g)}{\sum_g p_n(g)w_n(g)}.
}
\tag{6}
\]

The normalized inheritance kernel \(Q_n\) specifies mutation and transmission. Equation (6) describes asexual reproduction or a corresponding effective-kernel mean-field model; mating, recombination, and finite-population drift can be modeled separately. The shared environment and cellular initial states pass to the next generation as follows:

\[
 e_{n+1}(0)=e_n(T),\qquad z_{g,n+1}(0)\sim\mu_{g,n+1}^{\mathrm{init}}(\cdot\mid e_n(T)).
\tag{7}
\]

The distribution \(\mu_{g,n+1}^{\mathrm{init}}\) specifies initial states. For a scalar linear environmental recovery model, define \(\bar y_n(t)=\sum_g p_n(g)y_g(t)\), hold frequencies fixed within a generation, and take \(\dot e=\varepsilon(e_{\rm ext}-e)+\eta\bar y_n(t)\), where \(e_{\rm ext}\) is a constant baseline and \(\varepsilon>0\) the recovery rate. Integration gives:

\[
\begin{aligned}
e_{n+1}(0)-e_{\rm ext}
={}&e^{-\varepsilon T}[e_n(0)-e_{\rm ext}]\\
&+\eta\int_0^T e^{-\varepsilon(T-t)}\bar y_n(t)\,dt.
\end{aligned}
\tag{7a}
\]

The first term retains environmental deviations from the preceding generation; the second accumulates current-generation output. Environmental memory decays on the timescale \(1/\varepsilon\).

### A.2 Interventions, Recovery, and Dynamical Robustness

Let \(Y\) denote a phenotype measured on a specified scale, WT denote wild type, \(\Delta R\) denote removal of element \(R\), and \(E_0,E_1\) denote reference and stressful environments. Environmental interactions and combined interventions are quantified by:

\[
\mathcal I_{R\times E}
=(Y_{\mathrm{WT},E_1}-Y_{\mathrm{WT},E_0})
-(Y_{\Delta R,E_1}-Y_{\Delta R,E_0}).
\tag{8}
\]

\[
\mathcal I_{AB}=Y_{\Delta A\Delta B}-Y_{\Delta A}-Y_{\Delta B}+Y_{\mathrm{WT}}.
\tag{9}
\]

These expressions measure nonadditivity. Experimental analysis should calibrate instrumental readouts while retaining genuine biological nonlinearities. Return now to the internal state equation:

\[
\dot z=\mathcal F_g(z,e).
\tag{10}
\]

For an element removal that permits comparison in a common state space, define the vector-field difference:

\[
\delta_R\mathcal F(z,e)
:=\mathcal F_g(z,e)-\mathcal F_{g\setminus R}(z,e).
\tag{11}
\]

Near a stable, nondegenerate equilibrium \(z_g^*\) at fixed environment, let \(\xi=z-z_g^*\). Recovery is described locally by the Jacobian, the derivative matrix of state rates with respect to state:

\[
 J_g=D_z\mathcal F_g(z_g^*,e),\qquad
 \dot\xi\simeq J_g\xi.
\tag{12}
\]

For sufficiently small and smooth vector-field perturbations, first-order expansion gives the equilibrium displacement and local dynamical change:

\[
 \Delta z^*:=z_{g\setminus R}^*-z_g^*
 \simeq J_g^{-1}\delta_R\mathcal F(z_g^*,e).
\tag{13}
\]

\[
 \Delta J\simeq D_zJ_g[\Delta z^*]-D_z(\delta_R\mathcal F)(z_g^*,e).
\tag{14}
\]

The positive sign in (13) follows from defining the perturbed vector field as the original field minus the difference in (11). In (14), \(D_zJ_g\) denotes the state derivative of the original vector field's Jacobian. The equations distinguish shifts in equilibrium position from changes in recovery dynamics. For large deletions, finite contrasts (8)–(9) and direct dynamical measurements are appropriate.

The basin of attraction of a normal equilibrium \(z_N^*\) is:

\[
 \mathcal B_N(g,e)
 =\{z_0:\lim_{t\to\infty}z(t;z_0,g,e)=z_N^*\}.
\tag{15}
\]

Molecular fluctuations can be represented through stochastic dynamics:

\[
 dz=\mathcal F_g(z,e)dt+\Sigma_g(z,e)dW_t.
\tag{16}
\]

Here \(W_t\) is Brownian motion and \(\Sigma_g\) specifies noise coupling. The OU example in the main text has stationary mean, variance, and relaxation time \(x^*,D/a,1/a\), respectively. Basin geometry, recovery rates, and transition rates require distinct measurements. Spatial chromatin architecture and basins in cellular state space are also distinct objects of study.

### A.3 Genetic Effects, Channeling, and Selection

At the population level, the Price equation decomposes intergenerational phenotypic change into selection and transmission terms: [42]

\[
 \boxed{
 \Delta\bar\phi
 =\frac{\operatorname{Cov}(w,\phi)}{\bar w}
 +\frac{\mathbb E[w\Delta\phi]}{\bar w}.
 }
 \tag{17}
\]

Here \(w\) is reproductive contribution, \(\Delta\phi\) is the mean trait change from a parent to its descendants, and \(\bar w=\mathbb E[w]\). Under short-term selection and additive genetic approximations, the Lande equation gives: [19]

\[
\boxed{
\Delta\overline{\boldsymbol\phi}\simeq\mathbf G_\phi\boldsymbol\beta.
}
\tag{18}
\]

The matrix \(\mathbf G_\phi\) is standing additive genetic covariance and \(\boldsymbol\beta\) the selection gradient. Directional measures of evolvability and response are: [17]

\[
 \mathsf{Ev}(\hat b)=\hat b^T\mathbf G_\phi\hat b,
 \qquad
 \cos\theta=\frac{\boldsymbol\beta^T\mathbf G_\phi\boldsymbol\beta}{\|\boldsymbol\beta\|\,\|\mathbf G_\phi\boldsymbol\beta\|}.
 \tag{19}
\]

The vector \(\hat b\) is a specified unit direction; \(\theta\) is the angle between the selection gradient and response vector when both are nonzero.

To connect population-level trait variation to cellular dynamics, interpret \(g\) here as locally continuous genetic parameters near a genotype. At a smooth, stable, nondegenerate equilibrium \(\mathcal F(z^*(g),g,e)=0\), hold environment and the specified history fixed, and set \(J=D_z\mathcal F\), \(K=D_g\mathcal F\). Differentiating the equilibrium condition yields \(J D_gz^*+K=0\), hence:

\[
\boxed{
\frac{\partial z^*}{\partial g}=-J^{-1}K.
}
\tag{20}
\]

Substituting \(y=\Psi(z,g,e)\) from (3) into the phenotype function gives the effective mapping \(\Pi(z,g,e)\). The chain rule yields:

\[
\boxed{
 L:=\frac{\partial\phi}{\partial g}=\Pi_g-\Pi_zJ^{-1}K.
}
\tag{21}
\]

A small genetic change \(\delta g\) therefore produces an approximate phenotypic change \(L\delta g\). The covariance of new mutational effects is:

\[
 M_\phi\simeq LM_gL^T.
\tag{22}
\]

The covariance of standing additive genetic parameters has a separate mapping:

\[
\mathbf G_\phi\simeq L C_g^{(A)}L^T.
\tag{23}
\]

Here \(M_g\) describes new mutational supply and \(C_g^{(A)}\) describes standing additive genetic covariance in parameter space. Equations (22) and (23) concern different genetic data. In specified coordinates with \(M_g=I\), take \(J=\operatorname{diag}(-10,-0.2)\), \(K=I\), \(\Pi_z=I\), and \(\Pi_g=0\). Then \(L=\operatorname{diag}(0.1,5)\) and \(M_\phi=\operatorname{diag}(0.01,25)\). The variance ratio is 2,500. More generally, if \(M_g=\sigma_\mu^2I\), the left singular vectors and singular values of \(L\) determine the directions and scales of phenotypic variation.

If a regulatory element provides a small selective advantage \(s_R\) only under stress, occurring for a fraction \(\pi_E\) of the relevant conditions, a simplified order-of-magnitude estimate is:

\[
 s_{\rm eff}\simeq\pi_Es_R,
 \qquad 2N_e|s_{\rm eff}|\sim 1
 \quad\text{(drift--selection scale)}
 \tag{24}
\]

Here \(N_e\) is effective population size. This estimate relates conditional effects to competition between selection and drift. [8]

**Identifying interaction matrices.** For any invertible \(S\), \((SJ)^{-1}(SK)=J^{-1}K\). Given sufficient state observability and independent perturbation directions, dynamic data can constrain \(J\), equilibrium displacements under directional genetic interventions can constrain \(B=-J^{-1}K\), and \(K=-JB\) connects the two. Phenotypic intervention data then test \(L\). Covariance data \(M_\phi=LM_gL^T\) alone generally admit multiple possible mappings \(L\). P2 therefore combines these different measurements. [20]

**A local critical-point illustration.** For \(\dot x=\mu+\alpha g-x^2\), on the stable branch at \(g=0,\mu>0\), \(x^*=\sqrt\mu\), \(\tau=1/(2\sqrt\mu)\), and \(\partial x^*/\partial g=\alpha\tau\). Near a saddle-node bifurcation, slower recovery may thus accompany increased sensitivity. This local result requires \(|\alpha\,\delta g|\ll\mu\). [43]

### A.4 A Minimal Closed Model for Simulation

Consider two genotypes \(g\in\{0,1\}\), a cellular state \(u_g\), and shared environment \(e\). Connect cellular dynamics, environmental feedback, and reproduction by:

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

Here \(\lambda_g>0\) is the internal dynamical rate, \(\kappa_g\) environmental sensitivity, \(r_0\) a baseline reproductive parameter, \(q\ge0\) the cost coefficient for deviation from \(u_{\rm opt}(e)\), and \(\chi_g\) an expression cost. After specifying initial states, parameters, and the inheritance kernel, equations (6)–(7) complete the simulation. At fixed environment, the condition for three equilibria is:

\[
 |\kappa_g e|<\frac{2\lambda_g}{3\sqrt3}.
 \tag{26}
\]

For instance, at \(e=0\), \(u_g=\pm1\) are stable equilibria with recovery rate \(2\lambda_g\). At fixed nonzero environment, changing \(\lambda_g\) may also shift the equilibria. The effective local recovery rate is \(\lambda_g(3(u_g^*)^2-1)\). This provides a simple stability testbed; stability of the full environmentally coupled system is determined by its complete dynamics.

## Appendix B. Glossary

| Term | Meaning in this article |
|---|---|
| Noncoding DNA | DNA sequences that do not directly encode proteins |
| Enhancer / shadow enhancer | Transcription-regulating elements; shadow enhancers have partly overlapping regulatory activities |
| Chromatin | Physical organization and state of DNA and associated proteins |
| Transposable element | A genomic sequence capable of movement or proliferation, or descended from such activity |
| Causal anchor | A point of influence producing a substantial, reproducible effect under specified interventions and readouts |
| Supporting effect | A relationship affecting the establishment, regulation, or maintenance of other effects |
| Phenotype | An observable or measurable biological trait |
| Basin of attraction | Initial states that converge to the same attracting state under specified dynamics |
| Critical slowing down | Increasing recovery time near certain transitions in stability |
| Channeling of variation | Differences in the direction and scale of phenotypic effects of genetic variation due to internal interactions |
| Niche construction | Organisms' alteration of their own or other organisms' surroundings |
| Evolvability | Capacity to generate heritable variation and respond to selection along specified directions |
| Reachability | States accessible under specified dynamics, conditions, and constraints, including the relevant timescales |

## Appendix C. Experimental Design and Research Hypotheses

The six hypotheses retain their original identifiers. Experiments should prespecify readout scales, genetic backgrounds, environments, effect thresholds, statistical power, and competing models; predictions should be tested on data not used to estimate the models.

| Hypothesis | Main prediction | Principal failure condition |
|---|---|---|
| **H1 Conditional regulation** | Perturbing a regulatory element changes stress-response curves or thresholds even at nearly matched baseline levels; rescue shifts outcomes toward wild type | No interaction or rescue under an adequately powered, well-calibrated test |
| **H2 Shadow-enhancer buffering** | Under matched means and controlled noise inputs, a two-enhancer configuration reduces output variation or failure rates | No predicted buffering difference in the defined regime |
| **H3 Shared-environment feedback** | Population frequencies affect environmental trajectories and invasion fitness; a coupled model improves out-of-sample prediction | Adding feedback does not improve predictions or predicts the wrong direction |
| **H4 Dynamical maintenance** | Removal of a candidate increases recovery time or abnormal-transition risk even when the mean is similar | The prespecified dynamic effect is absent |
| **H5 Composite TE modules** | Under specified complexity and cost conditions, the TE route shortens the first appearance time of a functional regulatory module | No advantage after matching deleterious load and insertion biases |
| **H6 Conditional effect of plasticity** | Plasticity can accelerate genetic adaptation under sharp thresholds and moderate costs, while slowing it in other prespecified regimes | Observed fast/slow direction contradicts the preregistered regime |

H5 requires comparisons of transposable-element and point-mutation pathways that account for insertion biases, deleterious burden, complexity, and repression costs. H6 has precedents in research on acceleration and shielding effects of plasticity. [44][45][46] P1–P3 in the main text are the priority research directions, corresponding to H2/H4, genetic-effect mapping, and H3, respectively. Failure to reproduce a specified effect under the prespecified conditions should restrict the associated model claim.

This study integrates existing biological cases and mathematical tools into a common model. The proposed joint experiments have not yet been conducted as part of this study. Its explanatory value will be assessed through comparison with existing theory and future experimental tests.

## References

- **[1]** ENCODE Project Consortium. (2012). *An integrated encyclopedia of DNA elements in the human genome*. **Nature**, 489, 57–74. https://doi.org/10.1038/nature11247
- **[2]** Graur, D., et al. (2013). *On the immortality of television sets: “Function” in the human genome according to the evolution-free gospel of ENCODE*. **Genome Biology and Evolution**, 5, 578–590. https://doi.org/10.1093/gbe/evt028
- **[3]** Doolittle, W. F. (2013). *Is junk DNA bunk? A critique of ENCODE*. **PNAS**, 110, 5294–5300. https://doi.org/10.1073/pnas.1221376110
- **[4]** Kellis, M., et al. (2014). *Defining functional DNA elements in the human genome*. **PNAS**, 111, 6131–6138. https://doi.org/10.1073/pnas.1318948111
- **[5]** Orgel, L. E., & Crick, F. H. C. (1980). *Selfish DNA: the ultimate parasite*. **Nature**, 284, 604–607. https://doi.org/10.1038/284604a0
- **[6]** Doolittle, W. F., & Sapienza, C. (1980). *Selfish genes, the phenotype paradigm and genome evolution*. **Nature**, 284, 601–603. https://doi.org/10.1038/284601a0
- **[7]** Deininger, P. L., & Batzer, M. A. (2002). *Mammalian retroelements*. **Genome Research**, 12, 1455–1465. https://doi.org/10.1101/gr.282402
- **[8]** Lynch, M. (2007). *The Origins of Genome Architecture*. **Sinauer Associates**. (A mutational-hazard/drift explanation of genome architecture; see also Lynch’s related 2007 work on genome evolution.)
- **[9]** Frankel, N., et al. (2010). *Phenotypic robustness conferred by apparently redundant transcriptional enhancers*. **Nature**, 466, 490–493. https://doi.org/10.1038/nature09158
- **[10]** Perry, M. W., Boettiger, A. N., Bothma, J. P., & Levine, M. (2010). *Shadow enhancers foster robustness of Drosophila gastrulation*. **Current Biology**, 20, 1562–1567. https://doi.org/10.1016/j.cub.2010.07.043
- **[11]** Boyle, E. A., Li, Y. I., & Pritchard, J. K. (2017). *An expanded view of complex traits: from polygenic to omnigenic*. **Cell**, 169, 1177–1186. https://doi.org/10.1016/j.cell.2017.05.038
- **[12]** Waters, C. K. (2007). *Causes that make a difference*. **The Journal of Philosophy**, 104, 551–579. https://doi.org/10.5840/jphil2007104111
- **[13]** Woodward, J. (2010). *Causation in biology: stability, specificity, and the choice of levels of explanation*. **Biology & Philosophy**, 25, 287–318. https://doi.org/10.1007/s10539-010-9200-z
- **[14]** Waymack, R., Fletcher, A., Enciso, G., & Wunderlich, Z. (2020). *Shadow enhancers can suppress input transcription factor noise through distinct regulatory logic*. **eLife**, 9, e59351. https://doi.org/10.7554/eLife.59351
- **[15]** Rutherford, S. L., & Lindquist, S. (1998). *Hsp90 as a capacitor for morphological evolution*. **Nature**, 396, 336–342. https://doi.org/10.1038/24550
- **[16]** Wagner, G. P., & Altenberg, L. (1996). *Complex adaptations and the evolution of evolvability*. **Evolution**, 50, 967–976. https://doi.org/10.1111/j.1558-5646.1996.tb02339.x
- **[17]** Hansen, T. F., & Houle, D. (2008). *Measuring and comparing evolvability and constraint in multivariate characters*. **Journal of Evolutionary Biology**, 21, 1201–1219. https://doi.org/10.1111/j.1420-9101.2008.01573.x
- **[18]** González-Forero, M. (2024). *A mathematical framework for evo-devo dynamics*. **Theoretical Population Biology**, 155, 24–50. https://doi.org/10.1016/j.tpb.2023.11.003
- **[19]** Lande, R. (1979). *Quantitative genetic analysis of multivariate evolution, applied to brain:body size allometry*. **Evolution**, 33, 402–416. https://doi.org/10.1111/j.1558-5646.1979.tb04694.x
- **[20]** Gross, T., & Blüthgen, N. (2020). *Identifiability and experimental design in perturbation studies*. **Bioinformatics**, 36 (Suppl. 1), i482–i489. https://doi.org/10.1093/bioinformatics/btaa404
- **[21]** Mi, S., et al. (2000). *Syncytin is a captive retroviral envelope protein involved in human placental morphogenesis*. **Nature**, 403, 785–789. https://doi.org/10.1038/35001608
- **[22]** Dupressoir, A., Lavialle, C., & Heidmann, T. (2012). *From ancestral infectious retroviruses to bona fide cellular genes: role of the captured syncytins in placentation*. **Placenta**, 33, 663–671. https://doi.org/10.1016/j.placenta.2012.05.005
- **[23]** Pastuzyn, E. D., et al. (2018). *The neuronal gene Arc encodes a repurposed retrotransposon Gag protein that mediates intercellular RNA transfer*. **Cell**, 172, 275–288.e18. https://doi.org/10.1016/j.cell.2017.12.024
- **[24]** Ashley, J., et al. (2018). *Retrovirus-like Gag protein Arc1 binds RNA and traffics across synaptic boutons*. **Cell**, 172, 262–274.e11. https://doi.org/10.1016/j.cell.2017.12.022
- **[25]** Chuong, E. B., Elde, N. C., & Feschotte, C. (2016). *Regulatory evolution of innate immunity through co-option of endogenous retroviruses*. **Science**, 351, 1083–1087. https://doi.org/10.1126/science.aad5497
- **[26]** Feschotte, C. (2008). *Transposable elements and the evolution of regulatory networks*. **Nature Reviews Genetics**, 9, 397–405. https://doi.org/10.1038/nrg2337
- **[27]** Sundaram, V., et al. (2014). *Widespread contribution of transposable elements to the innovation of gene regulatory networks*. **Genome Research**, 24, 1963–1976. https://doi.org/10.1101/gr.168872.113
- **[28]** Rosspopoff, O., Trono, D., & Feschotte, C. (2025). *Mix-and-match between transposable elements and zinc finger proteins fuels genic and regulatory innovation*. **Current Opinion in Genetics & Development**. https://doi.org/10.1016/j.gde.2025.102414
- **[29]** Otsuka, K., Sakashita, A., Maezawa, S., Schultz, R. M., & Namekawa, S. H. (2025). *KRAB zinc-finger proteins regulate endogenous retroviruses to sculpt germline transcriptomes and genome evolution*. **Genome Research**, 35, 417–431. https://doi.org/10.1101/gr.279924.124
- **[30]** de Souza, F. S. J., Franchini, L. F., & Rubinstein, M. (2013). *Exaptation of transposable elements into novel cis-regulatory elements: is the evidence always strong?* **Molecular Biology and Evolution**, 30, 1239–1251. https://doi.org/10.1093/molbev/mst045
- **[31]** Laland, K., Matthews, B., & Feldman, M. W. (2016). *An introduction to niche construction theory*. **Evolutionary Ecology**, 30, 191–202. https://doi.org/10.1007/s10682-016-9821-z
- **[32]** Matthews, B., Aebischer, T., Sullam, K. E., Lundsgaard-Hansen, B., & Seehausen, O. (2016). *Experimental evidence of an eco-evolutionary feedback during adaptive divergence*. **Current Biology**, 26, 483–489. https://doi.org/10.1016/j.cub.2015.11.070
- **[33]** Enattah, N. S., et al. (2002). *Identification of a variant associated with adult-type hypolactasia*. **Nature Genetics**, 30, 233–237. https://doi.org/10.1038/ng826
- **[34]** Tishkoff, S. A., et al. (2007). *Convergent adaptation of human lactase persistence in Africa and Europe*. **Nature Genetics**, 39, 31–40. https://doi.org/10.1038/ng1946
- **[35]** Brännström, Å., Johansson, J., & von Festenberg, N. (2013). *The Hitchhiker’s Guide to Adaptive Dynamics*. **Games**, 4, 304–328. https://doi.org/10.3390/g4030304
- **[36]** Waddington, C. H. (1953). *Genetic assimilation of an acquired character*. **Evolution**, 7, 118–126. https://doi.org/10.1111/j.1558-5646.1953.tb00070.x
- **[37]** West-Eberhard, M. J. (2005). *Phenotypic accommodation: adaptive innovation due to developmental plasticity*. **J Exp Zool B**, 304B, 610–618. https://doi.org/10.1002/jez.b.21071
- **[38]** Schlichting, C. D., & Wund, M. A. (2014). *Phenotypic plasticity and epigenetic marking: an assessment of evidence for genetic accommodation*. **Evolution**, 68, 656–672. https://doi.org/10.1111/evo.12348
- **[39]** Crispo, E. (2007). *The Baldwin effect and genetic assimilation: revisiting two mechanisms of evolutionary change mediated by phenotypic plasticity*. **Evolution**, 61, 2469–2479. https://pubmed.ncbi.nlm.nih.gov/17714500/
- **[40]** Lupiáñez, D. G., et al. (2015). *Disruptions of topological chromatin domains cause pathogenic rewiring of gene-enhancer interactions*. **Cell**, 161, 1012–1025. https://doi.org/10.1016/j.cell.2015.04.004
- **[41]** Ghavi-Helm, Y., et al. (2019). *Highly rearranged chromosomes reveal uncoupling between genome topology and gene expression*. **Nature Genetics**, 51, 1272–1282. https://doi.org/10.1038/s41588-019-0462-3
- **[42]** Price, G. R. (1970). *Selection and covariance*. **Nature**, 227, 520–521. https://doi.org/10.1038/227520a0
- **[43]** Scheffer, M., et al. (2009). *Early-warning signals for critical transitions*. **Nature**, 461, 53–59. https://doi.org/10.1038/nature08227
- **[44]** Hinton, G. E., & Nowlan, S. J. (1987). *How learning can guide evolution*. **Complex Systems**, 1, 495–502. https://www.complex-systems.com/abstracts/v01_i03_a06/
- **[45]** Ancel, L. W. (2000). *Undermining the Baldwin expediting effect: does phenotypic plasticity accelerate evolution?* **Theoretical Population Biology**, 58, 307–319. https://doi.org/10.1006/tpbi.2000.1484
- **[46]** Paenke, I., Sendhoff, B., & Kawecki, T. J. (2007). *Influence of plasticity and learning on evolution under directional selection*. **The American Naturalist**, 170, E47–E58. https://doi.org/10.1086/518952
