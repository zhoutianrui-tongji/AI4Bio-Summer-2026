# Week 3 Homework

## Part 1: Conceptual & Analytical Questions

# Q1. Paradigms of Spatial Niche Modeling: NCEM vs. CellSTIC

## Q1(a). NCEM

Node-centric Expression Modeling (NCEM) represents a tissue as a spatial graph:

$$
G=(V,E),
$$

where each node $v_i \in V$ corresponds to a cell, and edges represent spatial neighborhood relationships between cells. For example, two cells can be connected when their Euclidean distance is smaller than a predefined radius:

$$
A_{ij}=
\begin{cases}
1, & \left\|p_i-p_j\right\|_2 < r,\\
0, & \text{otherwise}.
\end{cases}
$$

Here, $p_i=(x_i,y_i)$ is the spatial coordinate of cell $i$.

The central objective of NCEM is to predict the gene expression state of a focal cell from both its own cell identity and the composition of its local spatial niche:

$$
\hat{\mathbf{y}}_i
=
f_{\theta}
\left(
c_i,
\mathcal{N}(i)
\right),
$$

where $c_i$ represents the cell type of cell $i$, $\mathcal{N}(i)$ represents its spatial neighborhood, and $\mathbf{y}_i$ is the observed gene expression vector.

The key idea is to test whether information about neighboring cells improves the prediction of the internal transcriptional state of the focal cell. NCEM models how the composition of the spatial niche is associated with changes in gene expression of individual cells.

This node-centric formulation allows NCEM to capture microenvironmental regulation without requiring every mechanism to be predefined as a known ligand-receptor pair. A neighborhood-associated expression change may arise from classical ligand-receptor signaling, direct membrane contact, extracellular matrix interactions, metabolites, mechanical signals, or other regulatory mechanisms.

Therefore, NCEM can identify regulatory effects that are independent of existing ligand-receptor databases. Conceptually, it changes the question from:

$$
\text{Which known ligand interacts with which known receptor?}
$$

to:

$$
\text{Which neighboring cell populations explain changes in the state of a focal cell?}
$$

This makes NCEM particularly useful for detecting non-classical and potentially previously unknown microenvironmental regulation.

---

## Q1(b). CellSTIC

CellSTIC approaches cell-cell communication at a different level of abstraction. Instead of presenting communication as a flat list of independent ligand-receptor pairs, it organizes spatial multi-omic communication evidence into a hierarchical semantic representation.

A conventional ligand-receptor analysis may produce a result such as:

```text
CXCL12 : CXCR4
CXCL9  : CXCR3
CCL5   : CCR5
IFNG   : IFNGR
TGFB1  : TGFBR
...
```

When hundreds or thousands of interactions are detected, this flat representation becomes difficult to interpret biologically.

A hierarchical representation can instead conceptually organize the information as:

```text
Communication program
    Immune recruitment
        Chemokine signaling
            CXCL12 : CXCR4
            CXCL9  : CXCR3
            CCL5   : CCR5

    Inflammatory response
        Interferon signaling
            IFNG : IFNGR
```

The biological interpretation can therefore be performed at several levels:

$$
\text{molecular interaction}
\rightarrow
\text{signaling module}
\rightarrow
\text{communication program}
\rightarrow
\text{tissue function}.
$$

This is especially useful for spatial multi-omic data because RNA, protein, chromatin, spatial organization, and other molecular signals may provide complementary evidence for the same biological communication program.

The conceptual distinction can be summarized as:

$$
\boxed{
\text{NCEM: neighborhood}
\rightarrow
\text{cell state}
}
$$

and

$$
\boxed{
\text{CellSTIC: molecular communication evidence}
\rightarrow
\text{structured biological programs}
}
$$

NCEM emphasizes predicting how the state of a receiver cell varies according to its local niche. CellSTIC emphasizes organizing complex communication evidence into biologically interpretable hierarchical programs.

---

# Q2. Non-Protein & Small-Molecule Signaling: CellPhoneDB v5 and MEBOCOST

Many signaling molecules, including neurotransmitters, lipids, steroid hormones, amino acids, and other metabolites, are not directly encoded as proteins. Therefore, scRNA-seq does not directly measure their abundance.

Instead, computational methods infer the capacity of a sender cell to produce and release these molecules from the expression of genes involved in metabolism and transport.

## CellPhoneDB v5

For a non-peptide ligand $M$, its biosynthetic pathway can be represented as:

$$
S
\xrightarrow{E_1}
M_1
\xrightarrow{E_2}
\dots
\xrightarrow{E_k}
M.
$$

CellPhoneDB v5 extends its interaction repository to non-peptidic ligands such as steroid hormones, neurotransmitters, and other small molecules. Because these ligands are not directly encoded by one transcript, the database links them to representative biosynthetic enzymes, often a bona fide enzyme close to the final biosynthetic step, and uses the expression of these enzymes as evidence that a sender cell has the capacity to produce the ligand. When transport machinery is known, transporter expression can provide additional evidence for extracellular availability.

Conceptually:

$$
\text{enzyme expression}
\approx
\text{capacity to synthesize the ligand}.
$$

The inferred ligand can then be matched with its corresponding receptor or sensor expressed by a potential receiver cell.

The important point is that this is an indirect inference. High expression of a biosynthetic enzyme suggests that a cell has the molecular machinery required to produce the metabolite, but it does not directly demonstrate its extracellular concentration.

