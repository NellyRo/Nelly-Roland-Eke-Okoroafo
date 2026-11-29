# Nelly Eke Okoroafo

**MSc Epidemiologist & Healthcare Data Scientist**<br>
Skilled in Python · R · SQL · OMOP CDM · HL7 FHIR · Clinical NLP · Causal Inference · Bayesian Spatial Modeling

I build reproducible, tested health-data pipelines on real public datasets, from EHR risk models and clinical NLP to causal inference and Bayesian spatial epidemiology. I report results honestly, including their limits.

## Featured projects

| Project | What it does | Key methods |
|---|---|---|
| [synthea-fhir-clinical-nlp](https://github.com/NellyRo/synthea-fhir-clinical-nlp) | Clinical NLP on HL7 FHIR R4 records: entity extraction vs the structured record, and cardiometabolic phenotyping from note text | FHIR parsing, biomedical NER, TF-IDF and Bio_ClinicalBERT, diagnosis masking |
| [omop-target-trial-emulation](https://github.com/NellyRo/omop-target-trial-emulation) | Target trial emulation of early ICU anticoagulation on the MIMIC-IV OMOP demo | OMOP CDM, new-user design, IPTW, AIPW, overlap weights, survival analysis, E-values |
| [clinical-ehr-risk-model](https://github.com/NellyRo/clinical-ehr-risk-model) | ICU mortality and prolonged-stay prediction from first-24h EHR data (MIMIC-IV) | Leakage-safe cohort design, LightGBM vs logistic regression, grouped CV, calibration |
| [clinical-trial-rag-matcher](https://github.com/NellyRo/clinical-trial-rag-matcher) | Patient-to-trial matching on real ClinicalTrials.gov eligibility criteria | Sentence embeddings, FAISS retrieval, eligibility guardrails, annotated benchmark |
| [nigeria-bayesian-spatial-epi](https://github.com/NellyRo/nigeria-bayesian-spatial-epi) | Bayesian small-area estimation of child health risk across Nigeria's 36 states + FCT, with an interactive dashboard | Moran's I, LISA, BYM2 in PyMC, exceedance probabilities, Streamlit |
| [nigeria-epidemic-surveillance-ml](https://github.com/NellyRo/nigeria-epidemic-surveillance-ml) | Cholera outbreak detection and forecasting in Nigeria | Farrington-flexible baseline, Ridge and gradient boosting, temporal validation, simulation |

## Core stack

| Area | Tools and methods |
|---|---|
| **Languages** | Python, R, SQL |
| **Health data standards** | OMOP CDM, HL7 FHIR R4, MIMIC-IV, DHS surveys, ClinicalTrials.gov API |
| **Epidemiology & statistics** | Causal inference (target trial emulation, IPTW, AIPW), survival analysis, Bayesian hierarchical models (PyMC), spatial epidemiology, outbreak detection |
| **Machine learning & NLP** | scikit-learn, LightGBM, clinical NLP (NER, BERT), retrieval (FAISS, sentence-transformers) |
| **Engineering** | Reproducible pipelines with checksum-pinned data, pytest, Docker, Streamlit |

## How I work

- **Real data, no placeholder numbers:** every result comes from an end-to-end run on public datasets.
- **Leakage-aware design:** temporal and patient-level leakage are prevented and tested for.
- **Reproducible:** pinned data and dependencies, automated tests and Docker for every project.
- **Honest reporting:** limitations, small samples and negative results are stated plainly.

## Contact

📧 [nellyrolandeke@gmail.com](mailto:nellyrolandeke@gmail.com)
