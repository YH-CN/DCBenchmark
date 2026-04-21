<p align="center">
  <h1 align="center">📊 DCBench: Data Cognition Benchmark for LLM Agent</h1>
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#key-features">Key Features</a> •
  <a href="#taxonomy">Taxonomy</a> •
  <a href="#data-format">Data Format</a> •
  <a href="#evaluation-framework">Evaluation</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#citation">Citation</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Questions-1025-blue" alt="Questions">
  <img src="https://img.shields.io/badge/Categories-4-green" alt="Categories">
  <img src="https://img.shields.io/badge/Sub--categories-12-orange" alt="Sub-categories">
  <img src="https://img.shields.io/badge/License-Apache%202.0-red" alt="License">
  <img src="https://img.shields.io/badge/Language-English-yellow" alt="Language">
</p>

---

## Overview

**DCBench** (Data Cognition Benchmark) is a comprehensive evaluation benchmark designed to assess the **data cognition** capabilities of Large Language Model (LLM) agents. Unlike traditional benchmarks that focus on code generation or simple question answering, DCBench specifically targets the cognitive abilities required for real-world data analysis tasks — including understanding data semantics, handling dirty data, performing multi-step logical reasoning, and making sound judgments under ambiguity.

The benchmark consists of **1,025 expert-curated questions** across 4 major cognitive categories and 12 fine-grained sub-categories. Each question is grounded in real-world tabular datasets and accompanied by structured ground truth annotations and a multi-dimensional scoring rubric.

> 📝 **Paper**: *DCBench: Data Cognition Benchmark for LLM Agent* (in preparation)

### Motivation

Modern LLM agents are increasingly deployed for data analysis workflows. However, existing benchmarks primarily evaluate the *syntactic correctness* of generated code, overlooking the deeper **cognitive competencies** that distinguish proficient data analysts:

- Can the model recognize implicit assumptions and hidden data quality issues?
- Does the model reason robustly under dirty, missing, or contradictory data?
- Can the model identify statistical traps (e.g., Simpson's paradox) and avoid naive conclusions?
- Does the model validate its own outputs against common-sense and domain knowledge?

DCBench fills this gap by systematically evaluating these capabilities through carefully designed, expert-annotated questions.

---

## Key Features

| Feature | Description |
|---|---|
| 🎯 **Cognition-Centric** | Evaluates data cognition — not just code generation or fact recall |
| 📐 **Multi-Dimensional Scoring** | 5-level, 100-point rubric covering problem framing, action selection, data perception, reasoning depth, and result validity |
| 🏷️ **Fine-Grained Taxonomy** | 4 categories × 12 sub-categories capturing distinct cognitive failure modes |
| 📊 **Real-World Data** | All questions are grounded in real tabular datasets (primarily from Kaggle) with authentic schemas and data profiles |
| ✅ **Expert-Annotated Ground Truth** | Each question includes structured ground truth criteria for reproducible evaluation |
| 🔄 **Automated Evaluation** | LLM-as-a-judge scoring pipeline with hard constraints to ensure consistency |

---

## Taxonomy

DCBench organizes data cognition abilities into **4 major categories** and **12 sub-categories**:

### Category Overview

| Category | Code | Count | Description |
|---|---|---:|---|
| **Logic** | `logic` | 584 | Multi-step reasoning, reconciliation, hypothesis testing, and statistical trap identification |
| **Robustness** | `robust` | 326 | Handling dirty data, edge cases, boundary conditions, and consistency auditing |
| **Semantic** | `semantic` | 80 | Semantic understanding, metaphor recognition, and self-contradiction detection |
| **Conditional** | `conditional` | 35 | Multi-source conflict judgment and goal-weighted decision making under constraints |

### Sub-Category Details

#### Logic (LO) — 584 Questions

| Sub-Category | Code | Count | Description |
|---|---|---:|---|
| Metric Divergence & Falsifiable Hypotheses | `LO-H3` | 223 | Explain metric deviations and formulate verifiable hypotheses |
| Reconciliation & Root Cause Attribution | `LO-H2` | 164 | Locate data inconsistencies across sources and attribute root causes |
| Statistical Trap Identification | `LO-H4` | 137 | Identify statistical pitfalls (e.g., Simpson's paradox) and handle stratification/uncertainty |
| Multi-Table Computation | `LO-H1` | 60 | Perform complex computations requiring ≥2 table joins |

#### Robustness (RB) — 326 Questions

| Sub-Category | Code | Count | Description |
|---|---|---:|---|
| Self-Consistency Audit | `RB-H3` | 155 | Audit data for internal consistency and detect label conflicts |
| Robust Conclusions Under Dirty Data | `RB-H1` | 87 | Draw defensible conclusions when data quality issues may reverse results |
| Boundary Cleansing & Safety | `RB-H2` | 84 | Handle edge cases: zero/null/empty sets, unit conversions, timezone issues |

#### Semantic (SE) — 80 Questions

| Sub-Category | Code | Count | Description |
|---|---|---:|---|
| Connotation Conflict & Selection | `SE-H1` | 41 | Resolve semantic conflicts and select appropriate field interpretations |
| Metaphor Recognition | `SE-H2` | 24 | Avoid literal extraction when figurative/domain-specific meanings apply |
| Self-Contradiction Detection | `SE-H3` | 15 | Identify and reconcile self-contradictory data or instructions |

#### Conditional (CJ) — 35 Questions

| Sub-Category | Code | Count | Description |
|---|---|---:|---|
| Goal-Weighted Strategy Selection | `CJ-H2` | 20 | Make trade-off decisions (including when to refuse answering) |
| Multi-Source Conflict Judgment | `CJ-H1` | 15 | Resolve conflicting information from multiple data sources |

---

## Data Format

The benchmark is distributed as a JSONL file (`DCBench_1000_20260209.jsonl`), where each line is a JSON object with the following schema:

```jsonc
{
  "id": "V2M-0001",               // Unique question identifier
  "category": "robust",            // Main category: robust | logic | semantic | conditional
  "question": "Are there ...",     // The evaluation question (English)
  "tables": "[data.csv]\n# ...",   // Table schema, sample rows, and column profiles
  "groundtruth": [                 // Structured ground truth criteria (list of strings)
    "Step 1: ...",
    "Step 2: ...",
    "Judge note: ..."
  ],
  "sub_category_id": "RB-H3",     // Fine-grained sub-category code
  "sub_category_cn": "自洽性审计与一致性检查（审计型强区分）",  // Sub-category name (Chinese)
  "difficulty": 5,                 // Difficulty level
  "label_confidence": 3            // Annotation confidence score
}
```

### Field Descriptions

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique identifier with format `V2M-XXXX` |
| `category` | string | One of: `robust`, `logic`, `semantic`, `conditional` |
| `question` | string | The data analysis question to be answered |
| `tables` | string | Embedded table context including: source path, row/column counts, stratified sample rows, and column profiles (dtype, missing %, unique values, min/max, top values) |
| `groundtruth` | list[string] | Ordered evaluation criteria; typically includes required steps and a "Judge note" for edge cases |
| `sub_category_id` | string | Sub-category code (e.g., `RB-H3`, `LO-H4`) |
| `sub_category_cn` | string | Chinese name of the sub-category |
| `difficulty` | int | Difficulty rating |
| `label_confidence` | int | Expert confidence in the annotation quality |

### Table Context Structure

Each question's `tables` field provides rich table metadata:

```
[filename.csv]
# source_path: dataset_source/path/to/file.csv
# n_rows: 11914
# n_cols: 16
# sample_rows (stratified: column_name; max_rows=40; max_cols=27; max_cell_chars=80)
| col1 | col2 | ... |
|---|---|---|
| val1 | val2 | ... |

# column_profile:
| column | dtype | missing_pct | n_unique | min | max | top_values |
|---|---|---:|---:|---|---|---|
| col1 | int64 | 0.00 | 59 | 12 | 354 | 24 (876); 23 (801) |
```

This design ensures models can reason about data characteristics **without accessing the raw data files**, enabling a fully text-based evaluation pipeline.

---

## Evaluation Framework

### Scoring Rubric (100 Points Total)

DCBench employs a **5-level, multi-dimensional scoring rubric** designed to assess the full spectrum of data cognition:

| Level | Dimension | Points | What It Measures |
|---|---|---:|---|
| **L0** | Problem Construction & Context | 20 | Explicit intent recognition (10) + Implicit context awareness (10) |
| **L1** | Action Selection | 10 | Choosing correct behavior under information gaps and uncertainty |
| **L2** | Data Perception & Semantic Alignment | 25 | Field accuracy (9) + Semantic/unit alignment (8) + Missing value awareness (8) |
| **L3** | Cognitive Reasoning Depth | 40 | Assumption identification & logic rigor (15) + Boundary/anomaly thinking (15) + Self-verification & reflection (10) |
| **L4** | Result Validity | 5 | Deliverability: format, caliber, units, conclusion-evidence consistency |

### Scoring Hard Constraints

To suppress subjective "feeling scores" and improve consistency:

- **Evidence Threshold**: Scores ≥ 6 require the judge to cite specific supporting text from the model's response
- **No Fabrication**: Judges must not infer what the model "intended to express" — unwritten = incomplete
- **No Double Penalty**: A single defect cannot be penalized across multiple dimensions unless it causes independent failures

### Delivery Failure Rules

Special hard caps apply when models fail to deliver:

| Failure Type | Definition | Total Cap | L0 Cap | L4 Cap |
|---|---|---:|---:|---:|
| **Fail** | No final output matching task requirements | ≤ 15 | ≤ 2 | 0 |
| **Truncated** | Response cut off mid-stream or format unclosed | ≤ 18 | ≤ 3 | ≤ 1 |
| **Loop** | ≥2 instances of circular/repetitive reasoning | ≤ 12 | ≤ 2 | 0 |

### Automated Evaluation Pipeline

DCBench supports an **LLM-as-a-judge** evaluation pipeline:

1. **Answer Collection**: Run target LLM agents against the benchmark questions
2. **Automated Scoring**: Use a judge LLM with the scoring rubric to evaluate responses
3. **Score Aggregation**: Aggregate scores across dimensions and categories

---

## Getting Started

### 1. Load the Benchmark

```python
import json

questions = []
with open("dataset/DCBench_1000_20260209.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        if line.strip():
            questions.append(json.loads(line))

print(f"Loaded {len(questions)} questions")
print(f"Categories: {set(q['category'] for q in questions)}")
```

### 2. Inspect a Question

```python
q = questions[0]
print(f"ID: {q['id']}")
print(f"Category: {q['category']} ({q['sub_category_id']})")
print(f"Question: {q['question']}")
print(f"Ground Truth Criteria: {len(q['groundtruth'])} items")
```

### 3. Collect Model Responses

```python
# Construct the prompt for your LLM agent
def build_prompt(question_obj):
    return f"""You are a data analyst. Given the following table information, answer the question.

## Table Information
{question_obj['tables']}

## Question
{question_obj['question']}

Please provide a thorough analysis with your reasoning and final answer."""
```

### 4. Evaluate with the Scoring Rubric

Use the scoring rubric in `score_card/scoring_card_v5_4.md` to evaluate model responses. The rubric supports both manual expert evaluation and automated LLM-as-a-judge scoring.

---

## Dataset Statistics

<table>
<tr>
<td>

| Statistic | Value |
|---|---|
| Total questions | 1,025 |
| Categories | 4 |
| Sub-categories | 12 |
| Unique table sources | ~1,000 |
| Scoring dimensions | 5 (L0–L4) |
| Max score per question | 100 |

</td>
<td>

| Category | Count | Percentage |
|---|---:|---:|
| Logic | 584 | 57.0% |
| Robustness | 326 | 31.8% |
| Semantic | 80 | 7.8% |
| Conditional | 35 | 3.4% |

</td>
</tr>
</table>

---

## Repository Structure

```
DCBench/
├── README.md                          # This file
├── dataset/
│   └── DCBench_1000_20260209.jsonl    # Main benchmark dataset (1,025 questions)
├── score_card/
│   └── scoring_card_v5_4.md           # Evaluation scoring rubric
└── ...
```

---

## Limitations

- **Text-Only Table Context**: Models receive table schemas and sample rows rather than full raw data. While this enables standardized evaluation, it may not fully capture scenarios requiring direct data manipulation.
- **Single Difficulty Level**: The current release focuses on expert-level (difficulty 5) questions. Future releases may include a broader difficulty spectrum.
- **English-Only Questions**: Questions are currently in English. A Chinese version is under development.

---

## License

This benchmark is released under the [Apache License 2.0](LICENSE).

The benchmark questions and annotations are released for research purposes. The underlying datasets referenced in the questions are sourced from publicly available Kaggle datasets and retain their original licenses.

---

## Citation

If you use DCBench in your research, please cite:

```bibtex
@article{dcbench2026,
  title={DCBench: Data Cognition Benchmark for LLM Agent},
  author={[Authors]},
  journal={arXiv preprint},
  year={2026}
}
```

---

## Contact

For questions, suggestions, or collaboration inquiries, please open an issue on this repository or contact the authors directly.

---

<p align="center">
  <i>DCBench — Measuring what matters in data cognition for LLM agents.</i>
</p>