## MEBOCOST

MEBOCOST explicitly models metabolite-mediated cell-cell communication by connecting:

$$
\text{metabolic enzymes}
+
\text{metabolic flux}
+
\text{metabolite sensors}.
$$

For a candidate metabolite $m$, MEBOCOST considers enzymes associated with producing and consuming reactions in potential sender cells, then evaluates the corresponding metabolite sensors in receiver cells. These sensors can include cell-surface receptors, transporters, and nuclear receptors. The default transcriptomic inference is qualitative rather than a direct quantitative measurement of metabolite abundance, and optional metabolic-flux information can further constrain secretion and uptake.

A simplified metabolite communication score can be written as:

$$
S_{AB}^{(m)}
=
\overline{E}_{A}^{(m)}
\times
\overline{R}_{B}^{(m)},
$$

where $\overline{E}_{A}^{(m)}$ represents the metabolic capacity associated with metabolite $m$ in sender population $A$, and $\overline{R}_{B}^{(m)}$ represents expression of the corresponding metabolite sensor in receiver population $B$.

The general logic is:

$$
\text{sender enzyme expression}
\rightarrow
\text{metabolite production}
\rightarrow
\text{metabolite export}
\rightarrow
\text{receiver sensor}.
$$

## Why metabolic enzymes and transporters are necessary

Metabolite abundance cannot be inferred from one gene in the same way that a protein ligand can be approximated from its encoding gene.

The extracellular availability of a metabolite depends on multiple processes:

$$
M_{\text{extracellular}}
\sim
\text{production}
-
\text{consumption}
+
\text{export}
-
\text{uptake}.
$$

Enzymes provide evidence for the production or consumption capacity of a metabolite.

Transporters provide evidence about whether the metabolite can be exported by sender cells or imported by receiver cells.

Therefore, metabolic enzymes and transporters provide the mechanistic bridge between transcript abundance and the inferred presence of a signaling metabolite.

A key limitation is that transcriptomics provides evidence for metabolic capacity rather than a direct measurement of metabolite concentration.

---

# Q3. Downstream Intracellular Cascades: CytoTalk

CytoTalk extends cell-cell communication analysis beyond ligand-receptor identification by reconstructing candidate intracellular signaling networks.

Its workflow can be summarized as:

$$
\text{sender intracellular network}
\rightarrow
\text{ligand-receptor interaction}
\rightarrow
\text{receiver intracellular network}.
$$

CytoTalk first constructs intracellular gene networks for two interacting cell types using single-cell transcriptomic data. Functional associations among genes are inferred using statistical dependence measures such as mutual information.

For two genes $g_a$ and $g_b$, mutual information can be written conceptually as:

$$
MI(g_a,g_b)
=
\sum_{x,y}
P(x,y)
\log
\frac{P(x,y)}
{P(x)P(y)}.
$$

A larger mutual information value indicates a stronger statistical dependency between the expression patterns of the two genes.

Known ligand-receptor interactions are then used to connect the two cell-type-specific intracellular networks, producing an integrated intercellular and intracellular network.

CytoTalk then applies the Prize-Collecting Steiner Forest (PCSF) algorithm to extract a compact signaling subnetwork.

Each candidate node $v$ is assigned a prize $p_v$ reflecting biological relevance, while each edge $e$ has a cost $c_e$ reflecting the penalty for including that connection.

The optimization can be represented conceptually as:

$$
F^*
=
\arg\max_F
\left[
\sum_{v\in F} p_v
-
\lambda
\sum_{e\in F} c_e
\right].
$$

The algorithm therefore attempts to include high-value genes while avoiding unnecessary or weakly supported edges.

The resulting signaling structure can look like:

```text
Ligand
   ↓
Receptor
   ↓
Signaling protein
   ↓
Regulatory protein
   ↓
Downstream target genes
```

This provides substantially more mechanistic information than stopping at:

```text
Ligand : Receptor
```

The main advantage of CytoTalk is that it can reconstruct candidate signaling pathways de novo from observed transcriptomic dependencies. This allows it to identify potential pathway crosstalk and intracellular routes that may not be represented by a single predefined canonical pathway.

---

# Part 2: Practical Tool Run & Result Analysis

# Q4. Hands-on Analysis with NCEM

## Q4.1 Tool selection

I selected **NCEM (Node-centric Expression Modeling)** for the Week 3 practical analysis.

NCEM represents a tissue as a spatial graph and estimates how the composition of a focal cell's neighborhood is associated with changes in that focal cell's internal state. This makes it suitable for the supplied spatial simulation because the simulation provides explicit spatial coordinates, a spatial edge list, cell-type labels, and response variables.

A key reason for choosing NCEM is that it is **database-independent**: it does not require every communication mechanism to be present in a curated ligand-receptor database. This is important for the supplied toy benchmark because several planted candidate pairs are synthetic causal pairs and are not conventional extracellular ligand-receptor interactions.

I followed the official linear-NCEM workflow and adapted the supplied simulation bundle to the AnnData input expected by NCEM.

---

## Q4.2 Dataset and preprocessing

The Week 3 toy simulation contains:

| Property | Value |
|---|---:|
| Spots | 400 |
| Genes | 8,192 |
| Cell types | 10 |
| Spots per cell type | 40 |
| Spatial edges | 1,520 |
| Candidate molecular pairs | 110 |
| Planted ground-truth molecular pairs | 10 |
| Expression non-zero entries | 13,480 |
| Expression density | 0.4114% |

