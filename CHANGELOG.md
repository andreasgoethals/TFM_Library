# Changelog

Human-readable log of library updates, **newest first**. Consuming projects
pin a commit of this repo — read this to decide whether to update your pin.
One line per change; one dated section per day.

## 2026-12-26

- Correct the conditions behind PFN variance and causal consistency, and distinguish subgroup coverage from conditional calibration.
- Separate matched retrieval controls, tuning ranks and deployment ablations. Quantify the trade-offs in prior design and INT4 compression.
- Refresh TabICL, RelArena and the official TabPFN documentation. Explain cache allocation and SageMaker access.
- Enable long paths for Git subprocesses during Windows snapshot refreshes to prevent silently omitted source files.

## 2026-12-23

- Use the checkout registration for setup and offline Git checks so each library uses its own locked environment.

## 2026-12-22

- Rechecked the evidence for transfer, fine-tuning and benchmark rankings against the filed studies. Corrected implementation guidance and distinguished evaluation settings in the summaries.

- Added Hulha and Möllers’ fine-tuning study, its implementation and a comparison of validation-selected and final checkpoints across eight models.
- Refreshed Kumo Tabular, TabICL, TabPFN, the TabPFN client, the official docs and TabTune. Recounted the model directories in the TabTune snapshot.
- Locked the maintenance dependencies for Python 3.14 and added support for a checkout-specific external environment in the offline hook.

## 2026-12-14

- Added 13 papers and one HTML report. The collection now covers 90 papers plus the TabPFN-4 preview.
- Updated five filed editions, including the TMLR version of From Tables to Time, and kept first release dates distinct from revision dates.
- Connected multimodal representation, context cost, weighted learning and robustness results to the existing synthesis.
- Registered RoFE and WeightedPFN source snapshots. Updated linked and stored Zotero attachment handling and removed a false match between similarly titled papers.

## 2026-11-20

- Added Hog et al. on choosing synthetic table sizes and testing scaling prescriptions on held-out datasets.
- Filed the November revisions of LimiX-2 and *TabPFN: One Model to Rule Them All?*. Updated the benchmark scores, capacity sweep and real-data predictive-interval results.

- Refreshed the NVIDIA Kumo, TabPFN and TabPFN client implementation snapshots.

## 2026-11-18

- Refreshed the registered implementations and external sources. Tracked changes include LimiX, TabDPT, TabICL, TabPFN, its client and extensions, and the official TabPFN documentation.

- Replaced the anonymous TabForestPFN submission with the named Zotero arXiv v2 and checked its reported results. Marked five proceedings/arXiv edition differences beside their summaries.

- Filed four selected Zotero papers: PluRel, RT-J, Weights & Caches, and NVIDIA Kumo Tabular. Added their methods, controls, source links and limits to the summaries.
- Reworked the synthesis around the PFN objective, row compression, relational pretraining and evaluation beyond accuracy. Linked PluRel to RT-J and TabICLv2 to Kumo’s ablation. Registered official PluRel, relational-transformer and Kumo Tabular source snapshots.

## 2026-11-12

- Reconciled 72 core papers with live Zotero and verified the 14 supporting references. Refreshed registered sources and official external sources. Tracked changes include LimiX, RelArena, TabICL, TabPFN, TabPFN Client and the official TabPFN documentation.

## 2026-11-10

- Refreshed four papers from arXiv: TabPFN-3 to v3 and TabPFN-3.5 to v3 (both 3 November), Xu et al. to v2 (3 November) and Klötergens et al. to v2 (4 November). TabPFN-3, TabPFN-3.5 and Klötergens moved to `papers/2026/11_…` with `git mv`. Their text was regenerated and hashes and versions were recorded in `papers/version_updates.json`. Summary entries, overview rows and timeline rows moved to November with their anchors unchanged. Titles are unchanged, and Zotero records and attachments were not modified.
- TabPFN-3 v3 and TabPFN-3.5 v3 change only typesetting, the LUMI funding acknowledgement and (TabPFN-3) one reference; methods, tables and numbers are unchanged. Only their provenance lines were updated.
- Klötergens v2 is a rewrite with unchanged numbers. It derives the tests from the Kolmogorov consistency conditions and proves that every violation lower-bounds the distance to the data-generating distribution (Proposition 3). It also measures the regression discretisation floor on a consistent Gaussian process and notes a missing-value implication. The summary was rewritten, v1's evaluation-suite and post-hoc reconciliation claims were removed, and the SYNTHESIS behavioural-probe passage and timeline row now carry the error bound and its quadratic weakness.
- Xu v2 keeps the main text and adds the appendix v1 omitted (full results, proofs and a real-world agentic experiment). The summary now gives the tabulated results. It corrects the "first on every benchmark" reading: on RelBench v1 regression, KumoRFM-2 ranks ahead of every TFM-based method. The resolved cross-reference limitation was removed, and the SYNTHESIS relational passage was qualified.
- TFM snapshot refresh: gitingest 0.3's 5-second HTTP HEAD existence probe misreported slow GitHub responses as missing repositories. The refresher now checks existence with `git ls-remote`, with a regression test. All 25 registered snapshots were refreshed.

## 2026-11-03

- Completed the Beyond IID v2 evidence review: updated peak-performance shares (50% wins plus 20% ties), figure pointers and NeurIPS track provenance, and integrated the added size-controlled/no-imputation analysis. Large and grouped data remain significant weaknesses; aggregate temporal/feature effects are confounded with size.
- Added Xu et al., *Why Tabular Foundation Models Excel on Relational Data They Have Never Seen* (arXiv 2611.02936v1), with its PDF, generated text, source-grounded summary and synthesis integration separating locality theory from incomplete relational comparisons. The mirrored core now has 72 papers.
- Refreshed Beyond IID to v2, MulTaBench to v3, RelArena to v3 and TILE to v2 (all 30 October); retained old hashes and paths in the version history, regenerated text and repaired chronology and links. Updated TILE's changed numerical results and newly public code provenance.
- Added five owner-selected supporting references: TabM, McCloskey and Cohen, French, Kirkpatrick et al. (author-accepted manuscript), and Li et al. (L2-SP). Fourteen supporting sources now have exact PDF/text hashes; these remain outside the mirrored TFM collection and core counts. Maintenance now checks their manifest.
- Refreshed registered upstream implementation snapshots and official external sources; added the newly linked TILE source-only snapshot, retaining its license and excluding weights, data and outputs.

## 2026-10-30

- Added nine owner-requested supporting papers and generated searchable text with PDF and text hashes; they remain separate from the Zotero-mirrored TFM corpus.

## 2026-10-28

- Added **Regenwetter et al. 2026-03 — Engineering Regression Without Real-Data Training: Domain Adaptation for Tabular Foundation Models Using Multi-Dataset Embeddings** (arXiv 2603.04692v1), copying the owner's Zotero PDF and generating text. Its real-dataset-embedding-guided synthetic selection adds an engineering regression continued-pretraining example; the summary and synthesis distinguish real-data-guided selection from synthetic-only weight updates and note the missing selection control.
- Live Zotero audit: 71 papers match; one additional collection item, **Strava Maps** (`3WXPCT3G`), has no author or PDF and is not filed here. The discrepancy is reported for the owner, not repaired in Zotero.

