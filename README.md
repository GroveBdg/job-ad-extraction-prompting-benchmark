# LLM Prompting Strategies for Job Advertisement Information Extraction

This project benchmarks three prompting strategies, two system prompt variants, and two Mistral models for extracting structured data from job advertisements.

---

## Overview

Unstructured job postings contain valuable signals — seniority level, location, salary, required skills — but extracting them reliably at scale is non-trivial. This project evaluates how prompting strategy and model size affect extraction quality using 100 real job advertisements.

The benchmark evaluates 12 experimental configurations (2 models × 2 system prompts × 3 prompting strategies), producing 1,200 structured extraction runs.

### Research Questions

- Does few-shot prompting outperform zero-shot for structured extraction?
- Does Chain-of-Thought prompting improve extraction accuracy?
- Does a larger model (Mistral Large) consistently outperform a smaller one (Mistral Small)?
- Does a more detailed system prompt improve results over a basic one?

---

## Dataset

- **Source**: SQLite database (`data_jobs.db`) with 3946 job advertisements
- **Evaluation set**: First 100 advertisements (`ORDER BY id LIMIT 100`)
- **Few-shot examples**: Ads id=3648 and id=3311 (outside the evaluation set, id > 100)
- **Fields extracted**: Seniority Level, Location, Salary, Technical Skills, Job Role, Contract Type, Specialization, Industry, Team Structure, original_title
- **Fields evaluated**: Seniority Level, Location, Salary, Technical Skills

### Ground Truth

Ground truth is sourced directly from the database. Key caveats:

- **Salary**: 75% of ads in the evaluation set have salary provided as an external estimate by the job board, not stated in the ad text itself. Since clean_norm_blocks_json strips this boilerplate, the model never sees it. Only 22 ads state salary explicitly in the posting. The low overall accuracy (~17%) is therefore expected — it reflects data availability, not model capability.
- **Seniority**: 11% of ads in the evaluation set have level tagged as `Undefined` in the database. These are excluded from seniority accuracy calculations.
- **Non-Latin scripts**: 9 ads across the full database are written in Korean, Japanese, Chinese, or Arabic, of which 1 falls within the evaluation set (id=70). These are a systematic source of extraction errors.

---

## Models

| Model | API identifier |
|---|---|
| Mistral Small | `mistral-small-2506` |
| Mistral Large | `mistral-large-2512` |

Both models run at `temperature=0` for deterministic output and a `max_tokens=9000` limit.

---

## Prompting Strategies

### System Prompt Variants

**Basic** — minimal instructions focused on output format and normalization rules:
- Return only valid JSON with all fields
- Seniority must be one of: `Junior`, `Mid`, `Senior`, `Executive`
- Location format: `"City, Country"`
- Salary: annual gross USD as `"min-max"`, convert currencies and hourly/monthly rates

**Detailed** — adds a senior HR analyst persona, explicit field definitions, and mapping guidance (e.g., Lead/Principal → closest standard seniority level).

### Extraction Strategies

**Zero-Shot** — job ad + schema, no examples.

**Few-Shot** — two real job ad examples with expected JSON output prepended to the prompt:
- Example 1: id=3648 — Junior Data Analyst, Jakarta, Indonesia (`"Salary": "48000-67000"`)
- Example 2: id=3311 — Senior Machine Learning Engineer, Bengaluru, India (`"Salary": "131000-201000"`)

Both examples are outside the evaluation set to prevent data leakage.

**Chain-of-Thought (CoT)** — instructs the model to reason internally before producing output:
*"Carefully analyze the text and reason internally about each field before producing the final answer.
Do NOT reveal your reasoning."*

---

## JSON Schema

```json
{
  "original_title": null,
  "Job Role": null,
  "Seniority Level": null,
  "Contract Type": null,
  "Location": null,
  "Specialization": [],
  "Industry": null,
  "Technical Skills": [],
  "Team Structure": null,
  "Salary": null
}
```

---

## Results

### Mistral Small — Accuracy Heatmaps