The spatial graph is symmetric, with node degree between 2 and 4 and a median degree of 4.

The NCEM design matrix had shape:

```text
(400, 110)
```

corresponding to 10 index-cell-type terms and 100 directional index-cell-type × neighbor-cell-type terms. After applying the compatibility fix described below:

```text
Expected NCEM coupling terms: 100
Missing coupling terms: 0
```

Therefore, all 100 directional cell-type neighborhood coefficients were represented in the final NCEM design matrix.

---

## Q4.3 Environment and compatibility notes

The analysis was run in a dedicated Python 3.9 environment with NCEM 0.1.5.

The installed environment successfully loaded:

```text
Python 3.9.17
SciPy 1.9.1
Scanpy 1.9.6
NCEM 0.1.5
```

NCEM 0.1.5 required two small compatibility adjustments on the current server environment.

First, `ncem.tl` and `ncem.pl` were explicitly imported:

```python
from ncem.tl import linear_ncem
from ncem.pl import circular_rotated_labels
```

Second, recent pandas versions create boolean dummy variables with `pd.get_dummies()`. When passed to Patsy, these can be interpreted as categorical variables and produce coefficient names such as:

```text
index_CT0[True]:neighbor_CT0
```

whereas NCEM expects:

```text
index_CT0:neighbor_CT0
```

I therefore retained the NCEM design-matrix logic but explicitly converted the index-cell one-hot variables to numeric `float32` before Patsy constructed the design matrix.

The relevant compatibility code was:

```python
# NCEM 0.1.5 pandas compatibility
# =========================================================

def get_dmat_from_obs_numeric_compat(
    obs,
    obs_niche,
    formula,
    key_type,
):
    obs = obs.copy()

    obs[key_type] = pd.Categorical(
        obs[key_type].values,
        categories=np.sort(
            np.unique(
                obs[key_type].values
            )
        ),
    )

    obs_index_type = pd.get_dummies(
        obs[[key_type]],
        prefix=PREFIX_INDEX,
        prefix_sep="",
        columns=[key_type],
        drop_first=False,
    ).astype(np.float32)

    obs_niche_numeric = obs_niche.copy()
    obs_niche_numeric.columns = [
        PREFIX_NEIGHBOR + str(column)
        for column
        in obs_niche_numeric.columns
    ]

    obs_full = pd.concat(
        [
            obs,
            obs_index_type,
            obs_niche_numeric,
        ],
        axis=1,
    )

    dmat_raw = patsy.dmatrix(
        formula,
        obs_full,
    )

    return pd.DataFrame(
        np.asarray(dmat_raw),
        index=obs.index,
        columns=dmat_raw.design_info.column_names,
    )


ncem_linear_backend.get_dmat_from_obs = (
    get_dmat_from_obs_numeric_compat
)
```

This changes only the data type of the dummy variables and does not introduce any ground-truth labels into the NCEM fit.

---

## Q4.4 Main running script

The expression matrix was reconstructed from the supplied CSR arrays and combined with coordinates, cell types, and the provided spatial graph:

```python
# Build AnnData and run linear NCEM
# =========================================================

X_csr = sp.csr_matrix(
    (
        arrays["expression_data"],
        arrays["expression_indices"],
        arrays["expression_indptr"],
    ),
    shape=tuple(
        arrays["expression_shape"]
        .astype(np.int64)
        .tolist()
    ),
)

coordinates = arrays["coordinates"].astype(
    np.float32
)

cell_type_ids = arrays[
    "baseline_cell_types"
].astype(np.int64)

edge_index = arrays[
    "edge_index"
].astype(np.int64)

spatial_graph = sp.csr_matrix(
    (
        np.ones(
            edge_index.shape[1],
            dtype=np.float32,
        ),
        (
            edge_index[0],
            edge_index[1],
        ),
    ),
    shape=(
        X_csr.shape[0],
        X_csr.shape[0],
    ),
)

obs = pd.DataFrame(
    index=[
        f"spot_{i:04d}"
        for i
        in range(X_csr.shape[0])
    ]
)

obs["cell_type"] = pd.Categorical(
    [
        f"CT{x}"
        for x
        in cell_type_ids
    ]
)

adata_expr = ad.AnnData(
    X=X_csr.toarray().astype(
        np.float64
    ),
    obs=obs,
    var=pd.DataFrame(
        index=np.asarray(
            metadata["gene_ids"],
            dtype=str,
        )
    ),
)

adata_expr.obsm["spatial"] = coordinates
adata_expr.obsp[
    "spatial_connectivities"
] = spatial_graph

linear_ncem(
    adata=adata_expr,
    key_type="cell_type",
    key_graph="spatial_connectivities",
    formula="~0",
)
```

Runtime and peak resident memory were monitored around the NCEM call with `time.perf_counter()` and `psutil.Process(...).memory_info().rss`.

---

## Q4.5 Runtime and memory usage

The actual full expression-level NCEM run used:

| Metric | Result |
|---|---:|
| Runtime | **23.438 s** |
| Baseline RSS | 0.725 GB |
| Peak RSS | **2.890 GB** |
| Incremental peak RSS | 2.164 GB |
| Spots | 400 |
| Genes | 8,192 |
| Spatial edges | 1,520 |