## 2026-10-27

- Resolved both Zotero discrepancies reported on 2026-10-26: TabFM now files the arXiv paper (below), and the Zotero record for van Breugel & van der Schaar was converted from preprint to an ICML 2024 conference paper (PMLR 235, pp. 48976–48993) at the owner's request; its citation key is unchanged. The summary's venue line now gives the pages and the published "Position:" title.

- At the owner's request, **TabFM is now filed as the arXiv paper, not the June blog post**: Kong et al., *TabFM: A Zero-Shot Foundation Model for Tabular Data* (arXiv 2609.37959v1, 29 September 2026, the latest version), copied byte-for-byte from the owner's Zotero attachment on item N7HRDZFC. `papers/2026/06_Kong_and_Das_Introducing_TabFM_…` and its text moved to `papers/2026/09_Kong_et_al._TabFM_A_Zero_Shot_Foundation_Model_for_Tabular_Data` with the PDF replaced, the text regenerated and the replacement recorded in `papers/version_updates.json` and `papers/text_sources.json`. This resolves the Zotero/PDF mismatch reported on 2026-10-26.
- SUMMARIES: the TabFM entry and overview row moved from 2026-06 to 2026-09 (anchor `tabfm` unchanged) and were rewritten from the paper. It now records the specified architecture (408.7M parameters; Fourier cell embeddings; 24-layer ICL predictor), the SCM curriculum to 16,384 rows, tabulated TabArena results (zero-shot 1,768.6 classification / 2,055.2 regression Elo), TabFM+ and the Gemini-driven TabFM-Auto. Removed claims that it is blog-only, lacks a specification and reports Elo only as a figure. New limitations: no ablations, a pool without TabPFN-3.5, LimiX-2 or Causilo, no calibration metric, and a TabFM-Auto selection protocol that is not strictly held out.
- The paper describes checkpoint 1.1.0 (E = 128, 408.7M parameters). EXAONE, Mitra-v2, Ning, TabReliBench and *Effectively Shallow* evaluated the June 1.0.0 checkpoint (E = 256, cited at 1.64B). Their entries and the matching SYNTHESIS passages now say which checkpoint their size and latency ratios refer to.
- SYNTHESIS: timeline row moved to 2026-09 as Kong 2026, and TabICLv2 was added as a TabFM parent in the lineage diagram. Rewrote the compression-line paragraph, the real-versus-synthetic remark, test-time compute (TabFM+ and TabFM-Auto gains), the vendor-report attribution, reproducibility and openness paragraphs, the disagreement-table citations and the practitioner-guide licence caveat. REPOSITORIES: the Ning snapshot names TabFM's June checkpoint.

## 2026-10-26

- At the owner's request, Baesens et al. now carries its v3 title everywhere: *Tabular Foundation Models for Credit Risk Prediction: A Dedicated Review and Empirical Comparison*. The Zotero record was retitled, so the Better BibTeX citation key changed from `2026.BAESENS.foundationmodelscreditriskpredictiongamechanger` to `2026.BAESENS.tabularfoundationmodelscreditriskpredictiondedicatedreviewempiricalcomparison`; the filed PDF and text were renamed to match and the heading, overview row, synthesis citations and version/text records updated. The `credit-risk-benchmark` anchor is unchanged, so existing links keep working. Consumers citing the old key must update their bibliography.

- Updated **O'Prior** (Bouadi et al.) to arXiv 2605.18971v2 (23 October 2026) and **Baesens et al.** to arXiv 2605.18147v3 (23 October 2026), using the owner's verified Zotero attachments. Both move to `papers/2026/10_…` with regenerated text and recorded hashes/version provenance; summary entries, overview rows and timeline rows moved to October with their anchors unchanged. Zotero records were not changed.
- O'Prior v2 differs from v1 only in deleting the abstract's code-availability link; numbers unchanged. The summary no longer presents the code as released by the filed version.
- Baesens v3 is a major revision, retitled *Tabular Foundation Models for Credit Risk Prediction: A Dedicated Review and Empirical Comparison* (66 pages, new author order). Rewrote its summary against v3: 33 PD / 27 LGD methods including TabPFN-3, TabPFN-2.5, TabICLv2 and TabDPT. TabPFN-3 now leads both tasks and underpredicts mean PD on all 14 datasets. New analyses cover small samples, class imbalance and pretraining overlap, with Bayesian and Shaffer statistics. Heading, filename and citation key keep the Zotero title pending the owner's decision.
- SYNTHESIS: domain-study, calibration, regression-target, evidence-table and practitioner-guide passages now reflect Baesens v3; the v2 claims (TabICL best PD AUC, TabPFNv2 best Brier, no Holm-significant LGD pair, XGBoost overtaking beyond ~8,000 LGD rows) are removed.

