# Sfinx Strong Test Protocol (SSTP) – TPE Similarity Validation

## Purpose

The **Sfinx Strong Test Protocol (SSTP)** is designed to rigorously validate whether the Sfinx evaluation algorithm can **correctly identify candidates similar to a benchmark Top Performing Engineer (TPE)**.  
For the POC, the TPE is **Noam Hoze**.

This protocol is built to **prove value to investors and customers** by removing bias, preventing overfitting, and ensuring that the evaluation method generalizes to new candidates and job descriptions.

---

## Core Question

> Does the Sfinx algorithm reliably rank and classify candidates according to their similarity to the benchmark TPE, in a way that matches objective measurements and independent human judgment?

---

## Overview

The SSTP consists of five key stages:

1. **Benchmark Profiling** – Capture measurable performance traits of the TPE.
2. **Ground Truth Creation** – Independently label candidate similarity.
3. **Candidate Evaluation** – Run candidates through the Sfinx AI interviewer.
4. **Blind Comparison** – Compare Sfinx scores to ground truth without bias.
5. **Metrics & Analysis** – Quantify accuracy, reliability, and generalization.

---

## Stage 1 – Benchmark Profiling

- **Traits Measured:** (from the [TPE Benchmark](TPE-Benchmark) page)
  - Problem-solving speed & accuracy
  - Code readability & maintainability
  - Decomposition skill
  - Solution creativity
  - Error handling
  - Tool/library usage
  - Theoretical-to-practical mapping
  - Trade-off decision quality
  - Communication clarity

- **Method:**
  - Use a fixed set of **profiling tasks** (coding, debugging, architecture design).
  - Capture:
    - Code artifacts
    - Timestamps
    - Unit test results
    - Interaction transcripts
  - Normalize scores to produce the **TPE Trait Vector**.

---

## Stage 2 – Ground Truth Creation

- **Panel Setup:**
  - Recruit **3–5 senior engineers** who know the TPE’s abilities and style of work.
  - Provide them with **candidate task outputs** (no names, no demographics).
  - Ask them to label each candidate as:
    - **Similar to TPE**
    - **Not similar to TPE**
    - **Uncertain**
  - Require **binary consensus labels** for training/evaluation.
  - Calculate **inter-rater reliability** (Fleiss’ κ).

---

## Stage 3 – Candidate Evaluation

- **Candidate Pool:**
  - Minimum **60 candidates**:
    - ~⅓ expected similar
    - ~⅓ expected dissimilar
    - ~⅓ unknown
  - Include candidates across **≥3 job descriptions** to test generalization.

- **Data Split:**
  - Train Sfinx on 2 JDs.
  - Test on 1 held-out JD (rotate for cross-validation).

- **Procedure:**
  - All candidates complete **unseen tasks** not used in TPE profiling.
  - Sfinx produces:
    - Similarity score (0–1)
    - Ranking
    - Per-trait breakdown

---

## Stage 4 – Blind Comparison

- The panel does **not** see Sfinx scores until after labeling.
- Sfinx does **not** use panel labels during evaluation.
- Compare:
  - **Predicted similarity** (score ≥ threshold) vs. panel’s binary labels.
  - **Ranking order** of similarity vs. panel consensus order.

---

## Stage 5 – Metrics & Analysis

### Primary Metrics
- **ROC-AUC** – Discrimination ability vs. panel labels.
- **Precision@k** – How many top-k candidates are truly similar.
- **Recall@k** – Coverage of truly similar candidates in top-k.
- **Kendall τ** – Correlation between Sfinx rank and panel rank.

### Secondary Metrics
- **Calibration** – Brier score / Expected Calibration Error (ECE).
- **Cross-JD Performance** – Drop in metrics on held-out JDs.
- **Ablation Tests** – Remove feature groups and measure metric drop.

### Acceptance Criteria (POC)
- **ROC-AUC ≥ 0.80** vs. panel labels.
- **Precision@10 ≥ 0.7**.
- Drop in cross-JD performance ≤ 10%.
- κ ≥ 0.6 among panelists.

---

## Bias & Leakage Controls

- **Task Separation:** Profiling tasks ≠ candidate test tasks.
- **Blind Labeling:** Panel does not know candidate identity or Sfinx scores.
- **Demographic Neutrality:** Strip all demographic data from artifacts.
- **Fixed Random Seeds:** Ensure reproducible evaluation.
- **Prompt & Config Logging:** Record all model settings for auditability.

---

## Output Deliverables

- **TPE Trait Vector** for benchmark.
- Candidate similarity scores + rankings.
- Ground truth labels + κ statistic.
- Metric tables & graphs.
- Confusion matrix for binary classification.
- Precision–recall curves.
- Cross-JD generalization results.

---

## Summary

The SSTP is the gold-standard protocol for proving that Sfinx can:
- Profile a top engineer into a measurable benchmark.
- Detect similar (or better) candidates reliably.
- Generalize across different job descriptions and tasks.
- Outperform baseline methods (keyword matching, generic coding score).

This protocol is designed to withstand scrutiny from:
- Investors
- Technical leads
- HR decision-makers
- AI/ML experts