A smaller response-state NCEM analysis using the 10 supplied simulated response dimensions required approximately **0.155 s** and **0.957 GB** peak RSS.

---

## Q4.6 Why I used effect-size ranking rather than the raw NCEM Wald FDR

The full gene-expression matrix is extremely sparse: only 0.4114% of entries are non-zero. During the gene-level Wald test, NCEM produced warnings from its Fisher-information calculation:

```text
RuntimeWarning: divide by zero encountered in divide
RuntimeWarning: invalid value encountered in divide
```

Some coefficients with essentially zero effect magnitude were consequently assigned implausibly small FDR values. I therefore did not use the unstable gene-level FDR ranking for the final biological interpretation.

Instead, I used the supplied `y_observed` matrix as **simulated response-state features** and fit the same linear NCEM model to these 10 response dimensions.

For a directional cell-type coupling from sender type $s$ to receiver type $r$, NCEM yields a coefficient vector:

$$
\boldsymbol{\beta}_{s\rightarrow r}
=
(
\beta_1,\beta_2,\dots,\beta_{10}
).
$$

I ranked the directional couplings using the L2 magnitude:

$$
S_{s\rightarrow r}
=
\left\|
\boldsymbol{\beta}_{s\rightarrow r}
\right\|_2.
$$

Ground-truth labels were used only after ranking for benchmark evaluation.

---

## Q4.7 Response-state NCEM results

There were 100 possible directional cell-type couplings, of which 10 were planted ground-truth directions.

The response-state NCEM effect-size ranking achieved:

| Metric | Result |
|---|---:|
| AUROC | **0.9356** |
| AUPRC | **0.5200** |
| Precision@5 | 0.40 |
| Recall@5 | 0.20 |
| Precision@10 | 0.40 |
| Recall@10 | 0.40 |
| Precision@20 | **0.50** |
| Recall@20 | **1.00** |

Because only 10 of 100 directional couplings are positive, the positive-class prevalence is 0.10. The AUPRC of 0.520 is therefore substantially above this prevalence baseline.

Most importantly, **all 10 planted directional communication edges were recovered within the top 20 NCEM effect-size predictions**.

The planted directions and their ranks were:

| Planted coupling | Rank |
|---|---:|
| CT1 → CT2 | 1 |
| CT0 → CT1 | 4 |
| CT4 → CT5 | 6 |
| CT5 → CT6 | 8 |
| CT8 → CT9 | 11 |
| CT7 → CT8 | 13 |
| CT9 → CT0 | 15 |
| CT2 → CT3 | 16 |
| CT6 → CT7 | 18 |
| CT3 → CT4 | 20 |

Several high-ranking false positives were reverse directions of true neighboring relationships, for example CT5 → CT4, CT3 → CT2, CT2 → CT1, CT6 → CT5, and CT7 → CT6.

This is biologically and statistically informative. The supplied spatial graph is undirected and symmetric, so a strong local association between two neighboring cell types does not by itself identify causal direction. NCEM captures neighborhood-dependent receiver states, but spatial association alone cannot guarantee sender-to-receiver causality.

### Figure 1. Response-state NCEM effect-size ranking

![Ranking results](response-state.png)

The stars indicate planted ground-truth directional couplings. All 10 ground-truth directions occur within the top 20 predictions.

---

## Q4.8 Molecular-pair ranking on the supplied candidate family

NCEM itself primarily returns **cell-type neighborhood effects**, not a built-in ranking of arbitrary molecular pairs. The Week 3 simulation additionally provides 110 candidate molecular pairs and defines a signal transform:

$$
s(x)
=
\operatorname{clip}
\left(
\frac{x-0.25}{1-0.25},
0,
1
\right).
$$

To identify top molecular pairs, I therefore performed a separate **simulation-aware candidate-pair validation**.

For candidate pair $k$ on a spatial sender-receiver edge $(i,j)$, I calculated:

$$
a_{ij}^{(k)}
=
s(L_{ik})
\times
s(R_{jk}),
$$

and ranked each candidate by its mean activity over the appropriate spatial sender-receiver stratum:

$$
Score_k
=
\frac{1}{|E_k|}
\sum_{(i,j)\in E_k}
a_{ij}^{(k)}.
$$

Importantly, `is_ground_truth` was not used to calculate this score. Ground-truth labels were used only afterward to evaluate the ranking.

The activity calculation reproduced the supplied simulation activity ledger with a maximum absolute error of approximately:

$$
1.99\times10^{-8},
$$

confirming that the score was implemented consistently with the simulation definition.

The molecular-pair ranking achieved:

| Metric | Result |
|---|---:|
| AUROC | **1.0000** |
| AUPRC | **1.0000** |
| Precision@10 | **1.0000** |
| Recall@10 | **1.0000** |

The top 10 molecular pairs were:

| Rank | Sender | Receiver | Molecular pair | Mean activity |
|---:|---|---|---|---:|
| 1 | CT1 | CT2 | **KIR2DS5 → NOC3L** | 0.080974 |
| 2 | CT6 | CT7 | **BAX → NR1H3** | 0.080257 |
| 3 | CT9 | CT0 | **ZAP70 → HSPB6** | 0.078550 |
| 4 | CT0 | CT1 | **TG → EP400** | 0.077242 |
| 5 | CT4 | CT5 | **WDR62 → CD160** | 0.074850 |
| 6 | CT2 | CT3 | **FAM168B → NUP93** | 0.071455 |
| 7 | CT8 | CT9 | **SEMA4A → LANCL1** | 0.065689 |
| 8 | CT3 | CT4 | **SFTPB → CLDN16** | 0.064777 |
| 9 | CT7 | CT8 | **PCBD1 → CNOT2** | 0.060844 |
| 10 | CT5 | CT6 | **ATP6V1C2 → TTC23** | 0.060172 |