**Basic prompt:**

![Accuracy of Extraction Strategies - Basic - Mistral Small](assets/Accuracy_of_Extraction_Strategies_Basic_Mistral_Small.png)

**Detailed prompt:**

![Accuracy of Extraction Strategies - Detailed - Mistral Small](assets/Accuracy_of_Extraction_Strategies_Detailed_Mistral_Small.png)

**Basic vs Detailed comparison:**

![Accuracy Comparison Basic vs Detailed - Mistral Small](assets/Accuracy_Comparison_Basic_vs_Detailed_Mistral_Small.png)

---

### Mistral Large — Accuracy Heatmaps

**Basic prompt:**

![Accuracy of Extraction Strategies - Basic - Mistral Large](assets/Accuracy_of_Extraction_Strategies_Basic_Mistral_Large.png)

**Detailed prompt:**

![Accuracy of Extraction Strategies - Detailed - Mistral Large](assets/Accuracy_of_Extraction_Strategies_Detailed_Mistral_Large.png)

**Basic vs Detailed comparison:**

![Accuracy Comparison Basic vs Detailed - Mistral Large](assets/Accuracy_Comparison_Basic_vs_Detailed_Mistral_Large.png)

---

### Model Comparison — Delta Table (Large minus Small)

![Delta Table](assets/Delta_table.png)

## Key Findings: Mistral Large vs Mistral Small

Delta table shows the difference in extraction accuracy between **Mistral Large** (`mistral-large-2512`) and **Mistral Small** (`mistral-small-2506`) across all 6 strategies (basic/detailed × zero\_shot/few\_shot/cot).

Positive values indicate Large is better, negative values indicate Small is better.

- **Location**: Mixed results — Large better in Zero-Shot and CoT (+6–14pp detailed), but Small better in Few-Shot (−9pp basic). Large handles location without examples; Small benefits more from them.
- **Skills**: Small consistently better across all strategies (−1–11pp). Largest gap in Zero-Shot and CoT Basic (−10pp).
- **Seniority**: Large better only in Few-Shot (+3–7pp). Zero-Shot and CoT show no meaningful difference.
- **Salary**: No meaningful difference (0–2pp) — expected, as salary is rarely stated explicitly in job postings.

---

### Seniority Confusion Matrices

**Mistral Small:**

![Confusion Matrix - Mistral Small](assets/Confusion_matrix_heatmap_for_seniority_level_predictions_Mistral_Small.png)

**Mistral Large:**

![Confusion Matrix - Mistral Large](assets/Confusion_matrix_heatmap_for_seniority_level_predictions_Mistral_Large.png)

The dominant error pattern for both models is **Mid predicted as Senior** and **Junior predicted as Mid or Senior**. This reflects a systematic upward bias — models infer seniority from implied complexity of requirements rather than explicit labels, and tend to overestimate level. Entry-level / Junior ads are the hardest: Small misclassifies 38/65 Junior ads as Mid-level; Large misclassifies 32/66.

---

### Distribution of Errors per Job Ad

**Mistral Small:**

![Distribution of Errors - Mistral Small](assets/Distribution_of_errors_per_job_ad_across_all_6_strategies_Mistral_Small.png)

**Mistral Large:**

![Distribution of Errors - Mistral Large](assets/Distribution_of_errors_per_job_ad_across_all_6_strategies_Mistral_Large.png)

The error distribution is bimodal — a minor cluster of ads with 5–10 errors 
(difficult but extractable) and a larger cluster with 11–18 errors 
(systematic failures). The high-error cluster consists of:

- Ads written entirely in non-English languages (Spanish, Portuguese, Korean)
- Ads with no structured content after HTML cleaning — only navigation and button elements remain
- Ads where ground truth seniority is `Undefined`, making all 6 seniority predictions incorrect by definition

---

## Key Findings Summary

**Few-Shot prompting is generally the strongest strategy** — consistently improves Location accuracy (+15pp for Small basic) and nearly eliminates `null` for `original_title` (62% → 1% null for Small basic). The examples help the model understand that `original_title` must always be populated.

