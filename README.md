# Explainable-Hallucination-Detection-RAG
Research on explainable hallucination detection in Retrieval-Augmented Generation (RAG) using Qwen3-4B. Evaluates classification accuracy, evidence-grounded reasoning, and model reliability across strong, incomplete, noisy, and conflicting evidence conditions using RAGTruth.

## Experimental Results

Qwen3-4B was evaluated on 236 matched response-evidence pairs derived from 59 unique RAGTruth responses across four evidence conditions: Strong, Incomplete, Noisy, and Conflicting.

| Metric | Three-Class | Binary |
|---|---:|---:|
| Accuracy | 71.19% | 81.36% |
| Macro F1 | 0.5721 | 0.7078 |
| Weighted F1 | 0.6856 | 0.7912 |
| Cohen's Kappa | 0.3700 | 0.4300 |
| MCC | 0.3989 | 0.4666 |

The model achieved an average explanation quality score of 6.119/8. Statistical validation included 5,000 paired bootstrap replicates with 95% confidence intervals.

## Key Findings

- Binary hallucination detection achieved higher accuracy than fine-grained three-class classification.
- Model performance varied across evidence conditions.
- High explanation clarity did not consistently guarantee evidence-grounded reasoning.
- Explanation quality differed significantly across evidence conditions (Friedman test, p = 3.20 × 10⁻⁸).

## Research Limitations

Results are based on preliminary single-reviewer reference annotations. Additional human semantic audits and final error-case adjudication remain pending. Confidence calibration using Brier score and ECE has not been completed for the expanded experiment.

## Research Data & Supplementary Materials

[Access Complete Research Resources on Google Drive](https://drive.google.com/drive/folders/1F41WtvX4ZHY1Q2N4ZrE1Mg9voXn-31Ga)

### Available Resources

- Research datasets and preprocessed data
- Experimental results and model predictions
- Classification metrics and performance evaluation
- Statistical analysis and confidence intervals
- Confusion matrices, graphs, and visualizations
- Evidence-condition analysis
- Human annotation and validation materials
- Research documentation and supplementary materials
- Corrected publication package