All 10 were planted ground-truth molecular pairs.

This perfect pair-level benchmark should **not** be reported as an NCEM AUROC of 1.0. It is an auxiliary validation using the candidate family and activity definition supplied by the simulation.

### Figure 2. Candidate molecular-pair activity ranking

![Ranking results](molecular-pairs.png)

The top portion of the ranking is dominated by the 10 planted causal molecular pairs.

---

## Q4.9 Main interpretation

The practical analysis gives two complementary results.

First, the **native NCEM response-state analysis** recovered the planted directional cell-type topology well at the ranking level:

$$
AUROC=0.9356,
\qquad
AUPRC=0.5200,
$$

and all 10 planted communication directions appeared in the top 20 predictions.

Second, the **simulation-aware molecular-pair analysis** perfectly separated the 10 planted pairs from the 100 background candidates:

$$
AUROC=AUPRC=1.0.
$$

The two analyses answer different questions:

```text
NCEM:
Which neighboring cell types are associated with changes
in the receiver state?

Candidate-pair validation:
Which supplied molecular pairs show the strongest
spatial sender-receiver activity?
```

This distinction is important because NCEM is designed to detect neighborhood effects without requiring a predefined ligand-receptor database. It should not be described as directly ranking all arbitrary molecular pairs out of the box.

Another important result is that several reverse-direction cell-type couplings ranked highly. Since the spatial graph is symmetric, this demonstrates a general limitation of observational spatial CCI inference: **spatial proximity and predictive association do not by themselves prove causal directionality**.

---

## Q4.10 What can be done after obtaining top-ranked interactions?

After identifying the strongest cell-type couplings and molecular-pair candidates, I would perform several downstream analyses.

### 1. Link candidate communication to receiver-state changes

For a candidate signal:

$$
L_i
\rightarrow
R_j
\rightarrow
TF_j
\rightarrow
TargetGenes_j,
$$

I would test whether the receiver state is consistent with activation of the proposed downstream pathway.

This can be evaluated using transcription-factor activity, pathway enrichment, gene-set scoring, or a downstream network model such as NicheNet-like target prediction or CytoTalk-like intracellular network reconstruction.

### 2. Spatial validation

For spatial data, the candidate sender and receiver should be tested for local co-occurrence and distance dependence.

For example:

$$
P(
\text{receiver response}
\mid
\text{sender nearby}
)
$$

can be compared with:

$$
P(
\text{receiver response}
\mid
\text{sender absent}
).
$$

A communication hypothesis becomes more convincing when the receiver response decays with distance in a biologically plausible manner.

### 3. Compare biological conditions

The same coupling can be compared across control versus disease, developmental time points, treatment groups, or anatomical regions.

A useful quantity is:

$$
\Delta S_k
=
S_k^{condition\,2}
-
S_k^{condition\,1}.
$$

### 4. Multi-omic validation

Predicted signaling can be strengthened by measuring receptor protein abundance, transcription-factor activity, chromatin accessibility, phosphoproteomics, or metabolomics.

### 5. Perturbation experiments

The strongest candidates could be tested using ligand neutralization, receptor inhibition, CRISPR perturbation, targeted knockdown, or exogenous ligand stimulation.

The most convincing validation would show that perturbing the predicted sender signal changes the predicted receiver state.

---

## Q4.11 Functions I would like future CCI tools to provide

The main function I would like is **explicit causal or counterfactual perturbation at cell-pair resolution**.

Most current CCI tools answer questions such as:

```text
Is this interaction expressed?
Is it spatially enriched?
Is it statistically associated with this cell-type pair?
```

I would like a model to additionally estimate:

```text
How much would the receiver state change
if this specific communication were removed?
```

For interaction $k$:

$$
\hat{\mathbf{y}}_j
=
f(
CCI_k=\text{observed}
),
$$

and after virtual ablation:

$$
\hat{\mathbf{y}}_j^{(-k)}
=
f(
CCI_k=0
).
$$

A counterfactual importance score could be:

$$
I_k^{CF}
=
D
\left(
\hat{\mathbf{y}}_j,
\hat{\mathbf{y}}_j^{(-k)}
\right).
$$

This would help distinguish a merely co-expressed or spatially associated interaction from one that the model predicts to be functionally important.

I would also like future CCI tools to provide:

- uncertainty estimates for each cell-pair-specific interaction;
- explicit directionality diagnostics;
- multi-scale distance kernels for contact versus diffusible signaling;
- native integration of proteins, metabolites, chromatin and transcriptomics;
- condition-specific differential CCI testing;
- propagation from extracellular interaction to intracellular pathways and cell-fate changes;
- GPU-scalable inference for millions of cells;
- interpretable virtual perturbation at the level of a ligand-receptor pair, metabolite-sensor pair, or other molecular mechanism.

These additions would make CCI inference more useful for generating mechanistic and experimentally testable hypotheses.

