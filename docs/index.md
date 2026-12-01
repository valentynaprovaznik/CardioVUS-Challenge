---
layout: default
title: CardioVUS Challenge
---

> **STUDENT STARTER:** [Open the public Python project template](https://github.com/valentynaprovaznik/CardioVUS-Challenge/tree/main/CardioVUS_Student_GitHub_Starter/student_template)  
> **STUDENT DATA:** Download the complete dataset ZIP from your **course Moodle “Link for data”**. No external genomic-data downloads are necessary.

# CardioVUS Challenge — the project

> **29 November 2026 classroom release:** final student schema and dataset counts below supersede earlier drafts. Data ZIP is distributed through Moodle; GitHub hosts the code starter and instructions.

> **[CardioVUS leaderboard — evaluation in progress](LeaderBoard/)** · [GitHub leaderboard source](https://github.com/valentynaprovaznik/CardioVUS-Challenge/LeaderBoard)

**Computer-Aided Medical Diagnostics (MPA-PRM) — Application III: bioinformatics data**  
**Topic:** AI-assisted prioritization of genetic variants associated with inherited cardiomyopathies

> **Work:** teams of two Master's students · one four-hour graded session  
> **Session:** 13:00–17:00, in the computer lab · **Attendance:** compulsory  
> **Hand-in:** your team's private GitHub repository, frozen at 17:00 · **Points:** up to 10 course points  
> **Bring:** your laptop, GitHub account, a working Python/AI-agent environment and your MetaCentrum access if you plan to use it. Confirm access **before** the session.  
> **AI tools:** allowed and recommended in accordance with [BUT rules](https://www.vut.cz/uredni-deska/ai) and [Lab 6: Vibe coding](https://tomasvicar.github.io/AUI-public/labs/vibe-coding.html).

**Important:** This is a research-oriented *prioritization* exercise, not a medical diagnostic device. A model score does not establish that a VUS is pathogenic and must not be used for clinical decision-making.

## Key times

| Time | What happens |
|---|---|
| Before the session | Check GitHub access, Python environment, coding agent and MetaCentrum connection if needed |
| 13:00 | Project revealed; inspect the dataset and create your first Git commit |
| 14:00 | Working baseline and validation pipeline |
| 15:00 | Model comparison and systematic hyperparameter search |
| 16:00 | Final validation, VUS ranking, report, reproducibility checks |
| 16:45 | Run the hand-in checker; commit and push |
| **17:00** | **Repository snapshot taken; later pushes do not count** |
| After 17:00 | Instructor runs all submissions against the same hidden benchmark and publishes the leaderboard |

## The brief

A cardiogenetics laboratory investigates inherited cardiomyopathies. Next-generation sequencing identifies numerous DNA variants, including variants of uncertain significance (**VUS**). A human expert cannot examine every candidate in equal depth. The laboratory would like a computational tool that **ranks variants for further expert review**, taking into account genomic sequence context and available annotations.

Your team must develop a reproducible machine-learning pipeline that reads a batch of variants and returns a **priority score for every variant**. Higher scores should place variants that resemble established pathogenic or likely pathogenic examples earlier in the review queue.

The challenge focuses on **sarcomeric hypertrophic cardiomyopathy (HCM)** to keep the molecular mechanisms and gene–disease relationships sufficiently coherent for a four-hour exercise. The core gene set is: `MYH7`, `MYBPC3`, `TNNT2`, `TNNI3`, `TPM1`, `ACTC1`, `MYL2`, `MYL3`. These are a teaching panel, **not** a complete diagnostic gene panel. Other cardiomyopathies (DCM, ARVC/ACM and restrictive forms) are possible extensions, not part of this round's primary leaderboard.

### Two connected tasks

1. **Competition task (objectively scored).** Learn from variants already classified as pathogenic/likely pathogenic (**P/LP**, label `1`) or benign/likely benign (**B/LB**, label `0`). Your algorithm will be evaluated on previously unseen labeled examples. These classifications are imperfect reference labels, not experimentally verified ground truth.
2. **Clinical-research task (not given invented labels).** Run the same trained model on real **VUS** and provide a ranked shortlist for manual review. VUS do **not** become P/LP or B/LB because your model scores them highly or poorly.

Your work should demonstrate that you can understand the input data, engineer biologically sensible features, train and validate an algorithm, avoid data leakage, and explain what its results do and **do not** mean.

## What you get — complete prepared data

**All required genomic data are supplied by the instructor in Moodle, under “Link for data”.** Download the data-only ZIP and extract its `data/` folder into the team's `student_template/` project folder. There is **no need to download reference FASTA, VCF, ClinVar, gnomAD or Ensembl VEP data**, and there is no need to run an external genomic annotation pipeline. The datasets contain the reference 101-base context and population-frequency annotations already.

| File in Moodle data ZIP | Number of variants | Purpose |
|---|---:|---|
| `data/train.csv` | 478 | Supervised fitting: 180 provisional P/LP (1), 298 provisional B/LB (0) |
| `data/validation.csv` | 155 | Supervised model selection: 59 provisional P/LP, 96 provisional B/LB |
| `data/vus.csv` | 4,185 | Unclassified variants to rank; **no labels** |
| `data/smoke.csv` | 12 | Unlabeled format check, sampled from validation |
| `data/DATA_DICTIONARY.md` | — | Exact data dictionary and missing-value handling |
| `data/SOURCES.md` | — | Provenance, versions and scientific limitations |
| **Hidden instructor test** | **155** | **Never supplied to students**; used for the final leaderboard |

The permitted feature schema is the **actual CSV header**, not illustrative VEP metadata:

| Column | Meaning |
|---|---|
| `variant_id` | Anonymous unique identifier; not a ClinVar accession |
| `gene` | One of `MYH7`, `MYBPC3`, `TNNT2`, `TNNI3`, `TPM1`, `ACTC1`, `MYL2`, `MYL3` |
| `ref`, `alt` | Reference and substituted GRCh38 nucleotide |
| `sequence_101bp` | 101-character **reference** DNA sequence; `sequence_101bp[50] == ref` |
| `protein_position` | MANE transcript residue position where defined |
| `gnomad_af` | Exome frequency where available, otherwise genome frequency |
| `gnomAD_exomes_AF` | gnomAD v4.1.1 exome allele frequency |
| `gnomAD_genomes_AF` | gnomAD v4.1.1 genome allele frequency |
| `gnomAD_genomes_AF_grpmax` | Highest frequency across the included genomic ancestry groups |
| `label` | **Only in train and validation**: 1 = provisional P/LP, 0 = provisional B/LB |

**Missing AF is not zero.** Empty feature values are expected; process them explicitly. The sequence contains the REF base at the middle, **not the ALT base**. Detailed VEP `consequence` and `impact` fields, ClinVar accessions, positions and review categories are intentionally **not included**. Any reference to those columns in older preliminary project documents is superseded by this schema.

**Use-case limitation:** This is a fixed, reproducible **educational machine-learning benchmark**. Labels were automatically screened for HCM relevance from public ClinVar submissions but were not manually adjudicated. Validation metrics are not clinical pathogenicity accuracy. The unlabeled VUS set is for prioritization only.

### Get the starter code

[**Open the student template in this GitHub repository**](https://github.com/valentynaprovaznik/CardioVUS-Challenge/tree/main/CardioVUS_Student_GitHub_Starter/student_template/) — the starter `train.py` and `predict.py` are intentionally unfinished and must be implemented by the team. The Moodle ZIP supplies the `data/` directory, which the public repository does **not** contain.

Typical layout after downloading the Moodle data ZIP:

```text
student_template/
    data/
        train.csv
        validation.csv
        vus.csv
        smoke.csv
        DATA_DICTIONARY.md
        SOURCES.md
    train.py
    predict.py
    check_handin.py
    README.md
    pyproject.toml
```

## Your mission

### A. Understand and check the data

Inspect gene distribution, class balance, missing values, sequence length, duplicate IDs and allele consistency. Verify for every usable sequence that the nucleotide in the center agrees with `ref`. Explain any records that are excluded or imputed. An empty allele-frequency field must never be treated automatically as a frequency of zero.

### B. Build a working baseline

Start with a simple, reproducible approach such as regularized logistic regression or a tree ensemble. You may use provided annotations and engineer new features from the 101-nucleotide context (e.g. GC content, central trinucleotide, substitution class or short k-mer frequencies). Using a pretrained genomic language model is optional, **not required**, and will not compensate for data leakage or an invalid evaluation.

Create a single command that predicts on *any* new batch conforming to the schema:

```bash
python predict.py --input <variants.csv> --model <model.joblib> --output <predictions.csv>
```

The output must contain **exactly one row per input variant**, with the original identifier and a finite numerical score:

```csv
variant_id,score
CVS000001,0.784
CVS000002,0.126
```

These are **illustrative numbers for a file format**, not real genomic results. The score is a *relative review-priority score*: higher means higher priority. Unless you demonstrate calibration, do not call it a clinical probability of pathogenicity.

### C. Train, compare and optimize

- Compare at least **two** modeling approaches, one of which may be a simple baseline.
- Conduct a systematic hyperparameter search, preferably with **Optuna**, over at least **three** hyperparameters and **eight** trials. Include at least one categorical or integer parameter.
- Select features, tune parameters and decide score transformations using **training and validation data only**. Never use hidden test data during development.
- Record each trial in `hpo/trials.csv` and state the search space, objective, seed and computational budget in the report.
- Prefer methods that can train and predict on a normal lab computer in minutes. MetaCentrum is available when more compute is genuinely justified.

### D. Evaluate critically

Report **average precision (AP; area under the precision–recall step curve)** and **nDCG@50**, with positive class = P/LP. Add at least one further diagnostic (e.g. recall among the top 50 variants, a PR curve, or analysis by gene). For AP, report a 95% bootstrap confidence interval from validation data if both classes are present in each bootstrap sample. Do not select thresholds on the hidden test set.

Explain the main sources of bias: selected genes, inconsistent curation, limited positive examples, class prevalence, sequence-independent label evidence, and possible similarity between training and validation variants.

### E. Prioritize actual VUS

Apply your final pipeline to **all variants in `data/vus.csv`** and save `vus_ranked.csv` with `variant_id`, `score`, and `rank`, ordered highest first. In your report, discuss your **top ten** VUS and offer a small set of plausible reasons based on available features. Clearly distinguish feature-based explanations from experimental or clinical evidence.

**Never automatically relabel a VUS as pathogenic or benign.** Further ACMG/AMP- and ClinGen-based review, clinical phenotype, segregation, population data, functional evidence and expert interpretation would be needed.

## The hidden competition

After the deadline, we run your saved model and your documented `predict` command on a **hidden dataset**, which uses the same feature schema as the files you received. The hidden file contains no classifications visible to you. The instructor retains its reference labels separately.

The leaderboard score is:

\[
S = 0.60 \times \operatorname{nDCG@50} + 0.40 \times \operatorname{AP}
\]

Both metrics are evaluated with **P/LP = positive**; `S` ranges from 0 to 1, and **higher is better**. nDCG@50 rewards placing relevant variants near the top of the review queue. AP summarizes precision–recall performance across the complete ranked batch. The same hidden dataset, metric implementation, and runtime conditions are used for every team.

A submission is valid only if it predicts exactly once for every provided `variant_id`, returns finite scores, and finishes within the announced CPU/memory/time limits. If predictions fail, the leaderboard component is zero. No hidden-test labels may be used for training or hyperparameter selection.

**Fair-comparison note:** The hidden benchmark tests agreement with established variant classifications in a selected dataset; it does not demonstrate that your algorithm can reclassify VUS or predict clinical outcomes. The positive fraction in the benchmark is defined by dataset construction and is **not** the prevalence of pathogenic variants in clinical screening.

## Getting started, step by step

**Before the session:** Download the complete data ZIP from Moodle's “Link for data” resource; genomic data do not need external downloads. Review [Lab 6: Vibe coding](https://tomasvicar.github.io/AUI-public/labs/vibe-coding.html). Check that your agent, GitHub authentication and MetaCentrum access work. Do not place API keys or personal credentials into project files. Use `uv` for a local Python environment and `git`/`gh` for version control as practiced in Lab 6.

**During the session:**

1. Create or open your team's **private GitHub repository** and invite the course's designated evaluator (the exact GitHub handle will be supplied by the instructor).
2. Copy the [student template](https://github.com/valentynaprovaznik/CardioVUS-Challenge/tree/main/CardioVUS_Student_GitHub_Starter/student_template/), extract the Moodle ZIP so that `data/train.csv` etc. are inside the project, create `PLAN.md`, inspect `data/DATA_DICTIONARY.md`, and commit the initial state.
3. Implement a baseline, test it on `smoke.csv`, and commit.
4. Add feature engineering, model comparison and systematic optimization; commit working stages and push periodically.
5. Save your trained model, `vus_ranked.csv`, logged trials, and report; verify predictions from a fresh process.
6. Run `python check_handin.py`, fix missing items, and push to the default branch **before 17:00**.

You may use an agent such as Claude Code, Codex or another supported tool. As in Lab 6, **you determine the objective, inspect the generated code, execute tests and remain responsible for every result**. Each team member must be able to explain the final pipeline.

## What you hand in

Only the state of your private GitHub repository at **17:00** counts. It must contain:

```text
README.md             Setup, Train, Predict, Hyperparameter search
train.py              or documented equivalent training command
predict.py            required prediction interface
hpo/trials.csv        all search trials, including unsuccessful trials
models/               trained model or reproducible training artifacts
vus_ranked.csv        all provided VUS ranked by score
report.md             at most 3 pages / approximately 1,500 words
PLAN.md               decisions, tests, and division of work
pyproject.toml        version-constrained package dependencies; commit uv.lock if using uv
```

The `README.md` must give **commands that work from a clean environment**, without API keys or a previously configured Python session; after dependencies are installed, inference must also work offline. Do not commit full ClinVar downloads, large reference genomes, private patient data, `.venv/`, API keys or temporary files.

### Report to the cardiogenetics laboratory

Write for an interdisciplinary audience. Include: intended use; what the data represent; preprocessing and excluded data; feature engineering; model comparison; validation metrics and uncertainty; hyperparameter search; the ten highest-ranked VUS and why they were prioritized; likely failures; reproducibility; contributions of both students; and a precise declaration of which AI tools were used for what.

## Grading — maximum 10 course points

| Part | Assessment | Rubric points |
|---|---|---:|
| A | **Hidden leaderboard:** `70 × S` (same test and evaluation script for all teams) | 70 |
| B | Executable prediction interface, complete output, reproducibility and hand-in checks | 15 |
| C | Data audit, validation design, comparison of models and systematic hyperparameter search | 10 |
| D | Concise, scientifically responsible report; explanation by both students; AI-use disclosure | 5 |
| **Total** | **Rubric points / 10 = course points** | **100** |

The leaderboard orders teams by `S`. In a tie, higher nDCG@50 wins, followed by higher AP. Invalid or missing predictions receive 0 in Part A; independently assessable work in Parts B–D can still earn points. Academic-integrity violations are handled under university rules.

## Acknowledgement and scientific references

The exercise uses public, de-identified genomic reference resources; it is **not** a patient-level clinical study. Follow the reuse and attribution terms attached to each dataset. Acknowledge e-INFRA CZ / MetaCentrum if those resources are used, following the provider's instructions.

- Krebsová A, Kutílková E, Kubánek M, et al. *Genetic testing in cardiology: updated consensus and recommendations.* Cor Vasa. 2025;67:511–534. DOI: [10.33678/cor.2025.084](https://doi.org/10.33678/cor.2025.084).
- NCBI ClinVar: [downloads](https://www.ncbi.nlm.nih.gov/clinvar/docs/downloads/) and [data use](https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/).
- ClinGen: [gene–disease validity](https://search.clinicalgenome.org/kb/gene-validity), [curation downloads](https://search.clinicalgenome.org/kb/downloads) and [Cardiomyopathy VCEP](https://www.clinicalgenome.org/affiliation/50002/).
- Richards S, Aziz N, Bale S, et al. [ACMG/AMP standards for sequence variant interpretation](https://pmc.ncbi.nlm.nih.gov/articles/PMC4544753/). *Genetics in Medicine*. 2015;17:405–423.
- Ensembl Variant Effect Predictor: [VEP documentation](https://www.ensembl.org/info/docs/tools/vep/index.html).
- GENCODE: [human reference genome / annotations](https://www.gencodegenes.org/human/).

**This challenge is for education and research only. No clinical decisions may be based on the output.**