- **Owner-requested live Zotero mirror: 67 → 70 papers.** Filed the attached PDFs, generated text and summaries for three items in the TFM collection; no Zotero record was changed.
- Added **Hudovernik et al. 2026-04 — KumoRFM-2: Scaling Foundation Models for Relational Learning** (arXiv 2604.12596v1). The first relational foundation model in the library: database-native ICL over time-consistent subgraphs, with an expressivity argument against flattened tables. It is closed, and the benchmark repository linked from the paper was unavailable on 2026-10-26, so no snapshot is kept.
- Added **Hayler et al. 2026-09 — Advancing Open and Reproducible Relational Learning: RelArena-α, TabPFN-Rel and RPI** (arXiv 2608.16319v2). Prior Labs' re-run of RelBench v1 under one data state: flattened TabPFN-3 (TabPFN-Rel) tops tuned models, RT-PluRel tops systems. Its evaluation-regime audit disputes KumoRFM-2's headline. Filename spells α as "alpha" to stay ASCII.
- Added **Lefebvre et al. 2026-10 — TILE: Bridging LLMs and Table Foundation Models for Tabular Learning with Strings** (arXiv 2610.17065v1). Frozen-LLM string features through a redesigned interface lift every TFM tested; no official code was found.
- SYNTHESIS: added relational databases as a new extension strand (native KumoRFM-2 versus flattened TabPFN-Rel, linked to TabPFN-3/3.5 and Klein & Hoffart's grounding critique), placed TILE in the CARTE/TabSTAR/ConTextTab/MulTaBench semantics strand, and recorded two relational disagreements: flattening's expressivity and KumoRFM-2's supervised-beating claim.
- Registered official **RelArena.txt** and **TabPFN-Rel.txt** source snapshots (PriorLabs/relarena, PriorLabs/tabpfn-rel) in the normal refresher via the bounded source-only downloader; result CSVs, lockfiles, images and upstream agent-instruction files are excluded. Documented both in REPOSITORIES.md.
- **SYNTHESIS consolidated** into one single-voice argument (~12.9k words, down from ~23k): TL;DR, mermaid lineage diagram, topical sections (theory, model lines, priors and data, adaptation, extensions, evaluation and reliability), an evidence-strength table, a tightened disagreement table and a practitioner guide ("which approach when"). The 70-row timeline is preserved. Relational models and TILE/STRABLE are integrated rather than appended.
- SYNTHESIS facts re-verified against the paper texts: TabPFN v2 prior size (>100M datasets), TabPFN-3 operating range (1M×200 or 100k×2,000), TabPFN-2.5/3 and EXAONE licence descriptions corrected; unverifiable figures removed. Earlier audit corrections retained.
- **SUMMARIES: all 70 entries moved to one structure** — explicit anchor, provenance (venue/status, arXiv id and filed version, DOI, code/weights/licence), Zotero citation key, Where it fits, What it contains, new **Key results** with table pointers, Strengths, and Limitations split into author-stated vs reviewer reading. Overview rows now state method plus headline result; the intro describes the 70-paper corpus.
- SUMMARIES corrections against papers and dumps, including: TuneTables does not clearly beat CatBoost; TabPFN v2 attention order and NaN-handling source; TabICL memory (App. E.4); Real-TabPFN package defaults now labelled as dump material; Mitra's five tree priors; APT/Do-PFN/CausalFM chronology; CausalFM vs CausalPFN objection; TabSTAR corpus and regression; CausalFM and TabPFN-Wide results; Tanna meta-learning claim; O'Prior best condition; TabPFN-3 RelBench claim; TabPFN-3.5 seven-benchmark framing; Mitra-v2 Hybrid SCM origin; Causilo on grouped splits; Baesens citation key; Deprez code URL.
- Reported, not repaired: the Zotero TabFM record now points to the September arXiv paper while the filed PDF is the June blog post; Zotero lists Breugel & Schaar as a preprint while the filed PDF is ICML 2024.
- Validation: document, symbol and text-extraction checks pass; live Zotero sync reports 70/70 matched; offline tests pass. Nothing committed or pushed.

## 2026-10-23

- Refreshed registered repositories and official external sources. Fixed locale-dependent UTF-8 formatting for both ordinary and bounded source ingestion; added regression coverage for late Unicode characters, a split multibyte sample and restoration after formatter failures.
- Reconciled the live 67-paper Tabular Foundation Models collection: added CARTE, the original LimiX report, LimiX-2M, TFM self-consistency and insurance-pricing studies with attached PDF versions, generated text, curated citation keys and substantive summaries.
- Integrated knowledge-graph transfer, conditional modelling, scalar/attention architecture, probability consistency and insurance-specific evaluation into the synthesis. Preserved initial publication dates separately from the filed October insurance and November LimiX revisions.
- Registered CARTE, LimiX and TabPFNInsurance source snapshots. New source entries reuse the bounded, immutable-revision downloader and embed provenance; model weights, datasets and generated artifacts are excluded. No Zotero records or downstream pins changed.
- Validation: 22 offline tests and all maintenance check-only stages passed, including live Zotero membership and filed-version checks. Existing PDF and text files were preserved byte-for-byte.

## 2026-10-20

- **Audited all 62 summaries against the generated paper text and corrected verified errors.** Notable corrections: Müller 2021 proves loss = expected KL to the PPD and uses GP/BNN priors (no SCM experiment); TabPFNv2 never uses TabArena; FairPFN's real data are Law School and Adult only; Luo 2026's 7.6× is compressed checkpoint size, not inference memory; TabDPT-Turbo's 2.9–12.9× are corpus-size ratios; CausalFM handles identification before estimation; Mitra-v2 changed everything at once; TabPFN-Wide is synthetic-only; TabPFN-3.5 weights are downloadable under a restrictive licence; Effectively Shallow covers regression. Added omitted headline results and venues; labelled code-dump/model-card material as such.
- Rebuilt 49 overview-table one-liners that contradicted their summaries (e.g. Liu & Ye's BETA is v1-based; Ye 2025 has no v2.5 link; CausalPFN's best rank is CATE-only).
- SYNTHESIS: removed internal contradictions left by incremental additions (calibration "measured almost nowhere", regression "second-class", position-paper framing, O(n²) claim), integrated the trailing September addendum, propagated the corrected facts above, and unified timeline citation formats.
- Removed project-specific credit-risk/PD/LGD framing from shared summaries and synthesis; credit content remains only where a paper is itself about credit data.
- Tooling: `check_docs.py --quiet` now lists each problem and matches project names case-insensitively; the pre-commit hook blocks when no Python is found; propagation restores the previous pin if the consumer commit fails; post-refresh rechecks run once; snapshot refreshers skip oversized/undecodable files and leave timestamp-only changes untouched; stale text for replaced PDFs is detected; refresh temp files are gitignored. New tests (22 total).

- Fixed nondeterministic omission of Yandex finetuning reports/configs caused by the scraper's unordered handling of negated ignore rules. Explicit text selection retains reports and TOML configurations while excluding weights/data; added a regression using a real local Git fixture.

- Refreshed 19 ordinary implementation snapshots and automated the three former manual exceptions: TabForestPFN source/config/licenses, the complete official docs export and both immutable model cards. Reviewed the shorter current model-card sources before accepting their shrink; archived experiment outputs remain excluded.

- Updated TabICLv2, TabPFN-3 and TabPFN-3.5 to their verified arXiv v2 PDFs; regenerated text, moved TabICLv2 to its September filing date, retained stable anchors, and recorded hashes/version provenance. Zotero attachments remain unchanged.

- Recorded hash-bound first-release filing provenance for the founding PFN conference PDF, separating its 2021 chronology from ICLR 2022 publication and its unknown exact PDF revision date.

- Joined the local Literature workspace while retaining an independent GitHub repository. Standardized configurable maintenance and exact-published-commit propagation; added consumer registration and unrelated-commit safeguards. Canonical edits are allowed from the parent workspace; downstream shared files remain read-only.
- Unified read-only arXiv version checks, including an explicit primary submission-history fallback when the batch API is rate-limited; unresolved sources remain failures rather than false success.

- Moved VSC infrastructure knowledge to the standalone [VSC Library](https://github.com/andreasgoethals/VSC_Library), keeping this library TFM-only.
- Removed the VSC dump, refresh registration and duplicated guide; updated the maintenance contract and consumer pointers. The new library retains the source as `VSC Repository.txt`, adds guides/templates and refreshes it daily.

## 2026-10-19

- **Owner-requested live Zotero mirror: 61 → 62 papers.** Added the attached PDF and
  generated text mirror for **Alberge et al. — SurvICL: a Foundation Model for in-context
  Survival Analysis** (arXiv 2610.22242v1, 15 October); completed its summary, overview
  row and synthesis timeline using curated Zotero metadata and the filed version.
- Integrated censored-context/latent-target training with the TabICLv2 and task-prior
  lineages; updated survival, distributional-output and calibration discussions to
  distinguish overall IBS gains from small-cohort significance and subgroup calibration.
- Retained the documented 2021/2022 filing-date warning for *Transformers Can Do Bayesian
  Inference*; no Zotero metadata or existing paper was changed.

## 2026-10-15

- Added **Zhao et al. 2026-10 — TabReliBench** (arXiv 2610.13654). The first dedicated
reliability benchmark: eleven TFMs, 241 datasets, accuracy/calibration/marginal coverage/subgroup
coverage/interval width measured separately. Marginal coverage is near-nominal out of the box;
**subgroup (worst-slab) coverage is not**, and neither ensembling nor nine conformal variants
reliably fix it. Resolves the synthesis's long-standing "calibration is claimed everywhere and
measured almost nowhere" gap in a split verdict — true on average, false locally — which is the
distinction that matters for a regulated credit model.
- Added **Cannistraci and Vogt 2026-10 — Tabular Foundation Models Are Effectively Shallow**
(arXiv 2610.13253), ETH Zurich. A closed-form, label-free affine map replaces half the blocks of
eight TFMs for ≤0.002 median AUROC; a one-block TabPFN-3 serves cached queries 2.4× faster in 6×
less memory. The most direct evidence yet for the Nagler/Zheng/Shaheen localisation-retrieval
account. Classification AUROC only; single-block compression fails for regression.
- **`Where the papers disagree` gains two rows**: "a PFN's PPD is calibrated by construction"
(*true on average, false locally*) and "frontier TFMs need their depth" (*over-provisioned, for
classification ranking*).
## 2026-10-13

- Added **`Test-Time Compute for Tabular Foundation Models.txt`** from Ning et al.'s
  upstream repository: 17,152 lines covering methods, configs, evaluation, patches,
  installer and licence notices; registered it for automatic updates during normal refresh.
- Updated `REPOSITORIES.md`, README and the paper's `SUMMARIES.md` entry with the
  source map and refresh command so consumers can trace the paper's results to its code.

## 2026-10-12

- **Owner-requested live Zotero mirror: 57 → 59 papers.** Two collection items were
  missing; copied their attached PDFs using curated metadata, generated text mirrors,
  and completed summaries, overview rows, synthesis timelines and thematic comparisons.
- Added **Ning et al. 2026-10 — Test-Time Compute for Tabular Foundation Models:
  Mechanisms, Gains, and Limits** (arXiv 2610.12005v1, 8 October): integrates DiagScale,
  selective aggregation, compute costs and retrieval failures; revises blanket full-FT
  preferences and the outdated claim that regression adaptation remains untested.
- Added **Arazi et al. 2026-09 — MulTaBench: Benchmarking Multimodal Tabular Learning
  with Text and Image** (arXiv 2605.10616v2, 27 September): connects target-aware
  representation evidence to TabSTAR/ConTextTab, retaining curation bias and the
  distinction between supervised encoder tuning and joint multimodal modelling.
- **Reconciled VSC guidance with the owner's refreshed 39,613-line dump.** Updated
  `REPOSITORIES.md` and README for P100/V100 migration to wICE, explicit submission
  cluster selection, GPU/CPU/interactive limits, regular Mindwell credit accounts,
  CPU-plus-GPU billing, architecture-specific software and Lustre/GPFS transfer rules.
- Recorded the supplied **1 October OnDemand notice** and linked live operational
  sources; the 12 October status check still reports V100 unavailable. Removed stale
  free-pilot and universal 72-hour GPU claims; the supplied dump itself was retained.
- **Preserved the existing PFN filing discrepancy:** Zotero dates *Transformers Can Do
  Bayesian Inference* to 2022, while the stored PDF remains filed under `2021/12` without
  an arXiv version banner. Paper coverage is complete; this date warning remains for review.

## 2026-09-28

- **Owner-requested Zotero mirror completed: 52 → 57 papers.** Queried the live collection by
  its `Tabular Foundation Models` name substring; copied the five missing attached PDFs,
  generated text mirrors, and completed summaries, overview rows and synthesis timeline rows.
- Added **McCarter 2025-02 — What exactly has TabPFN learned to do?** (arXiv 2502.08978v1):
  retained the expanded version with the v2 appendix; behavioural probes qualify universal
  claims about duplication, ensembling and learned inductive bias.
- Added **Schambach et al. 2026-05 — Benchmarking Attention for Tabular Foundation Models**:
  distinguishes attention-backend and tensor-layout effects from architectural efficiency;
  the synthesis keeps the H100 microbenchmark's scope explicit.
- Added **Baesens et al. 2026-07 — Foundation Models for Credit Risk Prediction: A Game
  Changer?** (arXiv 2605.18147v2): preserves the July revision; adds PD/LGD transfer evidence,
  distinguishes discrimination from probability quality, and records the limits of the
  cross-validation and pairwise-significance results.
- Added **Zhang et al. 2026-09 — LimiX-2: A Contextual Mechanism Network Towards General
  Structured-Data Intelligence** (arXiv 2609.17488v1): integrates masked conditional modelling
  and persistent cells; separates causal-skeleton recovery from causal-effect identification.
- Added **Cho et al. 2026-09 — Causilo Technical Report** (arXiv 2609.22866v1): adds cell
  refinement before row compression, feature-side linear attention and distributional scoring;
  records the accuracy/latency trade-off and the older BeyondArena comparator set.
- **Sync checker now uses the live Local API, not a SQLite copy.** Adds pagination, stored
  and linked attachment resolution, duplicate-match detection, version-aware date reporting,
  and offline regression tests; README documents the actual behaviour.
- **Existing filing discrepancy retained for review:** *Transformers Can Do Bayesian
  Inference* is filed under `2021/12`, while Zotero and the stored conference PDF identify
  ICLR 2022 and provide no arXiv version banner. No existing PDF was renamed or replaced,
  and no Zotero record was edited.

## 2026-09-22

Zotero-side only — no papers added, nothing in `papers/` changed.

- **New collection `09. Time Series & Forecasting`.** Deliberately inserted at 09 so that
`08. Tabular Foundation Models` does **not** move: only 09-18 shifted up by one, and every
reference in this repository stayed correct. Holds Caljon et al. 2025 plus the two Hoo
TabPFN-time-series papers, which keep their TFM membership as well.
- **`05. LLMs & Agentic AI` renamed `05. Agentic AI`**, and LoRA and *Muon is Scalable* moved out
of it. Nine of its eleven items were about multi-agent systems; the two that were not are an
adaptation method and an optimizer, both already in `02. ML Fundamentals`, which is where they
belong. The collection was conflating a model class with an application paradigm.
- **Three mis-filings corrected.** *Approximations of the critical region of the fbietkan
statistic* (Iman & Davenport 1980) left Causal ML — its "treatment effect" is Friedman-test
experimental-design vocabulary, not a causal estimand. *Statistical Comparisons of Classifiers*
(Demšar 2006) left Tabular Data for Benchmarks — it is a statistics methodology paper with
nothing tabular-specific about it. *Estimation and Inference of Heterogeneous Treatment Effects*
(Wager & Athey) left ML Fundamentals, where it had matched on "random forest".
- `AGENTS.md` now names example collections **without** their numeric prefixes, so its own
"match by name substring, never by number" rule applies to its own prose. That line had gone
stale in this renumbering.

## 2026-09-21

- Added **Jäger et al. 2026-09 — TabPFN-3.5** (arXiv 2609.17895), Prior Labs. Reads as an
*answer* to Purucker's *Beyond IID* — the critique, co-authored by Prior Labs itself, that TFMs
lose to tuned RealMLP/CatBoost on grouped and temporal splits, wide tables and high-cardinality
categoricals. 3.5 retunes the prior for exactly those regimes, adds Fourier per-cell encodings
(from TabFM), doubles width at constant KV-cache size, and merges classification and regression
into one checkpoint. Reports **1st on all seven benchmarks**, BeyondArena included. Unreviewed and
unablated, and the weights are no longer openly licensed — the best variants are API-only.
- Added **Tao et al. 2026-09 — Mitra-v2** (arXiv 2609.04540), Amazon. The successor to Mitra, and
the one release here that **holds the architecture fixed** and moves only the task distribution:
support rows 512→5,120, features 16→50, plus a Hybrid SCM prior. 77M parameters reach TabArena
parity with the 1.64B TabFM. Apache-2.0 for weights *and* finetuning code. Its limitations section
is the most candid in the corpus — it states that the top-of-board gaps are a statistical tie, that
the headline system is not zero-shot, and that its own changes are unattributable.
- Added **Xiaomi-TabLDM Team 2026-09 — Xiaomi-TabLDM** (arXiv 2609.03880), Xiaomi. First **sparse
Mixture-of-Experts** inside a TFM, and a deliberate regression specialist: 1st on OpenML-CTR23,
2nd on TabArena regression at 82%/68% less training/prediction time than TabFM. Relevant to LGD
work, where regression and not classification is the target. No limitations section, and four
simultaneous changes leave the MoE unevidenced as a cause.
- **`Where the papers disagree` updated twice.** "TFMs are general-purpose" moves from *qualified*
to *qualified, then answered by the same lab*; "architectural gains are attributable" becomes
*conceded, and still being violated* — Mitra-v2 now concedes it of itself, while three of the
four newest releases ship four or more simultaneous changes with no ablation.
## 2026-08-29

- Added **Eo et al. 2026-08 — EXAONE Tabular 1.0** (arXiv 2608.25774), LG AI Research. Attacks
the row-compression boundary that TabICL/TabICLv2/TabPFN-3 all rely on: its CAST architecture
interleaves feature-axis and item-axis attention at every layer instead. A 20.8M-parameter model
ranks **first on TabArena classification** with no tuning and ties Google's 1.64B TabFM at ~1.3%
of the parameters. Leads CRPS on ScoringBench — the most credit-risk-relevant result here, since
it measures the whole predictive distribution rather than the conditional mean.
- Added **Zheng et al. 2025-11 — From Tables to Signals** (arXiv 2511.18278). The first
frequency-domain account of why TabPFN works: it defines a **context kernel** (the ICL analogue
of the NTK) and shows TabPFN's effective bandwidth grows with the number of **context rows**,
where an MLP's is fixed by its architecture. Converges with Nagler's localisation argument and
Shaheen's retrieval account, and explains why positional encoding was needed to make TabPFN work
on time series.
- **`README.md` now opens with the commands that matter** — one section for updating this
library, one for moving every consuming project's pin to the new commit, before any of the
explanatory material. Nothing about the workflow changed; it was just buried.
- **New citation convention in `SUMMARIES.md` and `SYNTHESIS.md`:** a reference to another paper
now carries its **title** alongside the author-year, on first mention in each section, so a
passage can be read without looking the citation up. Recorded in `AGENTS.md`.
## 2026-08-27

Dumps refreshed, and the two code citations the refresh invalidated corrected.
No papers added; no claim about the literature changed.

- **`repositories/` refreshed** (TabPFN, TabDPT, TabICL, TabTune, NanoTabICL,
TabPFN Client / Extensions / V2 Finetuning, VSC Documentation).
- **TabDPT moved its worked examples out of `tests/`.** `cls_example.py` and
`reg_example.py` now live in `examples/`; `tests/` holds a real pytest suite
(`test_cls.py`, `test_reg.py`, `test_estimator.py`, `test_inference.py`).
`REPOSITORIES.md` pointed at the old path.
- **TabPFN dropped the `test_targets_MB` signature sniff.** The loader used to
decide v2.6-vs-v3 regressor criterion handling by inspecting `model.forward`
for that parameter. It now branches on the data instead: `criterion.*` is
always separated out of the model state, and `_resolve_regression_borders`
prefers the checkpoint's saved borders, falls back to the model's
`regression_borders` buffer, and raises if neither is present. Corrected in
`REPOSITORIES.md` and `SUMMARIES.md`. **The practical advice is unchanged** —
write `criterion.*` for regressors unconditionally and the checkpoint
round-trips on both architectures.
- **Worth knowing if you use TabTune:** its vendored TabPFN copy *still* carries
the `test_targets_MB` sniff and the vestigial parameter it tests for, so on this
point TabTune's bundled loader and current upstream are not interchangeable.
Recorded in `REPOSITORIES.md`.

## 2026-08-26

Zotero-side only — no papers added, no documents changed in substance.

- **`08. TabPFN Originals` retired in favour of a saved search.** The collection held
six hand-picked papers; the intent was "anything the TabPFN originators wrote", which is
a rule, not a list. `★ TabPFN Originals (auto)` matches any item with **Müller,
Hollmann, Grinsztajn or Hutter** among the creators and returns **22** items — a strict
superset that misses none of the six. All six were already in other collections, so
deleting the collection stranded nothing.
- **Collections renumbered `00`–`18`** to close the gap the deletion left. `Tabular
Foundation Models` is now **`08`**, and every reference in `AGENTS.md`, `README.md` and
the assignment rules moved with it. This is the second renumbering; nothing broke either
time, because every tool matches the collection by **name substring** rather than by
number — which is now stated as the reason in `AGENTS.md`.
- **`★ My publications` removed** — Zotero has My Publications built in.
- **`★ Added in the last 30 days` was genuinely broken**, not merely empty: 51 items
qualified while the search returned none. The value `30 d` is not parseable — Zotero
reads `isInTheLast` as `<number> <unit>` with a spelled-out unit — so it is now `30
days`.
- Useful discovery for future work: the local API endpoint **`/searches/<key>/items`
executes a saved search and returns its results**, so a saved search can be verified
programmatically instead of by eye.

## 2026-08-20

- Added **Shaheen et al. 2026-08 — Understanding the Surprising Generalization
Properties of Tabular Foundation Models** (arXiv 2608.17957), 46 → 47 papers, filed
from Zotero with `new_paper.py --zotero`.
- **This is the first paper in the collection to attack the paradigm's founding
claim.** Every model here descends from Müller 2021's argument that a PFN approximates
the Bayesian posterior predictive *under its prior*, which requires downstream tasks to
lie in that prior's support. Shaheen trains 88 models, each on a **single real table**,
and evaluates them on 107 held-out datasets: one trained only on vectorized MNIST
transfers to California Housing. A prior induced by one table cannot cover that task, so
the authors propose TFMs are learned **retrieval-and-aggregation** procedures — closer
to kNN than to a fitted predictor — and back it with a retrieve-and-copy probe and a
`W_Q = W_K` intervention that makes attention an explicit negative squared distance.
- Recorded in **Where the papers disagree** as two rows, because it disputes two
separate consensus positions: the Bayesian account of *why* TFMs work, and the scaling
line's premise that only a massive, diverse corpus enables out-of-domain transfer.
- **It also completes Nagler 2023.** His localisation gap said bias vanishes only if the
predictor localises around the query, which nothing in the architecture guarantees; if
retrieval is what the models learn regardless, that 2023 analysis becomes the most
predictive piece of theory in this collection. Noted in the Foundations section.
- Two corpus-design findings worth carrying: **feature count predicts transfer and row
count does not** (R² = 0.67 from simple meta-features, width dominating), because
pretraining manufactures tasks from target-column and feature-subset choices, so wide
tables yield combinatorially many tasks; and **column-level cleaning helps while
dataset-level filtering, deduplication included, does not**.
- Discounts recorded: real-data pretraining only, so it does not directly speak to the
synthetic-prior frontier it questions; row-based attention only, so v2's cell-based
bi-attention and the column-compress designs are untested; preprint; no calibration
reported — pointed given that calibrated posteriors are what the Bayesian framing was
invoked to explain.

## 2026-08-19

- Added **Wu and Bergman 2025-10 — APT** (ICML 2025) and **Arbel et al.
  2025-12 — EquiTabPFN** (NeurIPS 2025), 44 → 46 papers, both filed
  straight from Zotero with `new_paper.py --zotero`.
- **APT makes the prior adaptive.** A minority (12.5%) of pretraining
  generators are adversarial agents that shift their own data-generating
  distribution toward whatever the model currently handles badly. That is
  a third distinct lever on prior design alongside Mitra's *mixing* and
  O'Prior's *comparison*, and the one most directly relevant to designing
  a domain-targeted prior. Its evaluation also drops the class/feature/
  categorical/missing-value filters that earlier PFN headlines relied on.
- **EquiTabPFN names an architectural defect from inside Prior Labs.**
  Tabular targets have no canonical ordering, yet permuting them changes
  TabPFN's predictions; the paper formalises the irreducible
  *target-equivariance gap* and closes it by construction. Two
  consequences worth carrying: it explains why permutation ensembling was
  needed at all, and its **TabPFNv2\*** baseline — v2's architecture
  retrained on the *public* prior — is the control this library has
  repeatedly noted is missing whenever a closed prior is compared.
- Both papers independently remove the **class-count cap**, by unrelated
  mechanisms (APT's mixture block, EquiTabPFN's target equivariance),
  which is decent evidence it was a real limitation rather than a
  cosmetic one. Recorded against weakness §5 and design axis (d).
- **`SUMMARIES.md` is now the complete per-paper reference, and the only
  one.** Every entry carries all four house sections — where it fits, what
  it contains, strengths, limitations — where previously only 2 of 46 did.
  The strengths and limitations were folded in from the `SYNTHESIS.md`
  appendix cards, which said the same things about the same papers in a
  second place. Entries are rewrapped from a ~55-character hard wrap to
  ~96, roughly doubling the readable line length.
- **`SYNTHESIS.md` is now a synthesis and nothing else — the 46-card
  per-paper appendix is gone.** Two documents were each half a per-paper
  reference; they are now one reference and one argument. The synthesis
  opens by stating its own shape, each section inherits the previous one
  instead of restarting, and a new **Where the papers disagree** section
  makes the contested claims explicit: what was asserted, who overturned
  it, and whether it is settled — TuneTables' PEFT premise overturned by
  Rubachev, retrieval withdrawn by the lab that introduced it, the
  real-vs-synthetic prior question still open, CausalFM's theorem losing
  to CausalPFN's empirics, and the architectural "consensus" that one
  strong open model declines.
- **APT and EquiTabPFN entered the argument, not just the timeline.** Both
  had been filed with a timeline row and a card but were absent from the
  prose. APT now sits in the prior discussion as the third lever
  (adaptive, next to Mitra's mixing and O'Prior's comparison), and
  EquiTabPFN anchors a new thread on symmetry running through the whole
  model line — rows, then columns, then targets, each discovered late and
  each explaining a workaround the field had been paying for.
- `check_docs.py` follows: it no longer counts appendix cards, and instead
  **verifies every summary carries all four sections**, so an incomplete
  entry now fails the build rather than passing unnoticed.
- Caveat recorded for the credit projects: EquiTabPFN finds 5 of 86
  benchmark datasets have **ordinal** targets, which are genuinely *not*
  permutation-equivariant — relevant to rating-grade targets.

## 2026-08-18

Zotero documented as the upstream of this library, in `AGENTS.md` (the
rules) and `README.md` (the workflow).

- **`new_paper.py` can start from a Zotero item: `--zotero <key>`.** It
  takes the title, authors, date and the attached PDF straight from the
  record the owner already curated, instead of re-deriving them from the
  PDF — which is exactly how a wrong author list got introduced during
  this work. It **refuses an item that is not in the mirrored
  collection**, so the scope rule is enforced by the tool rather than by
  memory, and it warns when Zotero's date disagrees with the arXiv
  banner, since that disagreement decides the filename.
- **`09. Tabular Foundation Models` in Zotero is now the stated
  definition of what belongs in `papers/`.** The owner's Zotero holds
  their whole reading list — causal inference, credit risk, statistics,
  regulation — and an agent working here can query all of it. That makes
  an explicit rule necessary: seeing a source in Zotero is *not* a reason
  to add it here, because a paper kept in `11. Causal ML` and not in the
  TFM collection is a deliberate scope judgement. Divergence between the
  two is a **report, not a repair**.
- **Documented the three ways into Zotero and what each can do.** The
  Local API (`localhost:23119`) is read-only — it answers `501 Method not
  implemented` to a write — the Web API can write with a key held in the
  `ZOTERO_API_KEY` environment variable, and `zotero.sqlite` must never
  be written at all.
- **Recorded the trap that cost the most time: `zotero.sqlite` lags the
  running application by an unbounded amount.** It reported 26
  collections while the live API reported 16, because the deletions were
  still inside an open transaction. Any tool here reads the Local API and
  treats the file as a fallback for when Zotero is closed.
- **Agents must now source bibliographic metadata from Zotero first**,
  then CrossRef/OpenAlex, then the PDF — and never invent a field. Better
  BibTeX maintains a `citationKey` on every item, which is what to cite
  by when writing anything destined for a manuscript.
- The collection is matched **by name substring, never by number**, so
  the mirror survives renumbering — which it has already had to.

## 2026-08-12

`scripts/` reorganised by job, three new tools, and a `README.md` rebuilt
around "what is in each folder".

- **`scripts/` now has subfolders**, one per job: `papers/` (add and
  extract), `checks/` (four read-only consistency checks), `dumps/` (the
  gitingest refresh), `hooks/`, and `lib/` for shared code. `maintain.py`
  and `propagate_to_downstream.py` stay at the top because they are the
  two you actually run. Every documented path was updated; nothing else
  changed about how the scripts behave.
- **New `scripts/lib/library.py`.** The shape of this repository —
  where papers live, how a filename decomposes into date/author/title,
  how to read an arXiv stamp out of an extraction, how GitHub slugifies a
  heading — was being re-derived in each script, slightly differently
  each time. One of those re-derivations was already wrong. It now has a
  single implementation.
- **New `scripts/papers/new_paper.py`.** Does the mechanical half of the
  five-step add-a-paper procedure: files the PDF under the house naming
  rule (metadata from the arXiv API, falling back to the PDF's own arXiv
  banner rather than to today's date), extracts the text, and inserts
  `TODO(new-paper)` placeholders in the correct chronological slot in all
  four documents. It writes no prose on purpose — a plausible
  auto-summary is worse than a missing one, because nobody would notice
  it was never written.
- **New `scripts/checks/check_symbols.py`**, wired into `maintain.py` as
  the `symbols` stage. AGENTS.md rule 5 asks for a spot-check that cited
  symbols survive a dump refresh; this does all 175 of them. Attribution
  is the whole difficulty: subsections inherit their parent's dump,
  headings naming several dumps are satisfied by any one, a sentence that
  names a dump adds it, and `SUMMARIES.md`/`SYNTHESIS.md` are checked
  against the whole corpus rather than a dump guessed from context. A
  naive version reported 33 failures, all false. Four genuine absences
  are listed with their reason — names upstream deleted, a path the
  refresh filters out — because the documents describe them *as* absent.
- **New pre-commit hook** (`scripts/hooks/`, installed with
  `python scripts/hooks/install.py`). Runs `check_docs.py` on every commit
  and `check_symbols.py` when a document or dump is staged. Offline only.
  Installed via `core.hooksPath` so the hook stays under version control
  instead of hiding in `.git/hooks/`.
- **`check_zotero_sync.py`: two fixes, and the Zotero check is now
  clean for the first time.** It counted **trashed** items as collection
  members, because Zotero keeps collection membership until the trash is
  emptied — so a paper deliberately deleted in Zotero was reported
  forever as "in Zotero but missing from `papers/`". The standing "1
  issue to resolve by hand" (*From Tables to Time*, allegedly missing a
  PDF attachment) was that phantom; both sides now report 44/44 and
  agree. Collection lookup also accepts an unambiguous substring, so the
  numbered collection names used here (`1.14. Tabular Foundation
  Models`) keep resolving when the numbering changes.
- **`check_docs.py` now fails on unfinished scaffolds.** Without it a
  `TODO(new-paper)` placeholder would satisfy every coverage count while
  saying nothing, which is worse than a missing entry.
- **`README.md` restructured.** Introduction and the submodule commands
  first, then one section per folder describing every file in it, then
  the contents table at the end.
- **Considered and rejected: tracking citation counts per paper.** Built
  and tested, then removed, so nobody rebuilds it without knowing why.
  Google Scholar — the number people actually quote — has no API, and
  scraping it violates Google's terms and CAPTCHA-blocks the IP; the only
  fast route is a paid third-party scraper. The free alternatives are not
  a substitute: OpenAlex indexes the arXiv preprint record separately from
  the published one and returned **0** for most of this collection, while
  Semantic Scholar returned 68 for the same paper. Semantic Scholar's
  anonymous pool also rate-limited a single 44-paper sweep **173 times**.
  If this is ever revisited, use the batch endpoints — Semantic Scholar
  takes 500 ids in one POST, OpenAlex 50 per filtered page — so the whole
  library is two requests, not 88.

## 2026-08-07

- **New `scripts/propagate_to_downstream.py`.** Finds every repository on
  disk that embeds this library as a submodule and moves its pin to the
  commit checked out here — this folder is the ground truth. It refuses to
  run when this repository is dirty or has unpushed commits, because a pin
  must exist on `origin` or a collaborator's `submodule update --init`
  cannot fetch it; it commits only the submodule path, so unrelated work in
  a consuming project is never swept into the bump; and it never pushes
  downstream unless asked. `--dry-run` shows the plan.
- **New `scripts/check_docs.py`**, wired into `maintain.py` as the `docs`
  stage. Checks coverage (every paper has an extraction, a summary entry, an
  overview row, a timeline row and an appendix card, with counts agreeing),
  chronological order across all four sequences, link and anchor
  resolution, changelog ordering/duplicates/future dates, and
  project-neutrality of the shared documents.
- The anchor check implements **GitHub's** slug rule, which deletes
  punctuation but preserves the surrounding spaces — so `Timeline & lineage`
  becomes `timeline--lineage` with two hyphens. Naive implementations
  collapse whitespace and report a false failure on every heading
  containing punctuation, which is what a throwaway check did before this
  script existed.

## 2026-08-06

- Added **Luo 2026-07 — Memory Efficient Tabular Foundation Models**
  (arXiv 2607.27546, FMSD @ ICML 2026), 43 → 44 papers, full five-step
  treatment. Post-hoc **INT4 quantization** cuts TFM memory **7.6×**
  (≈87% lower deployment requirement) with negligible accuracy loss,
  leaving the quantized model above the strongest tuned baseline. Studied
  on TabPFN v2.5/v2.6 and TabICL.
- Notable for two reasons, both recorded in the synthesis. It is the
  **first paper in this collection written from inside a deploying
  institution** (Commonwealth Bank of Australia), and it supplies an
  **open** answer to the inference-cost problem where the frontier's own
  answer — the v2.5/v3 distillation engines — is proprietary. Integrated
  into weakness §5 and design axis (d) as complementary to, not competing
  with, TabDPT-Turbo: quantization shrinks weights, row-compression and
  retrieval-free designs shrink in-context activations.
- Replaced the last two auto-generated heading anchors in `SUMMARIES.md`
  with explicit `<a id=…>` ones (`#mitra`, `#tabdpt-turbo`). All 13
  internal links are now anchor-backed and survive heading edits.

## 2026-08-05

Papers 41 → 43. Months added throughout and everything ordered by them;
`README.md` reorganised around the downstream-update commands.

- **Papers now carry their release month everywhere, and sort by it.**
  `SUMMARIES.md` headings and overview rows are `YYYY-MM` (column renamed
  Year → Date); `SYNTHESIS.md`'s timeline and appendix cards likewise. The
  thematic sections keep their argument order, which is not chronological by
  design. Months derive from the `papers/<year>/<MM>_` filenames, so the
  documents and the filesystem cannot disagree.
- Added **Hosseinzadeh 2026-05 — TabDPT-Turbo** (ICML FMSD workshop). The
  retrieval branch recanting: the lab that introduced retrieved contexts
  (LoCalPFN) and shipped FAISS retrieval in TabDPT removes it for
  long-context pretraining, reporting retrieval as 100×–1000× slower. It
  also stays **row-based**, declining the column-compress convergence —
  so that consensus is narrower than it looked. Ships as TabDPT v1.2 in
  `layer6ai-labs/TabDPT-inference`, already snapshot here, so no new dump.
  Recorded a source conflict: it says TabDPT used 112 datasets; TabDPT's own
  paper says **123** — the library keeps 123.
- Added **Bouadi 2026-05 — O'Prior, "Shaping the Prior"** (arXiv 2605.18971,
  code public). The first study to isolate prior design as the sole
  variable: architecture, optimizer, budget and evaluation fixed, only the
  synthetic task distribution varied — nanoTabPFN, 40,000 datasets per
  prior, nine variants against the TabPFN-v1/TabICL-v1/TabICL-v2
  generators. **Mechanism diversity is the strongest driver of transfer**;
  realism (incl. MCAR/MAR/MNAR missingness and target reshaping) and
  shift-stress are complementary but not interchangeable. Limits worth
  carrying: nano-scale only, and **classification-only**, so target
  reshaping is never tested on a regression target.
- **Two standing claims corrected because of O'Prior.** Weakness §2 said no
  paper runs the controlled comparison — half of it now exists, so the text
  scopes the gap to the real-CPT arm. "Open frontiers → Resolving the prior
  question" now credits O'Prior and lists the three arms still open,
  including whether prior design can be **domain-targeted** rather than
  generically realistic.
- **`README.md` reorganised around the two things a consumer needs.** The
  general introduction stays first; immediately after it, one "Using this
  library in a project" section gives the exact command chains for (1)
  adding the submodule to a new project and (2) updating an existing one to
  the latest version, one command per block, with the rarer operations
  (`--init` after clone, `submodule status`) collapsed. The duplicate
  section further down was removed so the two cannot drift.
- **Removed every `&&` from documented commands.** Windows PowerShell 5.1
  has no `&&`, so `git add tfm-library && git commit …` and
  `python -m venv .venv && .venv\Scripts\activate` were parser errors on
  the platform this repo is maintained from.
- **Fixed a wrong submodule URL** — the setup snippet said
  `andreasgoethals/tfm-library`; the real remote, and what both consuming
  projects use, is `andreasgoethals/TFM_Library.git`. Following the README
  verbatim would have failed.
- Added **CreditICL** to the consuming-projects list (pretraining-prior
  design on TabICL) and gave the table an *Angle* column so the two credit
  projects are distinguishable.
- Housekeeping: normalised `SUMMARIES.md` entry separators (41 entries had
  only 31); replaced auto-generated heading anchors with explicit
  `<a id=…>` ones where a heading change would silently break them;
  condensed this changelog and merged the five same-day 2026-08-04 sections
  into one, since the `(a)`–`(e)` suffixes ran opposite to the newest-first
  order.

## 2026-08-04

**⚠ Breaking for consumers: every paper path changed.** Papers are now
foldered by year and prefixed with their release month —
`papers/<year>/<MM>_Author_et_al._Title.pdf`, with extractions mirrored at
`papers/text/<year>/`. Update any reference to the old
`papers/YYYY_Author_Title.pdf` form.

- **Shared docs are now project-neutral by contract.** All CreditPFN
  content removed from `SUMMARIES.md` (31 blocks), `SYNTHESIS.md` (a whole
  section) and `REPOSITORIES.md`; mentions 90 → 0. Project notes now live
  in a downstream-only `PROJECT_SPECIFIC.md` (template shipped, filename
  gitignored so it can never dirty or be pushed to this repo).
- **`AGENTS.md` rewritten around the read-only boundary**: separate rules
  for working *inside* this repo (edit) versus *in a downstream project*
  (read only, `PROJECT_SPECIFIC.md` the sole exception). Scope stated as
  strictly tabular foundation models. Removed the stale "not public" claim.
- **`README.md` rewritten**: every script documented, submodule embedding
  and the two-step update explained, read-only rule stated.
- **Papers 31 → 41.** Added Nagler 2023 (PFN theory), den Breejen 2024
  (TabForestPFN), Thomas 2024 (LoCalPFN), Feuer 2024 (TuneTables), Bouadi
  2025/2026 (Orion-MSP, Orion-BiX), Spinaci 2025 (ConTextTab), Arazi 2025
  (TabSTAR), Balazadeh 2025 (CausalPFN), Tanna 2026 (credit-risk
  resampling), Kong & Das 2026 (Google TabFM, blog only — not a paper).
- **Dumps 16 → 22.** Added `TabICL.txt` (the standout: the only fully open
  TFM — prior generator, pretraining loop, Muon optimiser, 3-stage
  curriculum for v1 and v2), `NanoTabICL.txt`, `LoCalPFN.txt`,
  `TabSTAR.txt`, `CausalPFN.txt`, `TabForestPFN.txt`. All 19 refreshable
  dumps re-dumped; line counts refreshed.
- **All 41 text extractions regenerated.** 27 were Latin-1 with CRLF, so
  every non-ASCII author name was mangled (`Samuel Mu¨ller`) and UTF-8
  readers crashed. Now uniform UTF-8/LF. Also strips ICLR/NeurIPS
  line-number gutters (48% of one file).
- **New scripts:** `maintain.py` (runs everything, one summary),
  `check_zotero_sync.py` (read-only Zotero ↔ library consistency),
  `check_paper_versions.py` (newer arXiv versions). `extract_paper_text.py`
  gained `--check` with encoding/CRLF/gutter validation.
  `requirements.txt` added (no `pyproject.toml` — this is not a package).
- **`refresh_repositories.py`:** per-repository include/exclude filters
  (several TFM repos commit GBs of artifacts around a little source), and a
  new `SKIP_MANUAL` category for repos too large for gitingest's 60 s
  clone timeout.
- **`VSC Documentation.txt` documented as the one deliberate exception to
  the TFM-only scope — never remove it.** Every consuming project runs on
  VSC, so it is shared infrastructure knowledge.
- **Two permanent, expected warnings from `maintain.py`.** (1) The
  `On Finetuning…txt` shrink-guard FAIL is *correct*: upstream deleted its
  entire `exp/` directory including all 342 `report.json` reports, so this
  dump is now the only surviving copy — never `--force-shrink` it.
  (2) `TabForestPFN.txt` reports SKIP; refresh it with the sparse-clone
  recipe in the script docstring.

## 2026-07-17

Full consistency audit: docs cross-checked against the paper texts and code
dumps.

- **`TransformersCanDoBayesianInference.txt` re-dumped from its true
  upstream.** The refresh script had pointed it at the maintained successor
  (`SamuelGabriel/PFNs`), silently making it a byte-duplicate of `PFNS.txt`
  and losing the 2021 paper-era snapshot.
- **Factual corrections in `SUMMARIES.md`:** five wrong arXiv IDs (one
  pointed at an unrelated paper); the Hoo 2024 entry described the wrong
  experiment (features are timestamp-derived and lags *excluded*; eval is
  AutoGluon-TS vs Chronos, not M4/M5 vs ARIMA); nanoTabPFN is <500 lines;
  BETA used 186 TALENT datasets; TabICL's >10k-row win is on TALENT;
  Rubachev tested partial FT, not prefix-tuning.
- **`SYNTHESIS.md`:** 7 broken table-of-contents anchors; v2's prior is
  ~100M synthetic tables, not ~130M; "full FT beats PEFT" softened to
  "matches while converging fastest".
- **`REPOSITORIES.md`:** all stale line counts refreshed (15 of 16 wrong);
  line-number dump citations converted to symbol names per AGENTS.md rule 3;
  `TabPFN V2 Finetuning.txt` section rewritten for the current upstream.
- **`extract_paper_text.py`:** strips control bytes, which had made two
  extractions grep as binary.

## 2026-07-11

- Restructured for multi-project use: `LITERATURE.md` → `SUMMARIES.md`,
  `SUMMARY.md` → `SYNTHESIS.md`; human `README.md` + agent contract
  `AGENTS.md`; added `CHANGELOG.md` and `scripts/extract_paper_text.py`.
- Policy: papers are added only on the owner's explicit request (no
  proactive collecting; the earlier `WATCHLIST.md` was removed for this
  reason).
- Initial import from CreditPFN: 30 papers (PDF + text), 15 repository
  dumps, per-paper summaries, field synthesis, repository guide,
  standalone dump-refresh script.