---


# Part 3: Open-Ended AI Design Challenge

# Q5. Modeling Multi-Scale Microenvironmental Programs

## Q5.1 Proposed model

I propose a **Spatial Communication Graph Network (SCGN)** for modeling how local spatial environments and specific molecular interactions influence cell-state transitions.

The model contains the following components:

```text
Cell or spot molecular profiles
            ↓
Spatial graph construction
            ↓
CCI-specific edge features
            ↓
Graph message passing
            ↓
Cell-state transition prediction
            ↓
CCI importance and virtual perturbation
```

The tissue is represented as a graph:

$$
G=(V,E),
$$

where each node is a cell for single-cell spatial technologies or a spot for lower-resolution technologies such as Visium.

---

## Q5.2 Representing spatial coordinates

For cell $i$, its physical coordinate is:

$$
p_i=(x_i,y_i).
$$

Using only absolute coordinates may make the model sensitive to tissue translation. Therefore, relative coordinates are more useful for representing relationships between cells.

For two cells $i$ and $j$:

$$
\Delta p_{ij}
=
p_j-p_i
=
(\Delta x_{ij},\Delta y_{ij}).
$$

Their Euclidean distance is:

$$
d_{ij}
=
\|p_i-p_j\|_2.
$$

Distance can be transformed using radial basis functions:

$$
\phi_k(d_{ij})
=
\exp
\left[
-\gamma_k
(d_{ij}-\mu_k)^2
\right].
$$

The complete spatial edge representation can then be defined as:

$$
s_{ij}
=
[
\Delta x_{ij},
\Delta y_{ij},
d_{ij},
\phi_1(d_{ij}),
\dots,
\phi_K(d_{ij})
].
$$

This representation allows the model to distinguish very short-range interactions, such as direct cell contact, from longer-range soluble signaling.

---

## Q5.3 Constructing the spatial graph

I would avoid a fully connected graph because most distant cells are unlikely to communicate directly.

Edges can be constructed using a distance threshold:

$$
E
=
\{
(i,j):
d_{ij}<r
\},
$$

or a spatial $k$-nearest-neighbor graph:

$$
j\in\mathcal{N}_k(i).
$$

For $N$ cells and $k$ neighbors per cell:

$$
|E|
\approx
kN,
$$

instead of:

$$
|E|
\approx
N^2
$$

for a fully connected graph.

This substantially reduces computation.

---

## Q5.4 Initial node representation

For each cell $i$, the molecular state can be encoded as:

$$
h_i^{(0)}
=
f_{\text{enc}}
\left(
x_i,
c_i
\right),
$$

where $x_i$ is the gene-expression profile and $c_i$ can include additional information such as cell type, developmental stage, protein abundance, or chromatin state.

A practical implementation would first compress high-dimensional expression:

$$
z_i
=
MLP(x_i),
$$

or:

$$
z_i
=
Encoder(x_i).
$$

The compressed vector $z_i$ is then used as the graph node representation.

---

## Q5.5 Representing specific cell-cell interactions

The model explicitly places candidate communication mechanisms on graph edges.

For ligand $L_k$ and receptor $R_k$, define:

$$
CCI_{ij}^{(k)}
=
L_{ik}
R_{jk}
K_k(d_{ij}),
$$

where:

$$
K_k(d)
=
\exp
\left(
-\frac{d}{\sigma_k}
\right).
$$

Here:

- $L_{ik}$ is ligand expression in sender cell $i$.
- $R_{jk}$ is receptor expression in receiver cell $j$.
- $K_k(d_{ij})$ describes distance-dependent attenuation.

This produces a cell-pair-specific communication score rather than only a cell-type-average score.

---

## Q5.6 Metabolite-protein communication

The same framework can model metabolite signaling.

For metabolite $m$, sender metabolic capacity can be estimated as:

$$
M_i^{(m)}
=
f_m
\left(
E_i^{(m)},
T_i^{(m)}
\right),
$$

where $E_i^{(m)}$ represents expression of relevant metabolic enzymes and $T_i^{(m)}$ represents transporter expression.

The edge-level communication score becomes:

$$
CCI_{ij}^{(m)}
=
M_i^{(m)}
S_j^{(m)}
K_m(d_{ij}),
$$

where $S_j^{(m)}$ is the corresponding receptor, transporter, or nuclear receptor activity in the receiver.

---

## Q5.7 Other interaction modalities

The same representation can be generalized to other molecular interaction classes.

For an RNA-RBP communication hypothesis, an extracellular transport mechanism must first be biologically plausible, for example extracellular-vesicle-mediated RNA transfer. Under that condition, a conceptual score could be:

$$
CCI_{ij}^{RNA}
=
RNA_i
\times
RBP_j
\times
T_{ij}^{RNA}
\times
K(d_{ij}),
$$

where $T_{ij}^{RNA}$ represents evidence for extracellular RNA packaging, transport, or uptake. Without such evidence, intracellular RNA-RBP co-expression should not be interpreted as intercellular communication.

For direct membrane-protein interactions:

$$
CCI_{ij}^{contact}
=
P_i
\times
Q_j
\times
K_{\text{contact}}(d_{ij}),
$$

where $K_{\text{contact}}$ should decay rapidly with distance.

Each spatial edge can therefore contain a communication feature vector:

$$
e_{ij}
=
[
CCI_{ij}^{(1)},
CCI_{ij}^{(2)},
\dots,
CCI_{ij}^{(K)},
s_{ij}
].
$$

---

## Q5.8 Integrating spatial information using message passing

For every neighboring sender cell $j$ and receiver cell $i$, the model calculates a message:

$$
m_{ji}^{(l)}
=
\alpha_{ji}^{(l)}
W^{(l)}
h_j^{(l)}.
$$

The edge weight can be learned from the states of both cells, their spatial relationship, and their candidate molecular interactions:

$$
\alpha_{ji}^{(l)}
=
\operatorname{softmax}_{j\in\mathcal{N}(i)}
\left[
f_{\theta}
\left(
h_i^{(l)},
h_j^{(l)},
s_{ji},
CCI_{ji}
\right)
\right].
$$

Messages are aggregated as:

$$
m_i^{(l)}
=
\sum_{j\in\mathcal{N}(i)}
m_{ji}^{(l)}.
$$

The receiver cell representation is updated as:

$$
h_i^{(l+1)}
=
h_i^{(l)}
+
f_{\text{update}}
\left(
h_i^{(l)},
m_i^{(l)}
\right).
$$

After several graph layers, the representation of cell $i$ contains information from its local microenvironment.

---

## Q5.9 Predicting cell-state transitions

If developmental time-course data are available, the model can predict the future state of a cell:

$$
\hat{z}_i^{t+1}
=
Decoder
\left(
h_i^{(L)}
\right).
$$

A training objective can be:

$$
\mathcal{L}_{\text{transition}}
=
\sum_i
\left\|
z_i^{t+1}
-
\hat{z}_i^{t+1}
\right\|_2^2.
$$

If directly matched future states are unavailable, the prediction target can instead be pseudotime, developmental stage, lineage probability, or a low-dimensional cellular-state representation.

For pseudotime:

$$
\hat{\tau}_i
=
f_{\tau}
\left(
h_i^{(L)}
\right),
$$

with loss:

$$
\mathcal{L}_{\tau}
=
\sum_i
(
\tau_i-\hat{\tau}_i
)^2.
$$

---

## Q5.10 Quantifying the importance of a specific CCI

Using attention weights alone as biological importance is insufficient because a large attention value does not necessarily imply that an interaction has a large effect on model prediction.

Therefore, I would introduce an explicit interaction gate.

For communication $k$ from cell $j$ to cell $i$:

$$
g_{ji,k}
=
\sigma
\left[
f_k
\left(
h_j,
h_i,
CCI_{ji,k},
s_{ji}
\right)
\right].
$$

The message becomes:

$$
m_{ji}
=
\sum_k
g_{ji,k}
m_{ji,k}.
$$

The learned gate provides one measure of CCI relevance.

I would additionally perform a **counterfactual perturbation**.

For interaction $k$, set:

$$
g_{ji,k}=0
$$

and recompute the prediction.

The perturbation importance can be defined as:

$$
I_{ji,k}^{CF}
=
D
\left(
\hat{y}_i,
\hat{y}_i^{(-k)}
\right),
$$

where $D$ may be Euclidean distance, KL divergence, or change in predicted cell-fate probability.

For example:

$$
I_{ji,k}^{CF}
=
\left|
P(
Fate=A
)
-
P(
Fate=A\mid CCI_k=0
)
\right|.
$$

A large value indicates that removing the interaction strongly changes the predicted receiver state.

The final CCI importance score can therefore combine:

$$
Importance_{ji,k}
=
g_{ji,k}
\times
I_{ji,k}^{CF}.
$$

This provides both a learned interaction strength and a model-based perturbation effect.

---

## Q5.11 Single-cell resolution

For technologies such as MERFISH, Xenium, CosMx, or seqFISH, each node can directly represent one cell:

$$
node_i=cell_i.
$$

The model can therefore output:

$$
CCI_{ij,k}
$$

for a specific sender cell $i$, receiver cell $j$, and molecular interaction $k$.

This provides finer resolution than cell-type-averaged CCI analysis:

$$
Cell_i
\xrightarrow{CCI_k}
Cell_j.
$$

Cell-type-level communication can still be obtained by aggregation:

$$
CCI_{A\rightarrow B,k}
=
\frac{1}
{|E_{AB}|}
\sum_{
(i,j)\in E_{AB}
}
CCI_{ij,k}.
$$

Thus, the method retains cell-level information while allowing conventional population-level summaries.

---

## Q5.12 Visium spot resolution

For low-resolution Visium data, each node represents a spot:

$$
node_i=spot_i.
$$

Because each spot may contain multiple cell types, the node representation can include a cell-type composition vector:

$$
c_i=
[
c_{i1},
c_{i2},
\dots,
c_{iM}
],
$$

where $c_{ia}$ is the proportion of cell type $a$ in spot $i$.

Communication between two spots can then be decomposed as:

$$
CCI_{ij,k}^{spot}
=
\sum_{a=1}^{M}
\sum_{b=1}^{M}
c_{ia}
c_{jb}
CCI_{ij,k}^{a\rightarrow b}.
$$

For example:

```text
Spot 1
    70% macrophage
    30% fibroblast

Spot 2
    60% epithelial
    40% T cell
```

The model can conceptually decompose communication into:

```text
macrophage → epithelial
macrophage → T cell
fibroblast → epithelial
fibroblast → T cell
```

within the same spot pair.