**CoT provides no measurable benefit** — CoT does not improve accuracy compared to Zero-Shot for either model across the evaluated fields. This suggests that the instruction "reason internally" does not trigger additional reasoning behavior in these models without a dedicated reasoning mechanism (e.g., extended thinking tokens).

**Detailed prompt helps Large more than Small** — for Location, Large detailed zero-shot reaches 55% accuracy vs 41% for Small detailed zero-shot (+14pp). For Small, the detailed prompt provides marginal gains.

**Salary accuracy (~17%) reflects a data quality issue**, not a model failure. 75% of ads 
in the evaluation set have salary provided as an external estimate by the job board, 
not stated in the ad text itself — the model never sees it.

**Seniority errors are partially ground truth errors** — some ads tagged as Junior in the database use language (contract type, salary range) that implies a higher level. The model reads only the ad text and cannot access these external signals.

**No single best setup** — Small+Few-Shot wins on Location; Large+Detailed wins on Location 
without examples; Large+Few-Shot wins on Seniority. For Skills, Small has a slight edge 
in Few-Shot (1–4pp), but the largest gap favors Small in Zero-Shot and CoT (up to 11pp). 
The optimal choice depends on which fields matter most for a given use case.

---

## Evaluation Methodology

**Seniority** — exact match after normalization. Ads with `Undefined` GT excluded from denominator.

**Location** — case-insensitive bidirectional substring match with common alias normalization (e.g., `US` → `United States`, `UK` → `United Kingdom`).

**Salary** — match within ±$5,000 tolerance on both min and max values. Handles string, dict, and numeric formats.

**Technical Skills** — match if model identifies more than 50% of the smaller set (GT or model output). Normalized for common abbreviations (`ML`, `AI` → `machine learning`; `NLP` → `natural language processing`; 
`CV` → `computer vision`; `DL` → `deep learning`; `BI` → `business intelligence`).

**Seniority normalization** maps ground truth labels and accepted model outputs to the 4-level schema:

| Ground Truth label | Schema value | Accepted model outputs |
|---|---|---|
| Entry-level / Junior | Junior | Junior, Entry, Associate, 0-2 |
| Mid-level / Intermediate | Mid | Mid, Middle, Intermediate, 3-5 |
| Senior-level / Expert | Senior | Senior, Expert, Lead, Principal, Manager, Staff, 5-7 |
| Executive-level / Director | Executive | Executive, Director, Head, 8+ |

---

## Limitations

- Evaluation set limited to 100 ads — sufficient for directional findings, not for statistical significance testing between strategies with small accuracy differences (< 5pp).
- CoT hidden reasoning cannot be verified — it is unknown whether the model activates any internal reasoning chain in response to the instruction.
- Salary ground truth mixes explicit and estimated values — a cleaner evaluation would restrict salary accuracy to ads with explicit salary only.
- Non-English ads (e.g. Spanish, Portuguese) and ads in non-Latin scripts (Korean, Arabic) systematically score near zero across all fields — removing them from the evaluation set would raise overall accuracy figures by several percentage points.

---

## Requirements

```
mistralai
pandas
matplotlib
seaborn
ipython-sql
tqdm
```

A valid Mistral API key is required. Set it as `MISTRAL_API_KEY` in your environment or in the notebook.

---

## Reproducibility

The repository includes the full model outputs:

- `results_small.json`
- `results_large.json`

These files contain the model outputs for all evaluated configurations.

The evaluation notebooks load these files directly, skipping the API call cells, and reproduce:

- accuracy metrics
- confusion matrices
- error distributions
- all plots shown in the README

To reproduce the analysis:

1. Install the required dependencies.
2. Open the notebooks:
   - `mistral_small_2506_model_comparison.ipynb`
   - `mistral_large_2512_model_comparison.ipynb`
3. Skip the cells that perform API calls. Run the cell that loads the saved results from JSON:
   - `results = json.load(...)`
4. Run the remaining evaluation and visualization cells.

