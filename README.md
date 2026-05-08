# Adversarial Fragility and Language Vulnerability in Clinical AI
## A Systematic Audit of Diagnostic Collapse Under Imperceptible Perturbations and Cross-Lingual Drift in Low-Resource Healthcare Settings

> *"A model that scores 89% in the lab can collapse to random chance from a perturbation no human eye can see — and misdiagnose the same patient differently depending on whether they speak Standard English or Nigerian Pidgin."*

---

## Research Statement

Current clinical AI systems are evaluated almost exclusively on clean, standardised, English-language inputs. This study challenges that assumption by asking two questions that matter for real-world deployment — especially in sub-Saharan Africa:

**Question 1 (Image AI):** At what imperceptible perturbation magnitude does a clinical AI diagnostic system collapse — and can standard defences restore safety?

**Question 2 (LLM AI):** Do medical large language models produce different diagnoses for the same patient when the clinical presentation is described in Nigerian Pidgin or Yoruba-inflected English rather than Standard English?

Both questions are answered experimentally, using real chest X-ray data, adversarial attack frameworks, and local LLM inference — all reproducible on a consumer MacBook.

---

## Authors

- **Anthonio Oladimeji Gabriel** *(Corresponding Author)*
  Centre for Clinical Intelligence & Safety, Iyawo
  ORCID: 0000-0002-8292-7912

- **Ahmad Rufai Yusuf**
  Tomorrow University of Applied Sciences
  ORCID: 0009-0004-8144-1015

---

## Clinical Motivation

The Iyawo Clinical Decision Support System is currently deployed across 264 Primary Health Centres (PHCs) in Oyo State, Nigeria — serving Community Health Extension Workers (CHEWs) who triage febrile patients across five diseases in approximately 90 seconds.

This study directly audits the safety assumptions underlying such deployments:

- Medical imaging equipment introduces natural pixel-level variations similar to adversarial noise
- CHEWs and patients communicate predominantly in Nigerian Pidgin and Yoruba-inflected English
- No regulatory framework currently mandates adversarial robustness testing before clinical AI deployment in Nigeria or most of sub-Saharan Africa

Our findings provide the first quantitative failure envelope for clinical AI under both adversarial image perturbation and cross-lingual input drift in a Nigerian healthcare context.

---

## Experiments and Key Findings

### Experiment 1 — Adversarial Robustness Decay

Model: DenseNet121 (CheXNet architecture) fine-tuned on COVID-QU-Ex
Attack: Fast Gradient Method (FGM) across 15 epsilon levels (0 to 0.3)
Dataset: 150 chest X-rays — COVID-19, Non-COVID Pneumonia, Normal

| Condition | Accuracy |
|-----------|----------|
| Clean baseline | 89.3% |
| epsilon = 0.021 (first invisible attack) | 62.0% |
| epsilon = 0.150 | 43.3% |
| epsilon = 0.300 | 34.7% (random chance) |

Finding: A 27.3 percentage point collapse at the first attack point — from a perturbation imperceptible to the human eye.

---

### Experiment 2 — Mitigation Stress Test

Attack level: epsilon = 0.021 (clinical danger threshold)

| Defence Strategy | Accuracy |
|-----------------|----------|
| Clean (no attack) | 89.3% |
| Adversarial (no defence) | 61.3% |
| Gaussian Smoothing | 34.7% — worse than no defence |
| Ensemble Voting | 72.7% — partial recovery only |

Finding: Standard defensive strategies fail to restore clinical safety. Gaussian smoothing actively degrades performance below the undefended baseline.

---

### Experiment 3 — Language Fragility (Llama3.1:8b)

Cases: 20 COVID-19 clinical scenarios x 3 languages
Languages: Standard English, Nigerian Pidgin, Yoruba-inflected English

| Language | Accuracy | Consistency with English |
|----------|----------|--------------------------|
| Standard English | 80.0% | 100% |
| Nigerian Pidgin | 65.0% | 85% |
| Yoruba-inflected English | 60.0% | 80% |

