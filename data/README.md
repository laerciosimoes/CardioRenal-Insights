# Data — Nexus Cardiometabolic Dataset

## Overview

The CardioRenal Insights project uses the **Nexus Cardiometabolic Dataset**, provided by Precision Data for the Study-a-thon Dasa Brasil 2026.

The dataset contains de-identified, patient-level longitudinal real-world data derived from Brazil's public healthcare system (SUS), covering the period from 2022 to 2025.

## Data Source

- **Provider:** Precision Data
- **Dataset:** Nexus Cardiometabólico
- **Original source:** DATASUS — SIA/SUS and SIH/SUS
- **Event:** Study-a-thon Dasa Brasil 2026
- **Format:** Apache Parquet

Official dataset page:

https://www.precisiondata.ai/dados/studyathon-dasa-2026.html

## Data Availability and Access Restrictions

The original datasets are intentionally excluded from this GitHub repository in compliance with the Nexus Cardiometabolic Data Terms of Use.

Although the underlying information originates from public healthcare databases, the linked, patient-level Nexus dataset is subject to specific access and redistribution restrictions.

The applicable terms include:

- Access restricted to registered event participants through the official platform.
- Use for the event, non-commercial research, and education.
- No redistribution of original data files or private download links.
- No attempts to re-identify individuals.
- Public disclosure limited to aggregated results.
- Mandatory attribution to Precision Data and the Nexus scientific publication.

The absence of the original data files from this repository is intentional and does not represent an incomplete upload.

## Dataset Structure

The original dataset consists of three logical tables:

| Table | Description |
|---|---|
| `pacientes` | Patient-level demographic and clinical information |
| `eventos_<year>` | Annual outpatient and hospital records from 2022 to 2025 |
| `peso_altura` | Weight and height records |

The tables are linked through a de-identified patient identifier (`patient_id`).

## Reproducibility

Authorized researchers wishing to reproduce the analyses should:

1. Obtain authorized access through the official Precision Data platform.
2. Read and accept the applicable Data Terms of Use.
3. Download the original Parquet files.
4. Place the files in this directory.
5. Configure the dataset path in the analysis notebooks.
6. Execute the analytical workflow.

The repository is intended to support methodological transparency and computational reproducibility without redistributing restricted patient-level data.

## Privacy and Data Governance

Do not commit original datasets, patient-level extracts, intermediate datasets containing individual records, or private download links to this repository.

Only approved aggregated results that comply with the applicable privacy and small-cell suppression criteria may be published.

Any software license associated with this repository does not extend to the Nexus datasets.

## Scientific Reference

Oliveira JCB, Sarmento TTR, Rocha DMUP, et al.

**Nexus: A Deterministic Linkage Framework for Constructing Longitudinal Real-World Data in Brazil's Public Health System.**

Pharmacoepidemiology and Drug Safety. 2026;35(6):e70391.

DOI: https://doi.org/10.1002/pds.70391

## Acknowledgments

We acknowledge Precision Data for providing the Nexus Cardiometabolic Dataset and supporting real-world evidence research in Brazil.

**CardioRenal Insights**

Study-a-thon Dasa Brasil 2026

Team 14 — Biohacking

- Zuleica Morais
- Laércio Simões
- Karen Costa