# Repositories — context corpus

This folder is a **read-only** reference corpus. Every `.txt` file
here is a flat dump of an upstream repository or webpage, kept
locally so downstream code can be grepped against canonical
implementations without round-tripping to the internet. **Never edit
these files.** If a snapshot is stale, replace the whole file with a
fresh dump using the same filename, so existing greps in the
codebase keep working.

Listed alphabetically below. Where a repo corresponds to a paper in
[`papers/`](papers/), the paper is linked. Where the file is a
fresh dump of a public GitHub repo, the upstream URL is linked.

## Overview table

Line counts are approximate snapshot sizes and may change on refresh.

| File | Lines | GitHub | Paper | What it gives us |
|------|-------|--------|-------|------------------|
| `CARTE.txt` | 11,088 | [soda-inria/carte](https://github.com/soda-inria/carte) | [paper](papers/2024/07_Kim_et_al._CARTE_Pretraining_and_Transfer_for_Tabular_Learning.pdf) | Knowledge-pretrained row graphs, estimators and preprocessing |
| [KumoTabular.txt](repositories/KumoTabular.txt) | 99,012 | [official source](https://github.com/NVIDIA/structured-data-models) | [NVIDIA Kumo Tabular](SUMMARIES.md#nvidia-kumo-tabular) | Tabular encoder, row-level predictor, synthetic prior and training recipes. |
| `LimiX.txt` | 33,854 | [limix-ldm-ai/LimiX](https://github.com/limix-ldm-ai/LimiX) | [paper](papers/2025/11_Zhang_et_al._LimiX_Unleashing_Structured_Data_Modeling_Capability_for_Generalist_Intelligence.pdf) | Versioned LimiX family inference, encoders and configuration |
| `TabPFNInsurance.txt` | 7,527 | [B-Deprez/tabpfn-insurance](https://github.com/B-Deprez/tabpfn-insurance) | [paper](papers/2026/10_Deprez_et_al._Is_TabPFN_the_Silver_Bullet_for_Insurance_Pricing.pdf) | Insurance experiment source and actuarial comparison methods |
| `RelArena.txt` | 40,449 | [PriorLabs/relarena](https://github.com/PriorLabs/relarena) | [Hayler 2026](papers/2026/10_Hayler_et_al._Advancing_Open_and_Reproducible_Relational_Learning_RelArena_alpha_TabPFN_Rel_and_RPI.pdf) | RelArena-α relational benchmark harness: one data state, nested temporal splits, model/system tuning contracts, re-implemented RelBench v1 baselines (GraphSAGE, RelGNN, RelGT, RDBLearn, RT-PluRel) and the RPI task interface. |
| `TabPFN-Rel.txt` | 4,210 | [PriorLabs/tabpfn-rel](https://github.com/PriorLabs/tabpfn-rel) | [Hayler 2026](papers/2026/10_Hayler_et_al._Advancing_Open_and_Reproducible_Relational_Learning_RelArena_alpha_TabPFN_Rel_and_RPI.pdf) | TabPFN-Rel: deep feature synthesis into one table, then TabPFN-3/3.5 in context, with recency-pool context selection, calendar/history-lag/text extras and depth-only tuning. |
| `CausalPFN.txt` | 7,400 | [vdblm/CausalPFN](https://github.com/vdblm/CausalPFN) | [Balazadeh Meresht 2025](papers/2025/12_Balazadeh_Meresht_et_al._CausalPFN_Amortized_Causal_Effect_Estimation_via_In_Context_Learning.pdf) | Amortised causal-effect ICL: the `CausalEstimator` API and the transformer head. Inference/estimation only — no prior generator. Filtered to code (upstream carries ~175 MB of benchmark data). |
| `Huggingface TabPFN.txt` | 256 | [tabpfn_2_5](https://huggingface.co/Prior-Labs/tabpfn_2_5), [tabpfn_2_6](https://huggingface.co/Prior-Labs/tabpfn_2_6) | [Hollmann 2025](papers/2025/01_Hollmann_et_al._Accurate_predictions_on_small_data_with_a_tabular_foundation_model.pdf), [Grinsztajn 2026](papers/2026/02_Grinsztajn_et_al._TabPFN_2.5_Advancing_the_State_of_the_Art_in_Tabular_Foundation_Models.pdf) | Primary citation source for checkpoint provenance (synthetic vs. real-finetuned, layer counts, intended limits, licence). |
| `LoCalPFN.txt` | 1,714 | [layer6ai-labs/LoCalPFN](https://github.com/layer6ai-labs/LoCalPFN) | [Thomas 2024](papers/2024/12_Thomas_et_al._Retrieval_Fine_Tuning_for_In_Context_Tabular_Models.pdf) | The retrieval + fine-tuning recipe in ~8 files: `methods/ftknn.py` (LoCalPFN) and `methods/pfknn.py` (TabPFN-kNN). The only k-NN-context implementation in this folder. **No LICENSE upstream** — read, don't redistribute. |
| `NanoTabICL.txt` | 663 | [soda-inria/nanotabicl](https://github.com/soda-inria/nanotabicl) | [Qu 2026](papers/2026/09_Qu_et_al._TabICLv2_A_better_faster_scalable_and_open_tabular_foundation_model.pdf) | TabICLv2's minimal release: `model.py` + `prior.py` only. The shortest readable path to a complete TFM — architecture and prior in two files. |
| `NanoTabPFN.txt` | 1,103 | [automl/nanoTabPFN](https://github.com/automl/nanoTabPFN) | [Pfefferle 2025](papers/2025/12_Pfefferle_et_al._nanoTabPFN_A_Lightweight_and_Educational_Reimplementation_of_TabPFN.pdf) | Cleanest end-to-end reference of a PFN training loop; the structural template to copy. |
| `On Finetuning Tabular Foundation Models.txt` | 97,610 | [yandex-research/tabpfn-finetuning](https://github.com/yandex-research/tabpfn-finetuning) | [Rubachev 2025](papers/2025/06_Rubachev_et_al._On_Finetuning_Tabular_Foundation_Models_1.pdf) | Yandex research repo for TabPFNv2 full/PEFT finetuning: experiment configs, reports, LoRA utilities, vendored TabPFN changes, and practical LR/early-stopping recipes. |
| `PFNS.txt` | 29,819 | [SamuelGabriel/PFNs](https://github.com/SamuelGabriel/PFNs) | [Müller 2021](papers/2021/12_Muller_et_al._Transformers_Can_Do_Bayesian_Inference.pdf) | Implementations of every encoder step that runs *inside* every TabPFN forward pass (NaN handling, normalisation, …). Delimits what an upstream preprocessing step should *not* duplicate. |
| `PFNs4BO.txt` | 7,455 | [automl/PFNs4BO](https://github.com/automl/PFNs4BO) | [Müller 2023](papers/2023/05_Muller_et_al._PFNs4BO_In_Context_Learning_for_Bayesian_Optimization.pdf) | PFN-as-Bayesian-optimisation surrogate. Tangential to tabular prediction; relevant only for PFN-as-BO-surrogate work. |
| `TabForestPFN.txt` | 35,420 | [FelixdenBreejen/TabForestPFN](https://github.com/FelixdenBreejen/TabForestPFN) | [den Breejen 2024](papers/2025/01_den_Breejen_et_al._Fine_tuned_In_Context_Learning_Transformers_are_Excellent_Tabular_Data_Classifiers.pdf) | The **forest/tree prior generators** (`synthetic_generator_forest.py`, `_tabpfn.py`, `_cuts.py`, `_mix.py`) plus pretrain/finetune trainers. Dead upstream since 2024-05; filtered to code from a 1.36 GB repo. |
| `TabICL.txt` | 36,495 | [soda-inria/tabicl](https://github.com/soda-inria/tabicl) | [Qu 2025](papers/2025/05_Qu_et_al._TabICL_A_Tabular_Foundation_Model_for_In_Context_Learning_on_Large_Data.pdf), [Qu 2026](papers/2026/09_Qu_et_al._TabICLv2_A_better_faster_scalable_and_open_tabular_foundation_model.pdf) | **The most valuable dump here after `TabPFN .txt`.** The only *fully open* competitive TFM: complete synthetic prior generator (`prior/`, `prior/graph_lib/`), pretraining loop with the **Muon optimiser** (`train/_muon.py`), the 3-stage curriculum scripts for v1 **and** v2, finetuning, forecasting and SHAP extensions. |
| [PluRel.txt](repositories/PluRel.txt) | 21,098 | [official source](https://github.com/stanford-star/plurel) | [PluRel](SUMMARIES.md#plurel-synthetic-data) | Generator for schemas, primary–foreign key connectivity and column values. |
| [RelationalTransformer.txt](repositories/RelationalTransformer.txt) | 15,408 | [official source](https://github.com/stanford-star/relational-transformer) | [RT-J](SUMMARIES.md#rt-j-large) | Relational transformer, retrieval and evaluation, with synthetic-pretraining and real-data continuation examples. |
| `TabDPT.txt` | 4,867 | [layer6ai-labs/TabDPT-inference](https://github.com/layer6ai-labs/TabDPT-inference) | [Ma 2026](papers/2026/01_Ma_et_al._TabDPT_Scaling_Tabular_Foundation_Models_on_Real_Data.pdf) | Inference code for the real-data-only competitor to TabPFN. Comparison baseline. |
| `TabPFN .txt` | 133,791 | [PriorLabs/tabPFN](https://github.com/PriorLabs/tabPFN) | [Hollmann 2023](papers/2023/09_Hollmann_et_al._TabPFN_A_Transformer_That_Solves_Small_Tabular_Classification_Problems_in_a_Second.pdf), [Hollmann 2025](papers/2025/01_Hollmann_et_al._Accurate_predictions_on_small_data_with_a_tabular_foundation_model.pdf), [Grinsztajn 2026](papers/2026/02_Grinsztajn_et_al._TabPFN_2.5_Advancing_the_State_of_the_Art_in_Tabular_Foundation_Models.pdf) | Canonical sklearn-style API, all checkpoint metadata, the multi-table finetuning machinery (`get_preprocessed_dataset_chunks`, `DatasetCollectionWithPreprocessing`, `FinetunedTabPFN*`). Primary code reference for training/finetuning work. |
| `TabPFN Client.txt` | 39,386 | [PriorLabs/tabpfn-client](https://github.com/PriorLabs/tabpfn-client) | — | Hosted-API HTTP client. Irrelevant to self-hosted training; only for benchmarking the hosted API. |
| `TabPFN Docs.txt` | 37,658 | [official Markdown export](https://docs.priorlabs.ai/llms-full.txt) | — | The docs.priorlabs.ai source. Documents *intent* of every config knob; faster to grep than the implementation in `TabPFN .txt`. |
| `TabPFN Drift-Resilient.txt` | 138,752 | [automl/Drift-Resilient_TabPFN](https://github.com/automl/Drift-Resilient_TabPFN) | [Helli 2024](papers/2024/11_Helli_et_al._Drift_Resilient_TabPFN_In_Context_Learning_Temporal_Distribution_Shifts_on_Tabular_Data_1.pdf) | The reference implementation for drift-aware training-time augmentation. |
| `TabPFN Extensions.txt` | 27,744 | [PriorLabs/tabpfn-extensions](https://github.com/PriorLabs/tabpfn-extensions) | — | `AutoTabPFN` post-hoc ensembling, RF-PFN, embeddings, HPO. Source of evaluation baselines. |
| `TabPFN V2 Finetuning.txt` | 5,437 | [PriorLabs/TabPFN/examples](https://github.com/PriorLabs/TabPFN/tree/main/examples) | [Rubachev 2025](papers/2025/06_Rubachev_et_al._On_Finetuning_Tabular_Foundation_Models_1.pdf) | The `finetune_classifier.py` and `finetune_regressor.py` reference scripts built on the official `FinetunedTabPFN*` wrappers. |
| `TabSTAR.txt` | 17,150 | [alanarazi7/TabSTAR](https://github.com/alanarazi7/TabSTAR) | [Arazi 2025](papers/2025/12_Arazi_et_al._TabSTAR_A_Tabular_Foundation_Model_for_Tabular_Data_with_Text_Fields.pdf) | Text-aware TFM, end to end: `pretraining/` (`pretrainer.py`, `unfreezing.py`), `training/` (`lora.py`, `checkpoint_averaging.py`), `preprocessing/verbalize.py`, and baseline adapters for tabpfnv2/tabicl/tabdpt/carte. Default branch is `master`; 401 metadata stubs excluded. |
| `TabPFN Wide.txt` | 2,279,474 | [not-a-feature/TabPFN-Wide](https://github.com/not-a-feature/TabPFN-Wide) | [Kolberg 2026](papers/2026/03_Kolberg_et_al._TabPFN_Wide_Continued_Pre_Training_for_Extreme_Feature_Counts.pdf) | Continued-pretraining for extreme-feature-count regimes via a feature-widening prior (it argues *against* feature reduction, and uses FeatureAgglomeration only as a baseline). Gitignored (~366 MB); regenerate locally. |
| `TabTune.txt` | 536,033 | [Lexsi-Labs/TabTune](https://github.com/Lexsi-Labs/TabTune) | [Tanna 2025](papers/2025/12_Tanna_et_al._TabTune_A_Unified_Library_for_Inference_and_Fine_Tuning_Tabular_Foundation_Models.pdf) | Shared estimator interface, model adapters, training strategies and examples for comparing frozen inference with full updates and LoRA. |
| `TFM Finetuning.txt` | 59,694 | [hujuDev/tfm-finetuning](https://github.com/hujuDev/tfm-finetuning) | [Hulha and Möllers 2026](SUMMARIES.md#when-does-fine) | Matched frozen and fine-tuned runs, preprocessing protocols and checkpoint selection. |
| `Test-Time Compute for Tabular Foundation Models.txt` | 17,152 | [kanghui-learning/test-time-compute-for-tabular-foundation-models](https://github.com/kanghui-learning/test-time-compute-for-tabular-foundation-models) | [Ning 2026](papers/2026/10_Ning_et_al._Test_Time_Compute_for_Tabular_Foundation_Models_Mechanisms_Gains_and_Limits.pdf) | DiagScale/full-FT adapters, configuration aggregation and attention-guided retrieval for TabPFN-3, TabICLv2 and TabFM; evaluation protocol, experiment configs, pinned-backbone patches and installer. |
| `TILE.txt` | 2,676 | [soda-inria/tile](https://github.com/soda-inria/tile) | [Lefebvre 2026](papers/2026/10_Lefebvre_et_al._TILE_Bridging_LLMs_and_Table_Foundation_Models_for_Tabular_Learning_with_Strings.pdf) | Row serialization, truncated-LLM cell extraction, per-column PCA, target-encoding by-pass and table learners; source-only BSD-3-Clause snapshot. |
| `TransformersCanDoBayesianInference.txt` | 12,325 | [automl/TransformersCanDoBayesianInference](https://github.com/automl/TransformersCanDoBayesianInference) | [Müller 2021](papers/2021/12_Muller_et_al._Transformers_Can_Do_Bayesian_Inference.pdf) | The original (unmaintained) code release of the 2021 PFN paper. Historical; useful for explaining what a PFN is. |
| [WeightedPFN.txt](repositories/WeightedPFN.txt) | 1,146 | [official source](https://github.com/xiajunwen1007/WeightedPFN) | [paper](SUMMARIES.md#tabular-foundation-models) | WeightedPFN implementation |
| [RoFE.txt](repositories/RoFE.txt) | 6,457 | [official source](https://github.com/yihao-qiao/RoFE) | [paper](SUMMARIES.md#rofe-rotated-frozen) | Rotated frozen embeddings |

## Which implementations are in TabTune?

The wrapper carries model code in 38 subdirectories of `tabtune/models/`. Search for `FILE: tabtune/models/<model>/` in `TabTune.txt` to find the version used by the wrapper. Counts below cover the files included in this snapshot. A directory can contain adapters or shared components as well as model implementations.

| Model directory | Files | Model directory | Files |
|---|---:|---|---:|
| `TimeSeries/` | 25 | `regression/` | 46 |
| `causilo/` | 112 | `t0/` | 29 |
| `chakrats/` | 23 | `tababax/` | 32 |
| `chronos/` | 32 | `tabdpt/` | 11 |
| `contexttab/` | 14 | `tabfm/` | 8 |
| `exaone/` | 27 | `tabicl/` | 30 |
| `firepfn/` | 102 | `tabiclv2/` | 36 |
| `iltm/` | 13 | `tabldm/` | 29 |
| `inpriora/` | 38 | `tabpfn/` | 40 |
| `kumo/` | 113 | `tabpfnv26/` | 102 |
| `lightpfn/` | 20 | `tabpfnv3/` | 117 |
| `limix/` | 6 | `tabpfnv35/` | 93 |
| `limixv2/` | 39 | `time_moe/` | 5 |
| `mitra/` | 6 | `timesfm3/` | 10 |
| `nori/` | 36 | `timestral/` | 10 |
| `orion_bix/` | 33 | `tirex/` | 16 |
| `orion_msp/` | 30 | `tirex2/` | 26 |
| `orionmsp_v15/` | 29 | `toto/` | 23 |
| `predictlm/` | 8 | `xrfm/` | 16 |

Use the model authors’ repository to establish which features shipped in a particular release. A wrapper can modify preprocessing, defaults or checkpoint selection. The wrapper is the relevant source when reproducing its benchmark.

## Layout

This file lives at the repo root; the dumps live in
[`repositories/`](repositories/) — 34 flat `.txt` files, one per
upstream source, named exactly as in the table above (`TabPFN .txt`
keeps its intentional trailing space). Line counts are in the table;
the only file not tracked by git is `TabPFN Wide.txt` (~366 MB,
gitignored — regenerate with `python scripts/dumps/refresh_repositories.py`).

### VSC infrastructure reference

VSC documentation, HPC usage guides and Slurm examples now live in the separate
[VSC Library](https://github.com/andreasgoethals/VSC_Library). Consuming projects
can mount it as `vsc-library/` and keep their own operating instructions in
`docs/VSC.md`. This corpus remains strictly about tabular foundation models.

---

<a id="tfm-finetuning"></a>

## `TFM Finetuning.txt`

Hulha and Möllers (2026), [*When Does Fine-Tuning Help Tabular Foundation Models?*](SUMMARIES.md#when-does-fine), link this [benchmark repository](https://github.com/hujuDev/tfm-finetuning/tree/fe8f893bbf10be434a474f5bc2223389d94c74e5). The snapshot retains the MIT license and third-party notices. It covers the benchmark, independently of the earlier Rubachev implementation in `On Finetuning Tabular Foundation Models.txt`.

1. In `configs/experiments/overview_baseline.yaml`, select the shared preprocessing route to follow the paper. The configuration also offers native preprocessing and lists three seeds.
2. In `src/tfm_finetuning/finetuning/training/checkpoints.py`, `select_checkpoint_path` chooses the latest available epoch in final mode and otherwise falls back to `select_best_checkpoint_path`. Check which epoch files survived before interpreting a final-versus-best comparison.
3. In `src/tfm_finetuning/plots/overview/checkpoint_selection.py`, `plot_checkpoint_selection` displays the epochs selected for individual datasets. This helps distinguish a weak early improvement from a substantial gain lost later in training.

## `KumoTabular.txt`

Qu et al. (2026), [*NVIDIA Kumo Tabular*](SUMMARIES.md#nvidia-kumo-tabular), compare training recipes and model architectures. In the [reviewed source](https://github.com/NVIDIA/structured-data-models/tree/2054038a3c9f83537459b1b58fe1b8091f5b92cc), the attention interface lives in `sdm/_attention/backends/base.py`. Follow `examples/tabular/compile.py` for the compilation example and `benchmark/tabular/compile.py` for the timing protocol. A compiled latency figure depends on which backend, precision and input shape the measurement used.

## `Huggingface TabPFN.txt`

**Upstream:** HuggingFace model cards for
[`Prior-Labs/tabpfn_2_5`](https://huggingface.co/Prior-Labs/tabpfn_2_5)
and
[`Prior-Labs/tabpfn_2_6`](https://huggingface.co/Prior-Labs/tabpfn_2_6).

**Related papers:**
[2025 — Hollmann et al. — Accurate predictions on small data with a tabular foundation model](papers/2025/01_Hollmann_et_al._Accurate_predictions_on_small_data_with_a_tabular_foundation_model.pdf),
[2026 — Grinsztajn et al. — TabPFN-2.5](papers/2026/02_Grinsztajn_et_al._TabPFN_2.5_Advancing_the_State_of_the_Art_in_Tabular_Foundation_Models.pdf).

**What it is.** Concatenation of the public HuggingFace model-card
READMEs for `Prior-Labs/tabpfn_2_5` and `Prior-Labs/tabpfn_2_6` (the
source URLs are written out as comments inside the file). Each card
is included twice in the dump (with and without `# Source:` headers);
the content is identical and any grep against the file will still
hit.

**Why it matters here.** The model cards are the *primary published
source* for which checkpoint is real-finetuned vs. synthetic-only,
the layer counts (v2.5 = 18–24, v2.6 = 24), the licence terms, and
the citation. Consuming projects that maintain a checkpoint
inventory should cross-check every fact against this file.

**Contents in detail.**

- **YAML front matter** — licence (`tabpfn-2.5-license-v1.1` /
  `tabpfn-2.6-license-v1.0`), pipeline tag, gated-access fields,
  thematic tags including `finance`.
- **Model overview** — TabPFN-2.x = transformer-based foundation
  model, in-context learning, single forward pass.
- **Architecture** — v2.5: "TabPFNv2-like alternating attention with
  18-24 layers"; v2.6: "TabPFNv2-like alternating attention with 24
  layers".
- **Training data and priors** —
  - v2.5: "TabPFN-2.5: trained purely on synthetic tabular tasks /
    Real-TabPFN-2.5: continued pre-training on real-world datasets
    (for details please see Appendix C.1 of the model tech report)."
  - v2.6: "TabPFN-2.6 is trained purely on synthetic tabular tasks."
    (No real-finetuned variant. Decisive evidence that v2.6 default
    *is* the synthetic-only base.)
- **The complete v2.5 checkpoint catalogue** with one-line
  descriptions per checkpoint, identical to the catalogue inside
  `TabPFN .txt` (grep `tabpfn-v2.5-classifier-v2.5_large-features-L`).
  The 🌍 emoji marks the real-finetuned variants. v2.6 has only the
  `_default` checkpoints listed.
- **Intended use / limitations** — ≤ 50,000 samples and ≤ 2,000
  features; not for unstructured data.
- **Licensing** — research-only with an enterprise option for
  commercial use.

**When to grep this file:** when you need a primary citation for any
checkpoint provenance claim (v2.5/v2.6, real vs synthetic, intended
sample/feature limits). For pipeline implementation, prefer
`TabPFN .txt` (more detailed) or `TabPFN Docs.txt` (more recent
prose).

---

## `NanoTabPFN.txt`

**Upstream:** [github.com/automl/nanoTabPFN](https://github.com/automl/nanoTabPFN).

**Related paper:**
[2025 — Pfefferle et al. — nanoTabPFN: A Lightweight and Educational Reimplementation of TabPFN](papers/2025/12_Pfefferle_et_al._nanoTabPFN_A_Lightweight_and_Educational_Reimplementation_of_TabPFN.pdf).

**What it is.** A minimal reference implementation of TabPFN — the
"how-it-works-in-under-1000-lines" educational version, trimmed of
the production package's ergonomics (sklearn API surface, ensembles,
distributed training, autocast handling, multiple checkpoints) so
that the *core training and inference loop* is visible at a glance.

**Why it is the highest-signal file in this folder:** Real-TabPFN's
source is not public, so the closest available thing to a
continued-pretraining loop readable end-to-end in a few hundred lines
lives here.

**Contents in detail:**

- **Data loading and preprocessing.** Defines
  `get_feature_preprocessor(X)` which fits a `ColumnTransformer` that
  separates numerical from categorical columns by checking, for each
  column, whether `pd.to_numeric(errors='coerce').notna().sum()`
  equals the non-NaN count. Numerical columns get coerced to numeric
  arrays; categoricals get an `OrdinalEncoder(handle_unknown=
  'use_encoded_value', unknown_value=np.nan)`. Constant columns (≤ 1
  unique non-NaN value) are dropped. This is the *minimum* feature
  preprocessing TabPFN inputs need, and it defines the
  minimum any downstream preprocessing step must match.
- **`get_openml_datasets(...)`** — illustrates the OpenML download
  path for evaluation (TabArena task IDs hardcoded), with stratified
  subsampling via `train_test_split(stratify=y)`.
- **Model definition (`NanoTabPFNModel`).** The full TabPFN-style
  alternating-attention transformer in pure PyTorch: alternating
  attention "between samples" and "between features" within the same
  layer, plus a target embedding head.
  `forward(src, train_test_split_index)` shows exactly how the
  context-vs-query split is consumed: the model sees one tensor of
  shape `(B, N, F)` and an integer index that says "rows
  [0:split_idx) are context with labels, rows [split_idx:] are query
  with masked labels".
- **Training loop (grep `AdamWScheduleFree`).** The pretraining loop
  in 70 lines: `schedulefree.AdamWScheduleFree`, learning rate `4e-3`,
  cross-entropy loss reshaped to `(B*N_query, n_classes)`,
  gradient-norm clip at `1.0`, periodic eval. This is the structural
  reference for a from-scratch PFN training loop.
- **`PriorDumpDataLoader`.** Loads pre-baked
  synthetic prior datasets from an HDF5 file. Fields:
  `X (B, N_max, F_max)`, `y (B, N_max)`, `num_features`,
  `num_datapoints`, `single_eval_pos` (= train/test split index),
  `max_num_classes`. Padding-aware: each batch slices to the
  per-batch max feature count and max sequence length. **Reference
  format only** — a pipeline that reads real tables directly can
  assemble the same `(X_context, y_context, X_query, y_query)` quadruple
  on the fly instead of pre-baking a prior dump.

**When to grep this file:** any time you need the "what does the
training loop actually look like" answer — model `forward`
semantics, loss shape, gradient handling, optimizer setup, batch
layout.

---

## `On Finetuning Tabular Foundation Models.txt`

**Upstream:** [github.com/yandex-research/tabpfn-finetuning](https://github.com/yandex-research/tabpfn-finetuning).

**Related paper:**
[2025 - Rubachev et al. - On Finetuning Tabular Foundation Models](papers/2025/06_Rubachev_et_al._On_Finetuning_Tabular_Foundation_Models_1.pdf).

**Refresh provenance (2026-10-20).** Upstream commit
[`c3ce0f74b850`](https://github.com/yandex-research/tabpfn-finetuning/tree/c3ce0f74b8501de2c5f52abe2c03f5b4b382c628)
still contains the experiment configurations and all **342 `report.json`
reports**. The earlier archive warning incorrectly attributed their absence
from some refreshes to an upstream deletion. The installed scraper converts
ordered ignore rules into a set, making upstream's negated `exp/` rules
nondeterministic. The refresh mapping now selects source, configurations and
reports explicitly while excluding data and weights. Normal maintenance
refreshes this snapshot; the shrink guard remains enabled.

**What it is.** A Yandex Research code dump for the Rubachev et al.
TabPFNv2 finetuning study. It is much larger than the Prior Labs
example scripts because it includes experiment grids, tuned configs,
result reports, RTDL-style data/model utilities, LoRA utilities, and
a vendored/modified TabPFN implementation.

**Why it matters here.** The paper's main practical conclusion is
that full finetuning is the strongest and simplest TabPFNv2
adaptation baseline: it converges quickly, tends to beat PEFT
variants, and can be run on datasets up to roughly 50K rows on an
80GB GPU. The mechanism result: finetuning improves the alignment between test-row query
representations and in-context training-row key representations, so
attention weights better track target similarity. This repo is the best public source for the LR grid, patience,
prediction length, and A100 memory assumptions behind single-dataset
gradient adaptation.

**Two facts that frame comparisons against it:** (1) the 342 archived
``report.json`` grid runs inspected below are full-FT runs, but the
**paper also reports LoRA and other partial/PEFT ablations**. Do not turn
the contents of that one result directory into a claim that the paper did
not evaluate LoRA. (2) each run adapts to one target table. Multi-dataset
corpus continued pretraining is Garg et al.'s Real-TabPFN setting, not
Rubachev's experimental design.

**Contents in detail:**

- **`FILE: README.md`** - unreadable in the current dump: gitingest
  hit a `charmap` codec error, so only the error line remains. Read
  project-overview / setup claims from the paper PDF
  (arXiv `2506.08982`), not from this dump.
- **`FILE: pyproject.toml`** - Python pinned to
  `==3.11.11`, with CUDA 12.4 extras and dependencies including
  PyTorch, CatBoost, XGBoost, Optuna, RTDL utilities, and `loralib`.
- **`exp/full-finetune/*/*.toml`** - reproducible experiment grids.
  The adult config calls
  `bin.tabpfnv2_finetune.main`, uses `n_trials = 10`, brute-force
  learning rates from about `5e-6` to `5e-4`, `batch_size = 1`,
  `epoch_size = 10`, `seq_len_pred = 1024`, and
  `finetune_mode = "full"`.
- **`report.json` / `summary.json` blocks** - practical run reports:
  A100-SXM4-80GB hardware, roughly 7.2M or 11.1M trainable
  parameters depending on the config, early-stopped best steps, and
  zero-shot vs. finetuned metrics.
- **`lib/data.py`** - expects arrays such as `X_num.npy`,
  `X_bin.npy`, `X_cat.npy`, `Y.npy`, and
  `split-default/{train,val,test}_idx.npy`. Useful when designing
  adapters between a custom cache format and RTDL-style loaders.
- **`lib/deep.py`** - RTDL numerical embedding utilities such as
  piecewise-linear embeddings, one-hot helpers, optimization helpers,
  and parameter-count utilities.
- **`FILE: lib/tabpfn/lora_utils.py`** - LoRA injection
  helpers for TabPFN internals, including replacements for MHA,
  linear layers, and embeddings. The local reference for benchmarking LoRA against full continued
  pretraining.
- **`FILE: lib/tabpfn/preprocessing.py`** - vendored
  TabPFN preprocessing configs (`none`, `numeric`, `onehot`,
  `ordinal`, `ordinal_shuffled`, etc.) and the package-level feature
  preprocessing choices.

**Verified config facts (aggregated across all 342 `report.json` runs,
2026-06-23).** These are the *reference* values a downstream project
should calibrate against, not adopt blindly:

| Knob | Reference value (all 342 runs) |
|------|--------------------------------|
| optimizer | AdamW |
| **weight_decay** | **0.0** |
| LR | tuned 5e-6…5e-4, median ~3.9e-5 |
| LR schedule | **none (constant)** |
| **L2-SP / anchor** | **not used** |
| batch_size | 1 |
| epoch policy | `n_epochs=-1` + early stop (patience 16) |
| ensemble/step | clf 2 / **reg 8** (official wrappers) |
| loss | CE (clf) / bar-dist NLL (reg) |
The main optimization lesson from this repository is that Rubachev uses
`weight_decay=0.0`; stacking decay-to-origin on an L2-SP anchor would be a
separate, untested regularization choice. **This says nothing about Garg's
AdamW weight decay, which the Real-TabPFN paper does not report.** Garg
does explicitly use L2-SP λ=0.003, warmup→cosine, and LR 3e-7. Keep the
two papers separate. (The README body is unrecoverable from this dump — a
`charmap` codec error replaced it — so prose claims must be read from the
PDF, not this `.txt`.)

**Important caveat.** The dump references
`bin.tabpfnv2_finetune.main`, but this `.txt` snapshot contains no
`FILE: bin/...` sections. Use it as a high-signal reference for
configs, results, LoRA/vendored TabPFN changes, and paper-grounded
hyperparameters; do not assume the local dump is a complete runnable
clone.

**When to grep this file:** when choosing single-dataset finetuning
hyperparameters, comparing full finetuning vs. LoRA/prefix variants,
or checking how Rubachev et al. structure their data arrays, tuning
reports, and TabPFNv2 internals.

---

## `PFNS.txt`

**Upstream:** [github.com/SamuelGabriel/PFNs](https://github.com/SamuelGabriel/PFNs)
(formerly `automl/PFNs`; the old slug no longer resolves directly).

**Related papers:**
[2021 — Müller et al. — Transformers Can Do Bayesian Inference](papers/2021/12_Muller_et_al._Transformers_Can_Do_Bayesian_Inference.pdf)
(the foundational PFN framework that this code implements).

**What it is.** The full Prior-Labs `PFNs` repo — the underlying
"Prior-fitted Network" framework that TabPFN is built on top of.
Contains the canonical implementations of the *internal* encoder
steps that run inside every TabPFN forward pass.

**Why it matters here:** it delimits what an upstream preprocessing step
should *not* duplicate. The model already handles a lot of preprocessing
internally; a pipeline that does it a second time either wastes work
or (worse) double-transforms features in ways that drift the
distribution off the model's training prior.

**Contents in detail:**

- **Encoder-step composition.** Shows how the
  standard TabPFN-2.x model assembles its input encoder as a
  sequence:
  - `NanHandlingEncoderStep` — handles missing values (emits an
    explicit indicator and replaces NaN with a learned default).
  - `LinearInputEncoderStep` — linear projection of features into
    embedding space.
  - `VariableNumFeaturesEncoderStep` — pads/shuffles the feature
    dimension so a model trained on F-max features can ingest any
    F ≤ F-max.
  - `ConstantNormalizationInputEncoderStep` and
    `InputNormalizationEncoderStep` — per-column normalisation
    fitted on the *context* rows only and applied to query rows.
- **Each encoder step's full implementation** (grep the class
  names):
  - `LinearInputEncoderStep`.
  - `ConstantNormalizationInputEncoderStep`.
  - `NanHandlingEncoderStep`: replaces `NaN` with
    `nan_indicator`, `+inf` with `inf_indicator`, `-inf` with
    `neg_inf_indicator`, then concatenates a binary "was-this-NaN"
    flag along the feature dimension. Confirms that replacing ±inf with NaN
    upstream is consistent with the model's own handling.
  - `VariableNumFeaturesEncoderStep`.
  - `InputNormalizationEncoderStep` — per-column mean/std
    computed on the context split only.
- **Standalone preprocessing transforms** (grep `PowerTransformer`) that
  run *before* the model, as ensemble members at inference time:
  `PowerTransformer(method='yeo-johnson')` /
  `PowerTransformer(method='box-cox')` /
  `QuantileTransformer(output_distribution='normal')` /
  `RobustScaler(unit_variance=True)`. **These are inference-time
  ensemble preprocessing, not training-time preprocessing.**

**When to grep this file:** to confirm whether something is the
model's internal job or the pipeline's job; to look up what the
encoder steps actually do to NaNs / infs / constants; to see the
canonical ensemble of preprocessing options at inference.

---

## `PFNs4BO.txt`

**Upstream:** Same repo as PFNs (BO branch /
[github.com/automl/PFNs4BO](https://github.com/automl/PFNs4BO)).

**Related paper:**
[2023 — Müller et al. — PFNs4BO: In-Context Learning for Bayesian Optimization](papers/2023/05_Muller_et_al._PFNs4BO_In_Context_Learning_for_Bayesian_Optimization.pdf).

**What it is.** PFNs adapted to Bayesian optimisation. Implements an
acquisition function on top of a PFN posterior — useful for
hyperparameter search but unrelated to credit-risk pretraining.

**When to grep this file:** only if you later want to use a PFN as
a surrogate model for tuning your own continued-pretraining
hyperparameters. No relevant preprocessing or training-loop
machinery beyond what's already in `PFNS.txt`.

---

## `TabDPT.txt`

**Upstream:** [github.com/layer6ai-labs/TabDPT-inference](https://github.com/layer6ai-labs/TabDPT-inference)
(inference code; full training code is in the sibling repo
[`layer6ai-labs/TabDPT-training`](https://github.com/layer6ai-labs/TabDPT-training)).

**Related paper:**
[2026 — Ma et al. — TabDPT: Scaling Tabular Foundation Models on Real Data](papers/2026/01_Ma_et_al._TabDPT_Scaling_Tabular_Foundation_Models_on_Real_Data.pdf).

**What it is.** TabDPT is the *real-data-only* counterpart to
TabPFN: a transformer trained on real tables sampled from OpenML
via retrieval-augmented self-supervision, with no synthetic
prior. The dump in this folder is the *inference* repo — load
weights from HuggingFace and predict on a new dataset via a
sklearn-style API.

**Why it matters.** TabDPT and TabPFN bracket the
synthetic-vs-real spectrum from opposite ends. Real-TabPFN (and
and any domain specialisation after it) sits in the middle. Having
TabDPT locally makes it usable as an *inference baseline* alongside
TabPFN-2.6, TabICL and the published Real-TabPFN-2.5 weights.

**Contents in detail.**

* `src/tabdpt/classifier.py`, `regressor.py`, `estimator.py`,
  `model.py`, `utils.py` — the inference path.
* `tabdpt_datasets/openml.py` — OpenML dataset loaders that they
  used at training time and ship for reproducibility.
* `tabdpt_datasets/data_splits/{cls,reg}_datasets.csv` — the
  exact CSV manifest of which OpenML datasets they trained on.
  Useful for *contamination checking* — any dataset on this list
  must NOT appear in a held-out evaluation set, or the comparison is
  unfair to TabDPT's competitors.
* `examples/cls_example.py`, `reg_example.py` — minimum working
  example. They sat in `tests/` until upstream put a real pytest
  suite there (`test_cls.py`, `test_reg.py`, `test_estimator.py`,
  `test_inference.py`), so older notes point at the wrong path.

**When to grep this file:** when implementing the TabDPT
TabDPT baseline, or when checking that your held-out
splits don't overlap with TabDPT's training corpus.

---

## `TabPFN .txt`

**Upstream:** [github.com/PriorLabs/tabPFN](https://github.com/PriorLabs/tabPFN)
(the main `tabpfn` Python package).

**Related papers:**
[2023 — Hollmann et al. — TabPFN](papers/2023/09_Hollmann_et_al._TabPFN_A_Transformer_That_Solves_Small_Tabular_Classification_Problems_in_a_Second.pdf),
[2025 — Hollmann et al. — Accurate predictions on small data](papers/2025/01_Hollmann_et_al._Accurate_predictions_on_small_data_with_a_tabular_foundation_model.pdf),
[2026 — Grinsztajn et al. — TabPFN-2.5](papers/2026/02_Grinsztajn_et_al._TabPFN_2.5_Advancing_the_State_of_the_Art_in_Tabular_Foundation_Models.pdf).

**What it is.** The user-facing sklearn-style API
(`TabPFNClassifier`, `TabPFNRegressor`), the checkpoint-loading
infrastructure, the inference-time ensembling, and the documented
list of every released `.ckpt` and what it's good for. Plus the
finetuning wrappers (`FinetunedTabPFNClassifier` /
`FinetunedTabPFNRegressor`) and the multi-table machinery
(`get_preprocessed_dataset_chunks`,
`DatasetCollectionWithPreprocessing`, `fit_from_preprocessed`) that a
multi-dataset training loop composes on.

**Why it matters:** this is the single source of truth for
checkpoint provenance (which files are synthetic-only, which are
real-finetuned), the public configuration knobs
(`PreprocessorConfig`, `ModelInterfaceConfig`), and the supported
input shapes / dtypes / NaN handling at the API boundary.

**Contents in detail:**

- **README block** listing the *default* v2.5
  classifier and regressor checkpoint URLs.
- **The complete TabPFN-2.5 checkpoint catalogue with one-line
  descriptions** (grep `tabpfn-v2.5-classifier-v2.5_large-features-L`):
  which is real-finetuned (🌍 emoji),
  which is synthetic, which specialises for "large features"
  (`large-features-L` up to 500 features, `large-features-XL` up
  to 1000), which for "large samples" (>30K), which for low-skew
  regression targets, etc. **This is what a consuming project's
  checkpoint inventory is
  built from — when in doubt, this section of `TabPFN .txt` is
  ground truth.**
- **Programmatic checkpoint name registry** used
  inside the package to validate `model_path` arguments.
- **`tabpfn-v2-` (v2.0) checkpoint registry** for
  the older v2.0 model family.
- **`DatasetCollectionWithPreprocessing`**, the
  `torch.utils.data.Dataset` subclass that lazily preprocesses each
  dataset on `__getitem__`, returning a `ClassifierBatch` or
  `RegressorBatch`.
- **`shuffle_and_chunk_data`**, TabPFN's own
  per-dataset row sub-sampler. Stratified for multiclass,
  non-stratified for regression. Reference behaviour for any
  per-epoch subsample → context/query split → ordinal-encode step.
- **`get_preprocessed_dataset_chunks`**, the
  helper that accepts a *list* of datasets and produces a
  `DatasetCollectionWithPreprocessing` ready for a multi-table
  training loop.
- **`FinetunedTabPFNBase`,
  `FinetunedTabPFNClassifier`, `FinetunedTabPFNRegressor`** — the
  official sklearn-compatible finetuning wrappers.
- **`PreprocessorConfig` definitions** — exposes
  `name='none' | 'safepower' | 'quantile_uni_coarse' | 'quantile_uni'
  | 'robust_scaler' | …`. These are inference-time ensemble names.
- **`save_tabpfn_model` utility** — the reverse
  direction: how to dump a model object back to a `.ckpt`. PR #930
  (see the package CHANGELOG inside the dump) fixed it to set
  `architecture_name="tabpfn_v3"` for v3 configs and to persist
  `inference_config_` — the exact gap any custom checkpoint writer has
  to close (see the checkpoint-format note below).
- **Architecture registry** (`architectures/tabpfn_v2_6.py`,
  `tabpfn_v3.py`; `inference_config.py`) — the `architecture_name`
  strings the loader recognises and the `InferenceConfig` schema
  (pydantic, `extra="forbid"`).

**The 4-key checkpoint contract.**
A TabPFN checkpoint is a single `torch.save` dict with exactly four
keys: `state_dict`, `config` (asdict of the pydantic
`ArchitectureConfig`), `architecture_name`, and `inference_config`
(asdict of `InferenceConfig`). Valid `architecture_name` values are
`tabpfn_v2`, `tabpfn_v2_5`, `tabpfn_v2_6`, `tabpfn_v3` (a missing key
defaults to `tabpfn_v2`; the legacy `"base"` string remaps to
`tabpfn_v2_5`). Any writer must emit all four keys. Two traps: deriving
`architecture_name` via the *private* upstream symbol
`_resolve_architecture_name` is brittle (better to raise than to
mislabel an unknown architecture as `"base"`), and loading such a
checkpoint needs `weights_only=False`, because PyTorch ≥ 2.6 rejects the
embedded pydantic config objects by default.

**v2.6-vs-v3 criterion handling (regressors).** The two generations
store the bar-distribution borders in different places — up to v2.6 as
`criterion.*` state saved beside the model, from v3 as a
`regression_borders` buffer on the model itself. The loader no longer
branches on the architecture at all: it always separates `criterion.*`
out of the model state, then `_resolve_regression_borders` takes the
checkpoint's saved borders if they are there, falls back to the buffer,
and raises if neither is. Writing `criterion.*` for regressors
unconditionally therefore round-trips for both architectures — and is
what `save_tabpfn_model` itself does.

Older releases decided the same thing by sniffing `model.forward` for a
`test_targets_MB` parameter. Upstream has removed it, but **`TabTune.txt`
still vendors a TabPFN copy that carries both the `test_targets_MB`
sniff and the vestigial parameter it tests for** — so a checkpoint
written for current upstream and a checkpoint written for TabTune's
bundled loader are not interchangeable on this point.

**When to grep this file:** checkpoint names, the 4-key checkpoint
schema, public API surface, inference-time preprocessing names,
validation / error messages the package raises, the multi-table
finetuning machinery.

---

## `TabPFN Client.txt`

**Upstream:** [github.com/PriorLabs/tabpfn-client](https://github.com/PriorLabs/tabpfn-client).

**Related paper:** none.

**What it is.** The HTTP client for Prior Labs' hosted inference
API.

**When to grep this file:** only if you're benchmarking against the
hosted API. Not relevant to a self-hosted training workflow.

---

## `TabPFN Docs.txt`

**Upstream:** [docs.priorlabs.ai/overview](https://docs.priorlabs.ai/overview).
The complete official Markdown export is refreshed automatically by
`scripts/dumps/refresh_external_sources.py`, using the provider's `llms-full.txt`
and recording its retrieval time, source-page URLs and SHA-256. It is a web
snapshot, not a Git checkout. Normal `scripts/maintain.py` includes this stage.

**How to use it.** The provider describes preprocessing options, model families and fine-tuning wrappers in the published site export. Compare the documented defaults with the package revision in `TabPFN .txt` when reproducing an older experiment. The live documentation can change independently of the installed package.

**Contents in detail (grep the `.md` filenames):**

- **`overview.md`** — what TabPFN is and what
  its capabilities are.
- **`models.md`** — version comparison
  table.
- **`improving-performance/preprocessing.md`** —
  preprocessing settings to check before applying any additional transformations.
  - `PREPROCESS_TRANSFORMS`: ensemble preprocessing names
    (`"quantile_uni"`, `"squashing_scaler_default"`, `"safepower"`,
    `"quantile_uni_coarse"`, `"kdi"`, `"robust"`, `"none"`).
  - `categorical_name`: encoding options.
  - `max_features_per_estimator`: default `500`.
  - `REGRESSION_Y_PREPROCESS_TRANSFORMS`: target transforms for
    regression (`"none"`, `"safepower"`, `"quantile_norm"`,
    `"quantile_uni"`, `"1_plus_log"`).
  - `OUTLIER_REMOVAL_STD`: **default `"auto"` which resolves to
    `12.0` for classification and `None` for regression** — see the
    "Outlier handling" section below.
  - `POLYNOMIAL_FEATURES`, `FINGERPRINT_FEATURE`,
    `SUBSAMPLE_SAMPLES`. None of these belong in a
    training-time data config — they are inference-time levers.
- **`capabilities/fine-tuning.md`** —
  documentation of the official `FinetunedTabPFNClassifier` and
  `FinetunedTabPFNRegressor` wrappers. Important caveat: "The
  fine-tuning process decouples the preprocessing
  pipeline to generate transformed tensors that mirror the
  preprocessing configurations used during inference, ensuring the
  model optimizes on the exact same data variations it encounters
  when making predictions."
- **`improving-performance/feature-engineering.md`,
  `feature-selection.md`, `model-parameters.md`** — softmax
  temperature, balanced-probability handling, imbalance handling.
- **`extensions/*.md`** — `hpo`, `many-class`, `post-hoc-ensembles`,
  `rf-pfn`. Reference for the evaluation protocol later.
- **`api-reference/*.md`** — hosted-API only.
- **`integrations/*.md`** — Databricks, Azure Foundry, SageMaker,
  MLflow, n8n.
- **`use-cases/*.md`** — including `finance.md`.

**When to grep this file:** for the *intent* and *contract* of any
documented TabPFN configuration option. Faster than grepping
`TabPFN .txt` (which is the implementation) when you just need
"what does this parameter do".

---

## `TabPFN Drift-Resilient.txt`

**Upstream:** [github.com/automl/Drift-Resilient_TabPFN](https://github.com/automl/Drift-Resilient_TabPFN).

**Related paper:**
[2024 — Helli et al. — Drift-Resilient TabPFN](papers/2024/11_Helli_et_al._Drift_Resilient_TabPFN_In_Context_Learning_Temporal_Distribution_Shifts_on_Tabular_Data_1.pdf).

**What it is.** A research repo that fine-tunes / specialises TabPFN
for distribution-shift robustness — explicitly modelling "training
distribution drifts at inference time" rather than assuming i.i.d.

**Why it matters.** Any domain whose data is defined by regime shift
(finance, epidemiology, demand) may benefit from the drift-aware
training-time augmentations implemented here rather than assuming
i.i.d. context and query rows.

**Contents in detail:** drift-aware loss formulations,
distribution-shift simulation as a training-time augmentation,
extra evaluation protocols (eval on artificially shifted test
sets).

**When to grep this file:** when designing training-time
augmentations or evaluation under regime shift.

---

## `TabPFN Extensions.txt`

**Upstream:** [github.com/PriorLabs/tabpfn-extensions](https://github.com/PriorLabs/tabpfn-extensions).

**Related paper:** none directly; references the `AutoTabPFN`
ensemble idea documented across multiple TabPFN papers.

**What it is.** `tabpfn-extensions` — official add-on package
(post-hoc ensembling, RF-PFN hybrids, embeddings, hyperparameter
search via OpenAutoML, a "many-class classifier" wrapper for >10
target classes, a fingerprint-feature tool, etc.).

**Why it's relevant:** the standard reporting package compares plain
TabPFN vs. `AutoTabPFN` (post-hoc ensemble).
A fair comparison usually reports against both, so the ensemble
mechanics matter.

**Contents in detail:** post-hoc ensemble definition (uses
AutoGluon under the hood), RF-PFN tree-based hybrid (`rf_pfn`
extension — good baseline since classical PD/LGD modelling
traditionally uses gradient-boosted trees and random forests).

**When to grep this file:** when designing the evaluation protocol
or building strong baselines.

---

## `TabPFN V2 Finetuning.txt`

**Upstream:** [github.com/PriorLabs/TabPFN/tree/main/examples](https://github.com/PriorLabs/TabPFN/tree/main/examples)
(the `finetune_classifier.py` and `finetune_regressor.py`
example scripts).

**Related paper:**
[2025 — Rubachev et al. — On Finetuning Tabular Foundation Models](papers/2025/06_Rubachev_et_al._On_Finetuning_Tabular_Foundation_Models_1.pdf).

**What it is.** The official `examples/` folder of the main TabPFN
package. Its two finetuning scripts are the closest public analog of
Real-TabPFN's continued pretraining, but with one key difference:
this is dataset-specific finetuning ("finetune TabPFN-v2 to *one*
downstream dataset") rather than continued pretraining on a whole
corpus.

*(History note: earlier snapshots of this file carried hand-rolled
training-loop examples — `preprocess_dummy_data`,
`save_path_to_fine_tuned_model`, manual `loss.backward()` — that
upstream has since deleted. Since the 2026 refresh the examples
drive the official `FinetunedTabPFN*` wrappers instead, and the
actual forward/backward loop lives inside the package: grep
`tabpfn.finetuning` in `TabPFN .txt`.)*

**Why it's a critical reference:** it shows the supported way to
load a v2 checkpoint, run gradient adaptation over it, and evaluate
the result — the unit-of-work that corpus-level continued
pretraining sweeps over many datasets.

**Official wrapper defaults (verified against the constants at the
top of `finetune_classifier.py` / `finetune_regressor.py` in the
dump).** These are the upstream `FinetunedTabPFN*` settings a
finetuning grid should be calibrated against:

| Wrapper | epochs | lr | `n_estimators_finetune` | ctx+query samples |
|---|---|---|---|---|
| `FinetunedTabPFNClassifier` | 30 | `2e-5` | 2 | — |
| `FinetunedTabPFNRegressor` | 30 | `1e-5` | 8 | `n_finetune_ctx_plus_query_samples = 20_000` |

Note the asymmetry: the official regressor uses **8** estimators during
finetuning against the classifier's 2. A project that copies the
classifier setting onto a regression track is silently departing from
the reference.

**Contents in detail (grep the `FILE: examples/...` headers):**

- **`finetune_classifier.py`** — `FinetunedTabPFNClassifier` on the
  Higgs OpenML dataset (100k-sample subset): constants
  (`NUM_EPOCHS = 30`, `LEARNING_RATE = 2e-5`,
  `NUM_ESTIMATORS_FINETUNE = 2`), base-vs-finetuned ROC/log-loss
  comparison, multi-GPU via `torchrun`, and
  `ignore_pretraining_limits=True` with
  `inference_config={"SUBSAMPLE_SAMPLES": 50_000}`.
- **`finetune_regressor.py`** — the regression twin
  (`LEARNING_RATE = 1e-5`, `NUM_ESTIMATORS_FINETUNE = 8`,
  `N_FINETUNE_CTX_PLUS_QUERY_SAMPLES = 20_000`).
- **`save_and_load_model.py`** — the supported persistence path for
  fitted estimators. Note the package loader's *inference*
  checkpoint is the 4-key `torch.save` dict (`state_dict`, `config`,
  `architecture_name`, `inference_config`) — see the
  `TabPFN .txt` section for that contract.
- **`notebooks/TabPFN_Demo_Local.ipynb`** —
  `OrdinalEncoder(handle_unknown='use_encoded_value',
  unknown_value=-1)`: the categorical encoding contract.
- Plus benchmarking (`benchmarking_tabpfn.py`, vs XGBoost on German
  Credit Data), KV-cache fast prediction, tuning, SageMaker /
  Databricks-MLflow integration examples.

**When to grep this file:** for the canonical, supported
"load checkpoint → finetune → evaluate → save" sequence for *real*
TabPFN-2 weights, not the toy model. For the loop internals
themselves, grep `tabpfn/finetuning/` inside `TabPFN .txt`.

---

## `TabPFN Wide.txt`

**Upstream:** [github.com/not-a-feature/TabPFN-Wide](https://github.com/not-a-feature/TabPFN-Wide)
(the canonical repo for the TabPFN-Wide paper, Kolberg et al. 2026).

**Related paper:**
[2026 — Kolberg et al. — TabPFN-Wide](papers/2026/03_Kolberg_et_al._TabPFN_Wide_Continued_Pre_Training_for_Extreme_Feature_Counts.pdf).

**What it is.** TabPFN-Wide — modifications for high-dimensional
inputs, e.g. multi-omics or wide credit-bureau datasets with
hundreds to thousands of columns.

**Why it matters:** any corpus with >100-column tables needs a story for
wide data. TabPFN-Wide's answer is to *widen the synthetic prior* so the
model natively handles hundreds-to-thousands of columns, rather than
reducing features; it uses `FeatureAgglomeration` only as a **baseline
it compares against**,
not as its method. Unsupervised feature *selection* (keeping real
columns) is an independent, pragmatic alternative; read this repo for
how the widening approach works, **not** as a source for feature
reduction.

**Contents in detail:**

- **Multiple `load_state_dict` patterns** for
  loading both the standard TabPFN checkpoint and Wide-modified
  checkpoints.
- **The `load_checkpoint(self)` method** showing how
  the Wide trainer loads a *training-state* checkpoint
  (state_dict + optimizer state + scheduler state). Template for
  resumable training in cluster jobs.
- **`FeatureAgglomeration` usage** (as a *baseline*). Two
  variants: `FeatureAgglomeration(n_clusters=n_features)` (default
  Euclidean+Ward) and `FeatureAgglomeration(
  n_clusters=n_features, metric='precomputed', linkage='complete')`.

**When to grep this file:** dimensionality-reduction strategies,
checkpoint resumption, anything wide/high-feature.

---

## `TabTune.txt`

**Upstream:** [github.com/Lexsi-Labs/TabTune](https://github.com/Lexsi-Labs/TabTune).

**Related paper:**
[2025 — Tanna et al. — TabTune: A Unified Library for Inference and
Fine-Tuning Tabular Foundation Models](papers/2025/12_Tanna_et_al._TabTune_A_Unified_Library_for_Inference_and_Fine_Tuning_Tabular_Foundation_Models.pdf)
([arXiv:2511.02802](https://arxiv.org/abs/2511.02802)).

**What it contains.** The library exposes a common interface for fitting predictors on one table. Start in `tabtune/TabularPipeline/pipeline.py` with `TabularPipeline`. Follow `DataProcessor` for model-specific preprocessing and `TuningManager` for the training strategy. `TabularLeaderboard` brings together the results. The [directory inventory](#which-implementations-are-in-tabtune) identifies the model code supplied with this version.

**Which example to read.** Open `examples/16_sklearn_and_adapters.py` for cross-validation and scikit-learn integration. Open `examples/24_finetune_effect.py` to compare inference, full weight updates and LoRA on shared splits. The latter covers models including Kumo Tabular and TabAbax. The example illustrates the API. For the eight-model study with validation-selected checkpoints, use [Hulha and Möllers’ benchmark](#tfm-finetuning) and its own splits and settings.

**Scope.** Check the adapter for each model before comparing results. Two pipelines can accept the same table and use different categorical encodings, training budgets or context sizes. A per-table fit also answers a different question from continued pretraining over a corpus of tables.

---

<a id="test-time-compute-code"></a>

## `Test-Time Compute for Tabular Foundation Models.txt`

**Upstream:** [kanghui-learning/test-time-compute-for-tabular-foundation-models](https://github.com/kanghui-learning/test-time-compute-for-tabular-foundation-models).

**Related paper:** Ning et al. 2026, *Test-Time Compute for Tabular Foundation Models:
Mechanisms, Gains, and Limits* ([summary](SUMMARIES.md#test-time-compute),
[PDF](papers/2026/10_Ning_et_al._Test_Time_Compute_for_Tabular_Foundation_Models_Mechanisms_Gains_and_Limits.pdf)).

**What it is.** The paper's implementation of adaptation, aggregation and context
construction on TabPFN-3, TabICLv2 and TabFM (its June 1.0.0 checkpoint). The full text snapshot keeps Python,
YAML/JSON configs, shell scripts, patch series and licence notices. It contains the
methods and evaluation machinery; pretrained backbones are installed separately from
pinned upstream commits by the included installer.

**Where to grep:**

- **Adaptation:** `src/ttc/models.py` exposes `FinetunedTabPFN3Model`,
  `FinetunedTabICLModel` and `FinetunedTabFMModel`; `patches/` contains the actual
  DiagScale injection and parameter-selection hooks (`inject_diagscale`,
  `select_trainable`). The patch series also records finetuning fallback and cache fixes.
- **Aggregation:** `src/ttc/aggregation/search_space.py` defines configuration sampling;
  `configs/aggregation_pool/` holds the released pools. Reducers in
  `src/ttc/aggregation/reduce.py` include `uniform_weights`, `argmax_weights` and
  `caruana_weights`. `AggregationTabPFN3Model` and `FinetunedAggregationTabPFN3Model`
  implement the pool and adaptation-plus-pool workflows.
- **Retrieval:** `src/ttc/benchmarks/row_modelaware.py` and `docs/retrieval.md` describe
  attention-guided row selection, query grouping and handling source pools or context
  unions that exceed memory limits.
- **Evaluation:** `src/ttc/run.py` drives YAML-configured experiments;
  `src/ttc/benchmarks/tabarena.py`, `src/ttc/eval/elo.py`, `src/ttc/eval/paired.py`
  and `docs/evaluation.md` specify the benchmark, reference field and paired-error
  comparisons. `configs/smoke/` and `tests/` provide smaller examples and focused checks.

**Reproducibility and scope.** `envs/environment.yml` specifies the Python environment.
`scripts/install_forks.sh` pins the three backbones and TabArena, applies the patches,
and verifies the expected source-tree hashes. Reading this dump does not install those
dependencies. The repository's Apache-2.0 licence covers its own code; third-party
patches and model weights have separate terms documented in `THIRD_PARTY_NOTICES.md`.

**Refresh:** registered in the default repository mapping, so both
`python scripts/dumps/refresh_repositories.py` and the repository stage of
`python scripts/maintain.py` update it automatically. To refresh only this snapshot:

```bash
python scripts/dumps/refresh_repositories.py --only "Test-Time Compute for Tabular Foundation Models.txt"
```

**When to grep this file:** comparing adaptation and ensemble recipes, reproducing
the paper's evaluation protocol, or implementing retrieval with matched context controls.

---

## `TransformersCanDoBayesianInference.txt`

**Upstream:** [github.com/automl/TransformersCanDoBayesianInference](https://github.com/automl/TransformersCanDoBayesianInference)
— the original, explicitly unmaintained code release of the 2021 PFN
paper (its README points to `SamuelGabriel/PFNs`, i.e. `PFNS.txt`,
as the maintained successor).

**Related paper:**
[2021 — Müller et al. — Transformers Can Do Bayesian Inference](papers/2021/12_Muller_et_al._Transformers_Can_Do_Bayesian_Inference.pdf).

**What it is.** Code accompanying Müller et al. 2021 — the original
PFN paper, as the authors shipped it: `train.py`, `transformer.py`,
`bar_distribution.py`, `encoders.py`, the prior implementations
under `priors/`, and the paper's experiment notebooks. Mostly
historical context for understanding what a
"Prior-fitted Network" *is*: a transformer trained to perform
posterior inference for a particular Bayesian prior, by sampling
synthetic datasets from that prior and training the model to map
context → query predictions.

*(History note: before 2026-07-17 the refresh script pointed this
file at the maintained `SamuelGabriel/PFNs` repo, which made it a
byte-identical duplicate of `PFNS.txt` and silently lost the
paper-era snapshot. It now tracks the original repo again.)*

**When to grep this file:** when you need to write a paragraph
explaining PFNs in your thesis / a defence / a report. Not relevant
for pipeline implementation.

---

## `TabPFN V2 Finetuning.txt` ↔ `On Finetuning Tabular Foundation Models.txt` ↔ `NanoTabPFN.txt` ↔ `TabPFN Wide.txt` — how they relate

| | NanoTabPFN | Wide | V2 Finetuning | On Finetuning |
|---|---|---|---|---|
| Model definition | toy reimpl | full + wide modifications | uses real package | vendored/modified package |
| Loads real `.ckpt`? | no (trains from scratch) | yes | yes | yes |
| Has training loop? | yes (synthetic prior) | yes (sweep over real datasets) | yes (single-dataset finetune) | configs/results for single-dataset finetune |
| Closest to corpus-CPT | training-loop structure | dataset-sweep structure | checkpoint mechanics | hyperparameters + PEFT/full-finetune evidence |

A corpus continued-pretraining implementation typically needs all four:
V2-Finetuning's checkpoint loading, On-Finetuning's hyperparameter
evidence, Wide's resumable training-state pattern, and NanoTabPFN's
training-loop scaffolding.

---

### Outlier handling: what TabPFN actually does (verified)

This is important enough to factor out into its own subsection,
because it determines how an upstream preprocessing step should treat
extreme values. The implementation lives in `TabPFN .txt` — grep the
function `remove_outliers` and the public knob `OUTLIER_REMOVAL_STD`.

```python
# TabPFN .txt, grep _REGRESSION_DEFAULT_OUTLIER_REMOVAL_STD
_REGRESSION_DEFAULT_OUTLIER_REMOVAL_STD: float | None = None
_CLASSIFICATION_DEFAULT_OUTLIER_REMOVAL_STD: float = 12.0
```

```python
# TabPFN .txt, grep remove_outliers (paraphrased)
def remove_outliers(X, n_sigma=4, normalize_positions=-1, ...):
    # 1. Compute per-column mean/std using ONLY the context split.
    # 2. Mark cells outside [mean ± n_sigma·std] as NaN.
    # 3. Re-compute mean/std from the now-cleaned data.
    # 4. Re-derive the [lower, upper] bounds from those robust stats.
    # 5. Apply a SOFT log-squash (not hard clip):
    X = max(-log(1+|X|) + lower, X)
    X = min( log(1+|X|) + upper, X)
```

**Three takeaways for an upstream pipeline:**

1. **TabPFN's z-score normalization is *not* a substitute for
   outlier handling.** Z-scoring is sensitive to the very outliers
   it's trying to normalise — a single `1e9` value pins the mean
   and std to `~1e9` and crushes everything else to ~0. That's why
   the package itself ships an outlier removal step *before* /
   *alongside* the normalization step.
2. **The default threshold is `12σ` for classification, and outlier
   removal is *disabled* by default for regression.** A `[0.5%,
   99.5%]` quantile cut would be ~ `±2.6σ` for Gaussians, which is
   far more aggressive than what TabPFN does at inference and would
   create a train-vs-inference distribution mismatch.
3. **`OUTLIER_REMOVAL_STD` is an *inference-time* parameter** — when
   training feeds tensors directly to the underlying torch model, this
   step is not applied automatically. An upstream step should therefore
   normalise only `±inf → NaN` and delegate true outlier handling to the
   package's own machinery at inference time.

### Fine-tuning wrappers: official package machinery

Independent of the data pipeline, `TabPFN Docs.txt`
(`capabilities/fine-tuning.md`) and `TabPFN .txt` (grep
`FinetunedTabPFNClassifier`) document `FinetunedTabPFNClassifier` /
`FinetunedTabPFNRegressor`. These are the supported entry points
for gradient-based adaptation of TabPFN. Corpus-level continued
pretraining has to go one level lower than these wrappers, calling the
underlying `PerFeatureTransformer.forward(x, y, ...)` directly with
batches assembled on the fly, so the loop can iterate over a *corpus*
of datasets rather than fine-tune one dataset at a time. Per-epoch
subsample size then has to be capped per architecture, in the same
spirit as the upstream `FinetunedTabPFNClassifier` per-fit row cap.

---

## Refreshing this folder

- For the upstream code repos (`TabPFN .txt`, `PFNS.txt`, etc.), run
  `python scripts/dumps/refresh_repositories.py` (see its module docstring
  for `--only` / `--force-shrink` / `--timeout`). It re-dumps every
  mapped file via gitingest and **overwrites the existing file under
  the same filename** — atomically, with a shrink guard — so existing
  greps keep resolving. After a refresh, spot-check that the symbol
  names cited in this file and in `SUMMARIES.md` still exist, and log
  the refresh in `CHANGELOG.md` (AGENTS.md rule 5).
- `scripts/dumps/refresh_external_sources.py` refreshes the complete official
  docs export, both TabPFN model cards at resolved immutable revisions, and
  TabForestPFN's selected source/configuration/license files. `maintain.py`
  runs it automatically. Archived `outputs_done/` experiments, weights and
  data are excluded from TabForestPFN. Failed or unexpectedly shrunken
  downloads preserve the last good snapshot.

---

## `TabICL.txt`

**Upstream:** [github.com/soda-inria/tabicl](https://github.com/soda-inria/tabicl).

**Related papers:**
[2025 — Qu et al. — TabICL](papers/2025/05_Qu_et_al._TabICL_A_Tabular_Foundation_Model_for_In_Context_Learning_on_Large_Data.pdf),
[2026 — Qu et al. — TabICLv2](papers/2026/09_Qu_et_al._TabICLv2_A_better_faster_scalable_and_open_tabular_foundation_model.pdf).

**What it contains.** The TabICL snapshot lets a reader follow a synthetic
dataset from generation through pretraining and inference. Start with the
prior, then trace how the curriculum changes the size of the tables and how
the optimizer updates the model. For a second implementation with a different
training recipe, see [Kumo Tabular](repositories/KumoTabular.txt).

**Contents in detail.** Search for `FILE:` to locate individual files.

- **`src/tabicl/prior/` — the synthetic prior generator.**
  `_mlp_scm.py` and `_tree_scm.py` are the two
  SCM families (the MLP/tree mixture the papers describe), `_graph_scm.py`
  the graph-structured variant, `_hp_sampling.py` the hyperparameter
  sampler that decides each synthetic dataset's shape, `_activations.py`
  the function library, `_reg2cls.py` the regression→classification
  discretisation, and `_dataset.py` / `_genload.py` the generation and
  loading path. `__main__.py` means the generator is runnable standalone.
- **`src/tabicl/prior/graph_lib/` — a sub-library for random DAGs.**
  `_graph.py`, `_node_function.py`, `_multi_function.py`, `_weights.py`,
  `_matrix.py`, `_points.py`, `_properties.py`, plus an `eval/` folder of
  plotting scripts (`plot_random_dag.py`, `plot_random_dataset.py`,
  `plot_random_function.py`) that visualise what the prior actually
  samples. Read these to see a prior rather than infer it from a paper.
- **`src/tabicl/train/` — pretraining.** `_run.py` is the loop,
  `_train_config.py` the configuration surface, `_optim.py` the optimiser
  setup, and **`_muon.py` is the Muon implementation** — the optimiser
  TabICLv2 credits for part of its gain, and which the papers reference
  but no other dump here contains.
- **`scripts/train_stage{1,2,3}.sh`** and
  **`scripts/train_v2_{clf,reg}_stage{1,2,3}.sh`** — the three-stage size
  curriculum as actually invoked, for v1 and for v2's classifier and
  regressor. These are the closest thing available to a reproducible
  recipe for pretraining a TFM from scratch.
- **`src/tabicl/_finetune/`** — `base.py`, `classifier.py`, `regressor.py`,
  `data.py`: gradient adaptation on top of the released weights.
- **`src/tabicl/forecast/`** — a time-series extension (`_engine.py`,
  `_forecaster.py`, `transforms/_calendar.py`, `_seasonality.py`), the
  TabICL analogue of TabPFN-TS.
- **`src/tabicl/shap/`** — `_shap.py`, `_shapiq.py`: interpretability
  hooks, comparable to what Rundel 2024 built for TabPFN.
- **`src/tabicl/_unsupervised/`** and `docs/` (Sphinx API reference).

**When to grep this file:** any question of the form "how is a TFM
actually trained?" — prior sampling, curriculum staging, optimiser choice,
loss construction — and any comparison of TabICL's design against the
TabPFN line. Also the reference for Muon.

---

## `NanoTabICL.txt`

**Upstream:** [github.com/soda-inria/nanotabicl](https://github.com/soda-inria/nanotabicl)
— the release the TabICLv2 paper points to.

**Related paper:**
[2026 — Qu et al. — TabICLv2](papers/2026/09_Qu_et_al._TabICLv2_A_better_faster_scalable_and_open_tabular_foundation_model.pdf).

**What it is.** Four files: `README.md`, `LICENSE`, **`model.py`** and
**`prior.py`**. A deliberately minimal TabICL — the `nanoTabPFN` idea
applied to the TabICL line, and the shortest readable path from "what is
a TFM" to working code, since architecture and data generation are one
file each.

**When to use it.** Start here for a minimal implementation. For the full
pretraining curriculum and prior, follow the corresponding paths in
[TabICL.txt](repositories/TabICL.txt).

Pairs naturally with `NanoTabPFN.txt` for a TabPFN-vs-TabICL comparison at
comparable, readable scale.

---

## `TabForestPFN.txt`

**Upstream:** [github.com/FelixdenBreejen/TabForestPFN](https://github.com/FelixdenBreejen/TabForestPFN)
(MIT; **dead since 2024-05**). Note the README still carries the arXiv v1
title, "Why In-Context Learning Transformers are Tabular Data
Classifiers" — the paper was retitled at v2.

**Related paper:**
[2024 — den Breejen et al. — TabForestPFN](papers/2025/01_den_Breejen_et_al._Fine_tuned_In_Context_Learning_Transformers_are_Excellent_Tabular_Data_Classifiers.pdf).

**What it is.** The origin of the tree-based prior. The dump is filtered
to source: upstream is ~1.36 GB across ~19,500 files, almost all of it
`outputs_done/` experiment artifacts, around ~1.2 MB of actual Python.

**Contents worth grepping.**

- **The synthetic generators** — `synthetic_generator_forest.py` (the
  paper's contribution: tables sampled from decision-tree/forest
  structures, deliberately unrealistic but with complex decision
  boundaries), `synthetic_generator_tabpfn.py` (their reimplementation of
  the TabPFN-style prior), `_cuts.py`, and `_mix.py` (the combination that
  produces TabForestPFN).
- **`pretrain.py`, `trainer_pretrain.py`, `trainer_finetune.py`** — both
  training stages, which is what lets you check the paper's claim that
  fine-tuning quality tracks pretraining-data complexity.

**When to grep this file:** designing or critiquing a tree-flavoured
prior, or tracing where Mitra's prior-mixing framework came from. Treat it
as historical — it targets TabPFN v1 and has not been touched since 2024.

---

## `LoCalPFN.txt`

**Upstream:** [github.com/layer6ai-labs/LoCalPFN](https://github.com/layer6ai-labs/LoCalPFN).
**No LICENSE file upstream** — treat as all-rights-reserved: read and
learn from it, do not vendor it.

**Related paper:**
[2024 — Thomas et al. — LoCalPFN](papers/2024/12_Thomas_et_al._Retrieval_Fine_Tuning_for_In_Context_Tabular_Models.pdf).

**What it is.** Unusually compact — eight Python files, ~58 KB — and
entirely unique in this folder: the only implementation of
**retrieval-based context construction**. `methods/ftknn.py` is LoCalPFN
itself (k-NN retrieval plus end-to-end fine-tuning), `methods/pfknn.py`
the simpler TabPFN-kNN baseline, with `pfn.py`, `dataset.py`, `config.py`,
`utils.py` and `main.py` around them. Fine-tuning is present; there is no
prior or pretraining.

**When to grep this file:** implementing or evaluating retrieved contexts,
and as the concrete counterpart to Nagler's localisation argument — this
is what "localise the predictor around the query" looks like in code.
Compare against `TabDPT.txt`, whose FAISS retrieval is the same lab's
later take.

---

## `TabSTAR.txt`

**Upstream:** [github.com/alanarazi7/TabSTAR](https://github.com/alanarazi7/TabSTAR)
(MIT; actively maintained). **The default branch is `master`, not `main`**
— a `/tree/main/` URL 404s.

**Related paper:**
[2025 — Arazi et al. — TabSTAR](papers/2025/12_Arazi_et_al._TabSTAR_A_Tabular_Foundation_Model_for_Tabular_Data_with_Text_Fields.pdf).

**What it is.** A text-aware TFM stack that shows how to unfreeze a pretrained
language encoder and train it jointly with tabular data. Filtered to exclude the 401 per-dataset
metadata stubs under `tabstar_paper/datasets/annotated/`.

**Contents in detail.**

- **`tabstar_paper/pretraining/`** — `pretrainer.py`, `dataloaders.py`,
  `unfreezing.py` (the text-encoder unfreezing schedule), `hdf5.py`; with
  `do_pretrain.py` / `do_finetune.py` as entry points.
- **`src/tabstar/training/`** — `trainer.py`, **`lora.py`**,
  `checkpoint_averaging.py`. The LoRA implementation is directly
  comparable to the one in `On Finetuning Tabular Foundation Models.txt`.
- **`src/tabstar/preprocessing/verbalize.py`** — how columns and target
  tokens are turned into text for the encoder. The mechanical answer to
  "what does target-aware representation mean".
- **`src/tabstar/arch/`** — the architecture, and **baseline adapters** for
  tabpfnv2, tabicl, tabdpt and carte, useful as a worked example of
  wrapping several TFMs behind one interface.

**When to grep this file:** anything involving free-text columns, column
semantics, LoRA on a TFM, or checkpoint averaging.

---

## `CausalPFN.txt`

**Upstream:** [github.com/vdblm/CausalPFN](https://github.com/vdblm/CausalPFN)
(Apache-2.0; actively maintained; `pip install causalpfn`).

**Related paper:**
[2025 — Balazadeh Meresht et al. — CausalPFN](papers/2025/12_Balazadeh_Meresht_et_al._CausalPFN_Amortized_Causal_Effect_Estimation_via_In_Context_Learning.pdf).

**What it is.** The inference and estimation path of the causal-PFN
cluster's most deployable model. `src/causalpfn/causal_estimator.py` is
the user-facing estimator, `models/icl_model.py` and `transformer_layer.py`
the architecture, `evaluation.py` the metrics. **There is no prior
generator and no pretraining code** — the simulated-DGP library that makes
CausalPFN work is not released, so this dump answers "how do I *use* an
amortised causal estimator", not "how do I train one".

It also ships a benchmark harness with econml / CATENets / GRF / BART /
IPW baselines, which is a useful reference for how causal methods are
compared. Filtered to code: upstream carries ~175 MB of benchmark data
(201 realcause CSVs, IHDP `.npz`).

**When to grep this file:** wiring a CATE/ATE estimator into an evaluation
pipeline, or comparing the causal-PFN head against classical estimators.


## `CARTE.txt`

Knowledge-pretrained row graphs, estimators and preprocessing. Registered in the normal refresher, using the bounded source-only downloader. Exact revision: `f54690da4cddbedd1e1a9113a312f85783d2c125`; 48 selected text files. Original notices are retained (BSD-3-Clause). Start with `carte_ai/src/carte_model.py` and `carte_ai/src/carte_table_to_graph.py`. Weights, datasets and generated results are excluded; no upstream code was executed.

## `LimiX.txt`

Versioned LimiX family inference, encoders and configuration. Registered in the normal refresher, using the bounded source-only downloader. Exact revision: `2fb28fb727859f3f3e558e6632c068491e9097b8`; 78 selected text files. Original notices are retained (See retained version-specific LICENSE.txt). Start with `model/v1_0/encoders.py` and `model/v2_0/transformer.py`. Weights, datasets and generated results are excluded; no upstream code was executed.

## `TabPFNInsurance.txt`

Insurance experiment source and actuarial comparison methods. Registered in the normal refresher, using the bounded source-only downloader. Exact revision: `7005920f956fdb8626250613a5344fee509ae159`; 35 selected text files. Original notices are retained (MIT). Start with `src/methods/glm_model.py` and `src/methods/tabpfn_model.py`. Weights, datasets and generated results are excluded; no upstream code was executed.

The original limix-ldm/LimiX URL redirects to limix-ldm-ai/LimiX, so the original report and later family releases share one snapshot. It contains multiple source versions, not a separately verified archive of every paper configuration. The filed consistency paper supplies no author-linked code repository. These observations were checked on 2026-10-23 and do not establish permanent unavailability.

<a id="relarena-code"></a>

## `RelArena.txt`

**Upstream:** [PriorLabs/relarena](https://github.com/PriorLabs/relarena), the repository
linked from the paper. **Related paper:** Hayler et al. 2026, *Advancing Open and
Reproducible Relational Learning: RelArena-α, TabPFN-Rel and RPI*
([summary](SUMMARIES.md#advancing-open-and), [PDF](papers/2026/10_Hayler_et_al._Advancing_Open_and_Reproducible_Relational_Learning_RelArena_alpha_TabPFN_Rel_and_RPI.pdf)).

**What it is.** The RelArena-α benchmark framework and the RPI interface, as two
packages: `relarena-core` (data states, splits, tuning, featurisation, RPI) and
`relarena` (runner, baselines, leaderboard). Registered in the normal refresher with the
bounded source-only downloader. Exact revision `80788a220d846011a4e5e7f8e873673f4aea2b91`
(2026-12-11); 287 selected text files under Apache-2.0, with vendored-code notices
retained. Result CSVs, the lockfile, images and the upstream agent-instruction files are
excluded; no upstream code was executed.

**Where to grep:**

- **Data states and temporal splits:** `InnerSplit` and `OuterSplit` freeze the database
  at the validation and test cut-offs respectively; `docs/temporal-validation.md` explains
  why the cut-off matters, using the rel-f1 example behind the paper's regime argument.
- **Tuning contract:** `SearchSpace`, `plan_configs` and `tune` implement model
  submissions (search space declared, sampling and selection controlled by the framework);
  `RelArenaModel` versus `RelArenaSystem`, registered with `register_model` and
  `register_system`, is the model/system split. `docs/tuning-regime.md` and
  `docs/adding-a-model.md` give the runtime policy and submission rules.
- **Experiments and aggregation:** `run_model_experiment`, `run_system_experiment` and
  `refit_and_evaluate` drive a run; `to_bencheval_frame` and `compute_leaderboard` produce
  the Elo leaderboard through TabArena's evaluation library.
- **Featurisation and baselines:** `build_dfs_features` is the shared deep-feature-synthesis
  step; `RDBLearnModel`, `RTPluRelSystem`, `RTJSystem` and the constant
  `DummyPerEntityBaseline` are the re-implemented baselines. Later additions not in the
  paper (`NoriRel`, `KurveRSCSystem`) are also present.
- **RPI:** `PredictiveTaskSpec` and `PredictiveQuerySpec` define YAML-declared tasks;
  `docs/predictive-task.md` is the user guide.

**Scope.** The live leaderboard in the upstream README has moved past the paper (newer
TabPFN-Rel versions and baselines); cite the paper for its reported numbers and this dump
for implementation details. TabPFN-Rel itself was split into its own repository (below).

**Refresh:**

```bash
python scripts/dumps/refresh_repositories.py --only "RelArena.txt"
```

## `TabPFN-Rel.txt`

**Upstream:** [PriorLabs/tabpfn-rel](https://github.com/PriorLabs/tabpfn-rel), the
official TabPFN-Rel package that the RelArena README now points to. **Related paper:** as
for `RelArena.txt` above.

**What it is.** The TabPFN-Rel harness built on `relarena-core`. Registered in the normal
refresher with the bounded source-only downloader. Exact revision
`847be8b54175b1f1a66eca01861660a4777337bf` (2026-12-03); 29 selected text files under
Apache-2.0. The lockfile and upstream agent-instruction/plugin files are excluded; no
upstream code was executed.

**Where to grep:**

- **Model and search spaces:** `src/tabpfn_rel/model.py` holds `TabPFNRelModel` with the
  `TabPFNRelLocalModel` (open TabPFN-3, no text) and `TabPFNRelClientModel` (hosted API,
  raw entity-table text) variants. `TABPFN_REL_LOCAL_SPACE` shows that only DFS depth is
  tuned. TabPFN-3.5 variants added after the paper fit regression tasks with automatic
  hurdle regression (`fit_auto_hurdle`).
- **Context selection:** `src/tabpfn_rel/context.py` defines `RandomContext` (RDBLearn's
  uniform subsample), `HardPoolContext` and `SoftPoolContext` — the recency/diversity
  pools that replace it.
- **Feature extras:** `src/tabpfn_rel/features.py` — `FeaturePipeline`,
  `attach_calendar`, `attach_history_lags` and `anchor_text_columns`.
- **Backends:** `TFM_REGISTRY` maps local and API TabPFN backends.

**Scope.** The package version is newer than the paper; history lags, calendar features
and TabPFN-3.5 recipes postdate or extend the paper's description, so check the
registered model name before comparing with reported results.

**Refresh:**

```bash
python scripts/dumps/refresh_repositories.py --only "TabPFN-Rel.txt"
```

## TILE string-feature interface — `TILE.txt`

`TILE.txt` archives the official source at revision `85f3c6b883c53d342dc37482568197a1bb45adf4`
(2026-11-27). The paper's v2 now links this repository.
The BSD-3-Clause license is retained; weights, datasets, embeddings, figures and
generated results are excluded. No upstream code was executed.

Read `tile/embeddings.py` (`serialize`, `pool_cells`, `embed_table`) for row context
and span pooling, `tile/features.py` (`TargetEncoder`, `TILEFeatures`) for the
fold-fitted by-passes and per-column PCA, and `tile/evaluation.py` (`evaluate_split`)
for the evaluation boundary. The current code includes later learner adapters;
availability in this snapshot is not evidence that every adapter was evaluated
in the filed paper. Regenerate with
`python scripts/dumps/refresh_repositories.py --only TILE`.

## `WeightedPFN.txt`

[WeightedPFN implementation](SUMMARIES.md#tabular-foundation-models). Compare `weightedpfn/estimators.py` and `weightedpfn/_patch.py` for the estimator interface and changes to attention. The upstream licensing distinguishes the project files from the required base model. The snapshot header records the exact revision and file hashes.

## `RoFE.txt`

[Rotated frozen embeddings](SUMMARIES.md#rofe-rotated-frozen). Read `rofe/pca.py`, `rofe/rotation.py` and `rofe/scaling.py` in that order to see where the rotation enters the pipeline. The upstream MIT notice is retained. The snapshot header records the exact revision and file hashes.
