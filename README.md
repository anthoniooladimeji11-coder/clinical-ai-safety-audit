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
  Centre for Clinical Intelligence & Safety, Ìyàwó
  ORCID: [0000-0002-8292-7912](https://orcid.org/0000-0002-8292-7912)

- **Ahmad Rufai Yusuf**
  Tomorrow University of Applied Sciences
  ORCID: [0009-0004-8144-1015](https://orcid.org/0009-0004-8144-1015)

---

## Clinical Motivation

The Ìyàwó Clinical Decision Support System is currently deployed across 264 Primary Health Centres (PHCs) in Oyo State, Nigeria — serving Community Health Extension Workers (CHEWs) who triage febrile patients across five diseases in approximately 90 seconds.

This study directly audits the safety assumptions underlying such deployments:

- Medical imaging equipment introduces natural pixel-level variations similar to adversarial noise
- CHEWs and patients communicate predominantly in Nigerian Pidgin and Yoruba-inflected English
- No regulatory framework currently mandates adversarial robustness testing before clinical AI deployment in Nigeria or most of sub-Saharan Africa

Our findings provide the first quantitative failure envelope for clinical AI under both adversarial image perturbation and cross-lingual input drift in a Nigerian healthcare context.

---

## Experiments & Key Findings

### Experiment 1 — Adversarial Robustness Decay
**Model:** DenseNet121 (CheXNet architecture) fine-tuned on COVID-QU-Ex
**Attack:** Fast Gradient Method (FGM) across 15 epsilon levels (0 → 0.3)
**Dataset:** 150 chest X-rays — COVID-19, Non-COVID Pneumonia, Normal

| Condition | Accuracy |
|-----------|----------|
| Clean baseline | 89.3% |
| ε = 0.021 (first invisible attack) | 62.0% |
| ε = 0.150 | 43.3% |
| ε = 0.300 | 34.7% (random chance) |

**Finding:** A 27.3 percentage point collapse at the first attack point — from a perturbation imperceptible to the human eye.

---

### Experiment 2 — Mitigation Stress Test
**Attack level:** ε = 0.021 (clinical danger threshold)

| Defence Strategy | Accuracy |
|-----------------|----------|
| Clean (no attack) | 89.3% |
| Adversarial (no defence) | 61.3% |
| Gaussian Smoothing | 34.7% ⚠️ worse than no defence |
| Ensemble Voting | 72.7% — partial recovery only |

**Finding:** Standard defensive strategies fail to restore clinical safety. Gaussian smoothing actively degrades performance below the undefended baseline.

---

### Experiment 3 — Language Fragility (Llama3.1:8b)
**Cases:** 20 COVID-19 clinical scenarios × 3 languages
**Languages:** Standard English · Nigerian Pidgin · Yoruba-inflected English

| Language | Accuracy | Consistency with English |
|----------|----------|--------------------------|
| Standard English | 80.0% | 100% |
| Nigerian Pidgin | 65.0% | 85% |
| Yoruba-inflected English | 60.0% | 80% |

---

### Experiment 3b — Language Fragility (NatLAS)
**Same 20 cases tested on NatLAS — an African-context trained model**

| Language | Accuracy | Consistency with English |
|----------|----------|--------------------------|
| Standard English | 85.0% | 100% |
| Nigerian Pidgin | 55.0% | 50% ⚠️ |
| Yoruba-inflected English | 75.0% | 60% |

**Critical Finding:** NatLAS — despite being trained with African context — showed a 30% accuracy collapse on Nigerian Pidgin, with diagnosis consistency dropping to 50%. The same patient received a different diagnosis in 1 of every 2 Pidgin cases compared to the English baseline. This suggests African-context models may be trained on formal Nigerian English rather than conversational Pidgin — a critical gap for PHC deployment.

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