---

## Q5.13 Multi-scale spatial modeling

Biological communication occurs over different spatial ranges.

Direct-contact signaling may occur over only a few micrometers, while secreted cytokines or metabolites may act over larger distances.

I would therefore construct multiple spatial graphs:

$$
G_{\text{short}},
\quad
G_{\text{medium}},
\quad
G_{\text{long}}.
$$

Their characteristic radii satisfy:

$$
r_{\text{short}}
<
r_{\text{medium}}
<
r_{\text{long}}.
$$

Each spatial scale produces a message:

$$
m_i^{short},
\quad
m_i^{medium},
\quad
m_i^{long}.
$$

The model then learns their relative contributions:

$$
m_i
=
\beta_s m_i^{short}
+
\beta_m m_i^{medium}
+
\beta_l m_i^{long}.
$$

This directly represents multi-scale microenvironmental regulation.

---

## Q5.14 Making the model computationally efficient

A naive implementation could require comparison of every pair of cells:

$$
O(N^2).
$$

For modern spatial datasets containing hundreds of thousands or millions of cells, this is computationally impractical.

### 1. Sparse spatial graph

Only nearby cells are connected:

$$
O(N^2)
\rightarrow
O(kN).
$$

If $k=20$, each cell communicates with approximately 20 spatial neighbors.

### 2. Mini-batch neighborhood sampling

Instead of loading the entire graph at every optimization step, a batch of target cells and their local neighborhoods can be sampled.

For batch size $B$:

$$
O(Nk)
\rightarrow
O(Bk)
$$

per training step.

### 3. Spatial graph partitioning

Large tissues can be divided into overlapping spatial patches:

```text
Tissue
    Patch 1
    Patch 2
    Patch 3
    ...
```

Cells close to patch boundaries can be included in overlapping regions so that local communication is preserved.

### 4. Vectorized CCI computation

Nested Python loops should be avoided:

```python
for sender in cells:
    for receiver in cells:
        for interaction in interactions:
            ...
```

For $E$ spatial edges and $K$ candidate interactions, ligand and receptor values can instead be gathered into tensors:

$$
L\in\mathbb{R}^{E\times K}
$$

and:

$$
R\in\mathbb{R}^{E\times K}.
$$

All candidate interactions can then be computed simultaneously:

$$
CCI
=
L
\odot
R
\odot
K(D).
$$

This allows efficient GPU execution.

### 5. Mixed precision

Suitable network operations can use BF16 or FP16 to reduce GPU memory consumption and increase throughput.

### 6. Precompute static quantities

Spatial distances, neighbor indices, and fixed ligand-receptor mappings do not change during training and should be calculated only once.

### 7. Candidate interaction filtering

Candidate interactions with negligible ligand or receptor expression can be removed before model training.

Similarly, distant cell pairs can be excluded when:

$$
K(d_{ij})\approx0.
$$

This substantially reduces the number of edge features that must be processed.

---

## Q5.15 Overall architecture

The complete framework can be summarized as:

```text
Gene expression / multi-omics
            +
      Spatial coordinates
            ↓
      Cell or spot nodes
            ↓
       Sparse spatial graph
            ↓
 Ligand-receptor / metabolite /
 RNA-RBP / contact edge features
            ↓
 Multi-scale CCI-aware graph network
            ↓
     Cell-state representation
            ↓
 Developmental transition prediction
            ↓
 CCI gate + virtual perturbation
            ↓
 Cell-pair-specific CCI importance
```

Mathematically:

$$
\boxed{
\text{molecular state}
+
\text{spatial geometry}
+
\text{candidate CCI}
\rightarrow
\text{receiver state}
}
$$

and the importance of a particular interaction can be evaluated as:

$$
\boxed{
Importance
=
\text{learned CCI gate}
\times
\text{counterfactual prediction change}
}
$$

The main advantages of this design are that it preserves cell or spot resolution, directly incorporates spatial geometry, supports multiple communication modalities, and provides an explicit mechanism to rank communication events according to their contribution to predicted cell-state transitions.

---

# References

1. Fischer DS, Schaar AC, Theis FJ. *Modeling intercellular communication in tissues using spatial graphs of cells*. **Nature Biotechnology** 41, 332–336 (2023). DOI: 10.1038/s41587-022-01467-z.
2. Wang S, Wang J, Wang J, Yuan Z, Xu Y. *Decoding Hierarchical Cell-Cell Communication in Spatial Multi-Omics with CellSTIC*. **bioRxiv** 2026.05.27.728114 (2026). DOI: 10.64898/2026.05.27.728114.
3. Troulé K, Petryszak R, Cakir B, et al. *CellPhoneDB v5: inferring cell-cell communication from single-cell multiomics data*. **Nature Protocols** 20, 3412–3440 (2025). DOI: 10.1038/s41596-024-01137-1.
4. Zheng R, Zhang Y, Tsuji T, Tseng YH, Chen K. *MEBOCOST maps metabolite-mediated intercellular communications using single-cell RNA-seq*. **Nucleic Acids Research** 53, gkaf569 (2025). DOI: 10.1093/nar/gkaf569.
5. Hu Y, Peng T, Gao L, Tan K. *CytoTalk: De novo construction of signal transduction networks using single-cell transcriptomic data*. **Science Advances** 7, eabf1356 (2021). DOI: 10.1126/sciadv.abf1356.

