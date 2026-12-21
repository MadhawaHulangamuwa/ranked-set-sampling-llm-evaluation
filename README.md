# Ranked Set Sampling for Efficient LLM/RAG Evaluation

## Overview

Evaluating the faithfulness of Large Language Models (LLMs) is an important challenge, particularly in Retrieval-Augmented Generation (RAG) systems. Although automated evaluation methods can provide useful assessments, obtaining reliable ground-truth evaluations often requires substantial human or computational effort.

This project investigates the application of **Ranked Set Sampling (RSS)** to improve the efficiency of estimating LLM/RAG evaluation metrics, particularly answer faithfulness.

The main objective is to investigate whether inexpensive ranking signals, individually and in combination, can improve estimation efficiency compared with Simple Random Sampling (SRS), when the ranking information is imperfect.

## Research Objectives

The primary objectives are:

1. Investigate the effectiveness of inexpensive ranking signals in identifying informative evaluation units.
2. Examine whether combining multiple ranking signals improves ranking quality.
3. Evaluate the performance of RSS under different levels of ranking accuracy.
4. Compare RSS with SRS in terms of estimation bias, variance, and mean squared error (MSE).
5. Investigate the impact of different RSS set sizes and ranking aggregation strategies.

## Methodology

### 1. Dataset

The experiments use the QA samples from the [HaluEval benchmark](https://huggingface.co/datasets/pminervini/HaluEval), which provides examples for evaluating hallucination in generated answers.

The target variable represents answer faithfulness, derived from the dataset's hallucination annotations.

### 2. Ranking Signals

Several inexpensive ranking signals are investigated to assess their association with the target outcome.

CHeap ranking signals include:

- Semantic similarity between the answer and retrieved knowledge (SBERT embeddings).
- Lexical overlap.
- BM25-based relevance scores.
- Natural Language Inference (NLI) confidence (nli-deberta-v3-small).
- NLI predictive entropy.
- Lightweight model-based evaluation scores (Qwen2.5-0.5B-Instruct).

### 3. Multiple-Ranker Aggregation

Two ranking aggregation approaches are considered:

- **Borda aggregation:** Combines rankings using average rank positions.
- **Correlation-weighted aggregation:** Assigns weights to individual ranking signals based on their estimated association with the target outcome.

A separate dataset is used to estimate the correlation-based weights to reduce information leakage.

### 4. Sampling Designs

The following sampling strategies are investigated:

- Simple Random Sampling (SRS).
- Ranked Set Sampling (RSS) using individual ranking signals.
- Multiple-ranker RSS using Borda aggregation.
- Multiple-ranker RSS using correlation-weighted aggregation.

Different set sizes and sampling budgets are considered to evaluate the robustness and efficiency of the proposed approaches.

### 5. Performance Evaluation

The sampling strategies are compared using the following statistical measures:

- Bias
- Variance
- Mean Squared Error (MSE)
- Relative Efficiency (RE)

Simulation experiments are conducted under different levels of ranking noise to investigate the sensitivity of RSS to imperfect ranking information.

## Repository Structure

```text
├── README.md
├── requirements.txt
├── data/
├── src/
|   |
|   ├── rss_build_scores.py
│   ├── rss_llm_eval.py
│   └── rss_fig.py
├── results/
│   └── figures
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ranked-set-sampling-llm-evaluation.git

cd ranked-set-sampling-llm-evaluation
```

## Reproducibility

The simulation experiments use a fixed random seed to support reproducibility.

The main experimental settings, including sampling budgets, RSS set sizes, ranking noise levels, and number of simulation replications, are specified in the corresponding source scripts.

## Running the Experiments

Generate cheap scores

```bash
python src/rss_build_scores.py.py
```

Run the main evaluation script:

```bash
python src/rss_llm_eval.py
```

Generate the corresponding figures:

```bash
python src/rss_fig.py
```

*Note: Update these commands if the final script locations or command-line arguments differ.*

## Research Scope and Limitations

The proposed approach investigates the potential benefits of using inexpensive ranking information to improve the statistical efficiency of LLM/RAG evaluation.

The performance of correlation-weighted aggregation depends on the estimated relationships between ranking signals and the target outcome. Quality of the ranking weights and their generalizability to other datasets and evaluation settings are important considerations.

## Future Work

- Evaluating the approach on additional LLM/RAG benchmarks.
- Investigating alternative ranking aggregation methods.
- Exploring data adaptive ranking signals.

## Author

**Madhawa Hulangamuwa**

PhD Student, Department of Statistics  
University of Manitoba

## Acknowledgements

This research was conducted as part of academic research in statistical sampling and LLM/RAG evaluation.