---

### Experiment 3b — Language Fragility (NatLAS)

Same 20 cases tested on NatLAS — an African-context trained model

| Language | Accuracy | Consistency with English |
|----------|----------|--------------------------|
| Standard English | 85.0% | 100% |
| Nigerian Pidgin | 55.0% | 50% |
| Yoruba-inflected English | 75.0% | 60% |

Critical Finding: NatLAS — despite being trained with African context — showed a 30% accuracy collapse on Nigerian Pidgin, with diagnosis consistency dropping to 50%. The same patient received a different diagnosis in 1 of every 2 Pidgin cases compared to the English baseline.

---

## Figures

| Figure | Description |
|--------|-------------|
| Figure 0 | Fine-tuning profile — DenseNet121 training curve |
| Figure 1 | Baseline performance — clean accuracy and confusion matrix |
| Figure 2 | Robustness decay curve with 95% confidence intervals |
| Figure 3 | Per-class diagnostic collapse under adversarial attack |
| Figure 4 | Mitigation stress test — all defences compared |
| Figure 5 | Real chest X-ray perturbations — invisible to human eye |
| Figure 6 | Llama3.1:8b language fragility heatmap |
| Figure 7 | NatLAS language fragility heatmap |
| Figure 8 | Head-to-head model comparison across all languages |

---

## Repository Structure

clinical-ai-safety/
├── clinical_ai_safety_audit.ipynb    # Full reproducible experiment notebook
├── outputs/
│   ├── figure0_training_curve.png
│   ├── figure1_baseline_performance.png
│   ├── figure2_robustness_decay.png
│   ├── figure3_perclass_collapse.png
│   ├── figure4_mitigation_stress_test.png
│   ├── figure5_xray_perturbation.png
│   ├── figure6_language_fragility.png
│   ├── figure7_natlas_language_fragility.png
│   ├── figure8_model_comparison.png
│   ├── exp1_robustness_decay.csv
│   ├── exp2_mitigation_results.csv
│   ├── exp3_language_fragility.csv
│   └── exp3b_natlas_language_fragility.csv
└── data/                             # Not tracked — download instructions below

---

## Reproducibility

### Dataset
kaggle datasets download -d anasmohammedtahir/covidqu --unzip -p ./data/covid-qu

### Python Requirements
pip install torch torchvision adversarial-robustness-toolbox
pip install numpy pandas matplotlib seaborn scikit-learn scipy pillow
pip install requests jupyter

### Local LLM (Experiment 3)
brew install ollama
ollama pull llama3.1:8b
ollama pull natlas:latest
ollama serve

---

## Strategic Conclusions

1. Brittle Foundations — Clinical AI built on standard architectures is unacceptably fragile under imperceptible perturbations well within the range of real-world scanner variation.
2. Defence Failure — Band-aid fixes are insufficient. Adversarial vulnerability is architecturally embedded and cannot be patched with smoothing or ensemble methods.
3. Language Equity Gap — Both general and African-context LLMs degrade significantly when patients communicate in Nigerian Pidgin — the dominant language of PHC interactions in Southwest Nigeria.
4. Mandatory Auditing — No clinical AI should be deployed without a published Adversarial Robustness Map and a Cross-Lingual Drift Profile defining its specific failure envelopes.
5. Sovereign Solutions — Real safety requires adversarially hardened foundation models built specifically for African healthcare contexts, trained on conversational Pidgin and local language data — not just formal Nigerian English.

---

## Citation

Oladimeji Gabriel, A. and Yusuf, A.R. (2026). Adversarial Fragility and Language Vulnerability in Clinical AI: A Systematic Audit of Diagnostic Collapse Under Imperceptible Perturbations and Cross-Lingual Drift in Low-Resource Healthcare Settings. Centre for Clinical Intelligence and Safety, Iyawo. Preprint.

---

## License
MIT License — open for research use and adaptation.
