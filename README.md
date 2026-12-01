# Hi, I'm Nelly Eke Okoroafo 👋

### Epidemiologist & Health Data Scientist

MSc Epidemiologist specialising in **Real-World Evidence (RWE)**, **Clinical AI & NLP**, **Causal Inference**, **Pharmacovigilance** and **Spatial Epidemiology**. I build reproducible, containerised analytical pipelines that bring clinical domain expertise together with modern machine learning and healthcare data standards (**OMOP CDM**, **HL7 FHIR**).

🌐 **Portfolio:** [nellyro.github.io](https://nellyro.github.io): case studies of every project below.

- **Location:** Lagos, Nigeria (UTC+1, with working-hour overlap with UK/EU and US East Coast mornings)
- **Core stack:** Python (`PyTorch`, `Hugging Face`, `LightGBM`, `PyMC`, `lifelines`, `GeoPandas`, `Streamlit`) · R (`tidyverse`, `survival`, `survey`) · SQL (`DuckDB`) · Docker · Git
- **Clinical & health standards:** OMOP CDM · HL7 FHIR R4 · ICD-10 · SNOMED CT · RxNorm · MedDRA · Target Trial Emulation (TARGET)

---

### Featured Clinical AI & Real-World Evidence Repositories

| Repository | Domain & Standards | Core Methodology & Engineering |
| :--- | :--- | :--- |
| **[Synthea HL7 FHIR Clinical NLP](https://github.com/NellyRo/synthea-fhir-clinical-nlp)** | HL7 FHIR R4 · Unstructured Notes | Base64 `DocumentReference` parsing, biomedical NER extraction, TF-IDF vs `Bio_ClinicalBERT` phenotype classification with diagnosis masking, SHA-256 data pinning |
| **[OMOP Target Trial Emulation](https://github.com/NellyRo/omop-target-trial-emulation)** | OMOP CDM · Pharmacoepidemiology | Time-zero (`t0`) alignment to prevent immortal-time bias, new-user design, stabilised IPTW and overlap weights, doubly robust (AIPW) ATE, weighted Kaplan-Meier/Cox models, E-value sensitivity analysis |
| **[FAERS Drug Safety Signal Detection](https://github.com/NellyRo/faers-drug-safety-signals)** | Pharmacovigilance · FAERS · RxNorm · MedDRA | SQL (DuckDB) case deduplication and RxNorm normalisation of 2.9M deduplicated FDA adverse-event cases, PRR/ROR/BCPNN/EBGM (MGPS validated against openEBGM), benchmark on the OMOP reference set, GLP-1 receptor agonist case study |
| **[MIMIC-IV ICU Risk Stratification](https://github.com/NellyRo/clinical-ehr-risk-model)** | Critical Care EHR · ICD-10 | Leakage-free 24h cohort engineering, informative clinical missingness indicators, LightGBM vs logistic regression, patient-grouped CV, PR-AUC & Brier calibration |
| **[ClinicalTrials.gov RAG Matcher](https://github.com/NellyRo/clinical-trial-rag-matcher)** | Clinical Trials · Retrieval-Augmented Matching | Dense biomedical retrieval (FAISS) combined with deterministic inclusion/exclusion guardrails (age, sex, negated criteria), annotated benchmark |

---

### Population Health, Spatial & Surveillance Epidemiology Repositories

| Repository | Focus Area | Core Methodology & Engineering |
| :--- | :--- | :--- |
| **[NHANES Diabetes & Mortality Survival Analysis](https://github.com/NellyRo/nhanes-diabetes-mortality-survival)** | Chronic Disease Epidemiology · SQL + R | Cohort built in SQL (DuckDB) from 10 NHANES cycles linked to death records, survey-weighted Cox models (`survey`, `survival`), competing risks (Aalen-Johansen, Fine-Gray), HbA1c splines, sensitivity analyses, `testthat` and `renv` |
| **[Nigeria Bayesian Spatial Epidemiology](https://github.com/NellyRo/nigeria-bayesian-spatial-epi)** | Subnational Disease Mapping · Policy | Queen contiguity across 37 Admin-1 units, Moran's I & LISA hotspots, PyMC BYM2 hierarchical spatial smoothing, exceedance probabilities, interactive Streamlit prioritisation dashboard |
| **[Nigeria Outbreak Surveillance ML](https://github.com/NellyRo/nigeria-epidemic-surveillance-ml)** | Infectious Disease Early Warning | WHO GHO and HDX surveillance data, seasonal harmonic features, Farrington-style quasi-Poisson thresholds vs gradient-boosted forecasting, temporal validation |

---

### Engineering & Reproducibility Standards

Every repository in this portfolio is structured for auditability and reproducibility:

- **Leakage-aware design:** patient-level (`subject_id`) and chronological train/validation splits where relevant, enforced with automated `pytest` and `testthat` assertions.
- **Reproducible environments:** pinned dependencies, SHA-256 verification of upstream datasets, and end-to-end `Dockerfile` execution.
- **Interpretable, honest results:** covariate balance diagnostics (Love plots), calibration metrics and uncertainty quantification alongside predictive performance, with limitations stated plainly.

---

### Connect

- **Portfolio:** [nellyro.github.io](https://nellyro.github.io)
- **Email:** [nellyrolandeke@gmail.com](mailto:nellyrolandeke@gmail.com)
