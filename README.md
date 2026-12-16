# From Federated Learning to Personalized Intelligence: A Systematic Review of Human-Centric Smart Buildings

`#PersonalizedFederatedLearning` `#FederatedLearning` `#SmartBuildings` `#HumanCentricAI` `#OccupantCentric` `#PrivacyPreservingLearning` `#EdgeIntelligence` `#SystematicReview` `#PRISMA`

> **Review article, *Expert Systems***

## Authors

**Sundas Sarwar**<sup>1</sup>,
**Makhmoor Fiza Murk**<sup>1</sup>,
**Daniela Annunziata**<sup>1</sup>,
**Zia Ur Rehman**<sup>2</sup>,
**Francesco Piccialli**<sup>1,*</sup>

### Affiliations

<sup>1</sup> Department of Mathematics and Applications "R. Caccioppoli", Mathematical mOdelling and Data AnaLysis (M.O.D.A.L.) Research Group, University of Naples Federico II, Naples, Italy.

<sup>2</sup> Institute for High Performance Computing and Networking (ICAR), National Research Council (CNR), Rende, Italy.

**\* Corresponding author:** [Francesco Piccialli](mailto:francesco.piccialli@unina.it)

**Keywords:** Personalized Federated Learning · Federated Learning · Human-Centric Smart Buildings · Personalization · Privacy-Preserving Learning · Edge Intelligence

## About this repository

This is the companion repository of our systematic review of Federated Learning (FL) and Personalized Federated Learning (PFL) for human-centric smart buildings. It contains the records retrieved in the literature search and the final set of studies included after screening, to support the transparency and reproducibility of the review.

## Abstract

Personalized Federated Learning (PFL) offers a promising paradigm for human-centric smart buildings, where collaborative intelligence must accommodate heterogeneous occupant preferences, behaviors, building conditions, and resource capabilities while protecting sensitive data. Although Federated Learning (FL) enables collaborative model training without centralizing raw data, a shared global model may struggle with the statistical, system, and temporal heterogeneity of building environments. PFL addresses these limitations through client-specific adaptation of collaboratively learned knowledge. This survey systematically analyzes 52 studies across three application-oriented domains: Energy Intelligence, Thermal Comfort and Indoor Environmental Quality (IEQ), and Occupancy and Human Behavior Analytics, together with two cross-cutting enabling dimensions: Privacy-Preserving Personalization and Edge Intelligence and IoT Infrastructure. Guided by four research questions, we examine personalization strategies and adaptation targets, datasets and quantitative evaluation practices, edge-resource constraints, and privacy–personalization trade-offs. The analysis reveals that existing approaches predominantly address building-, zone-, system-, or device-level heterogeneity, while evidence of explicit and sustained occupant-centric personalization remains limited. Furthermore, heterogeneous experimental protocols, inconsistent resource reporting, and limited assessment of privacy guarantees constrain cross-study comparability and practical deployment. To support consistent evaluation, we formalize personalization gain, resource-efficiency metrics, and privacy–personalization trade-offs. Finally, we establish a prioritized research roadmap progressing from standardized evaluation toward adaptive, resource-efficient, and trustworthy personalization, ultimately supporting digital-twin-assisted human-centric intelligence. This survey provides a unified analytical foundation for advancing personalized federated intelligence in future smart buildings.

## Research questions

- **RQ1:** How are existing PFL paradigms and personalization strategies applied across human-centric smart-building applications, and at which levels do they support client-specific and occupant-centric adaptation?
- **RQ2:** Which datasets, experimental settings, and evaluation metrics are used to assess FL and PFL in smart buildings, and what limitations in data realism, reproducibility, and cross-study comparability characterize current evaluation practices?
- **RQ3:** How do resource-constrained edge environments and heterogeneous IoT infrastructures affect the communication, computation, memory, latency, energy efficiency, and scalability of PFL deployment in smart buildings?
- **RQ4:** What trade-offs arise between personalization performance and privacy protection in distributed smart-building systems, and how should these trade-offs inform future privacy-preserving PFL research?

## Main contributions

1. **Personalization taxonomy and application mapping (RQ1):** 52 FL and PFL studies analyzed across three application-oriented domains and two cross-cutting enabling dimensions, distinguishing conventional FL, client-specific PFL, and occupant-centric personalization.
2. **Dataset analysis and quantitative evaluation (RQ2):** representative datasets, implementation availability, experimental configurations, evaluation metrics, and reported performance, with attention to data realism, baseline selection, reproducibility, and cross-study comparability.
3. **Edge intelligence and resource efficiency (RQ3):** communication, computation, memory, latency, energy, and scalability constraints on heterogeneous edge and IoT infrastructures, with formalized resource-efficiency metrics.
4. **Privacy–personalization trade-offs (RQ4):** privacy-preserving mechanisms, threat assumptions, and their impact on personalization utility and resource overhead, with mathematical formulations of personalization gain and privacy-related trade-offs.

## Repository structure

| File | Description |
|---|---|
| `Searched.xlsx` | The 479 unique records retrieved from the four databases across both search rounds, after removal of non-English and duplicate records, which entered title screening |
| `Selected.xlsx` | The 52 primary studies included in the review after title, abstract, and full-text screening |
| `PRISMA.png` | PRISMA flow diagram of the study-selection process |

Each spreadsheet lists the serial number, paper title, and publication year.

## Methodology

The review follows the PRISMA guidelines.

- **Databases:** Scopus, Web of Science, IEEE Xplore, and ScienceDirect
- **Initial search:** June 24, 2026
- **Supplementary search:** November 25, 2026 (same databases and Boolean search strategy)
- **Publication period:** 2017 to November 25, 2026 (final search cut-off)
- **Language:** English only
- **Search fields:** titles, abstracts, and keywords (syntax adapted to each database)
- **Screening:** conducted independently by two reviewers; disagreements resolved through discussion, with a third author consulted when needed

**Boolean query** (syntax adapted to each database):

```
(("federated learning" OR "personalized federated learning" OR "personalised federated learning"
  OR "federated meta-learning" OR "federated transfer learning" OR "federated multi-task learning"
  OR "federated reinforcement learning")
 AND ("smart building" OR "intelligent building" OR "human-centric smart building" OR "cognitive building"
  OR "connected building" OR "residential building" OR "smart residential building" OR "commercial building"
  OR "office building" OR "building environment" OR "built environment")
 AND ("personalized" OR "personalised" OR "personalization" OR "personalisation" OR "user-aware"
  OR "occupant-centric" OR "human-centric" OR "occupant-aware" OR "context-aware" OR "adaptive"
  OR "heterogeneity"))
```

### Study selection

| Stage | Records |
|---|---|
| Identified (Scopus 398, Web of Science 100, IEEE Xplore 179, ScienceDirect 98) | 775 |
| Removed: non-English (3) and duplicates (293) | −296 |
| Title screening | 479 |
| Excluded based on title | −269 |
| Abstract screening | 210 |
| Excluded based on abstract | −132 |
| Full-text assessment | 78 |
| Excluded based on full text | −26 |
| **Studies included in the review** | **52** |

### PRISMA flow diagram

<p align="center">
  <img src="PRISMA.png" alt="PRISMA flow diagram of the study selection process" width="600">
</p>

## Application domains

The 52 included studies are organized into three application-oriented domains and two cross-cutting enabling dimensions, with each study assigned to a single primary category:

| Category | Type | Studies | Share |
|---|---|---|---|
| Energy Intelligence | Application domain | 22 | 42.3% |
| Thermal Comfort & Indoor Environmental Quality (IEQ) | Application domain | 12 | 23.1% |
| Occupancy & Human Behavior Analytics | Application domain | 11 | 21.2% |
| Edge Intelligence & IoT Infrastructure | Enabling dimension | 5 | 9.6% |
| Privacy-Preserving Personalization | Enabling dimension | 2 | 3.8% |

### Publication trend

| Year | 2021 | 2022 | 2023 | 2024 | 2025 | 2026* |
|---|---|---|---|---|---|---|
| Included studies | 3 | 5 | 4 | 9 | 14 | 17 |

\* Up to the final search cut-off (November 25, 2026). 76.9% of the included studies were published from 2024 onward.

## Publicly available implementations

Open-source code associated with the reviewed studies:

| Project | Year | Domain | Repository |
|---|---|---|---|
| Federated Building Energy Prediction (J. Li et al., 2022) | 2022 | EI | [Kirito-E2D/Federated-learning-based-prediction](https://github.com/Kirito-E2D/Federated-learning-based-prediction) |
| Per-Hie-Het-FL (Rizwan et al., 2025) | 2025 | TC | [atifrizwan91/Per-Hie-Het-FL](https://github.com/atifrizwan91/Per-Hie-Het-FL) |
| PersFL-LoadForecast (Dissem & Amayri, 2025) | 2025 | EI | [MaherDissem/PersFL-LoadForecast](https://github.com/MaherDissem/PersFL-LoadForecast) |
| Federated Thermal Dynamics Modelling (Cui et al., 2025) | 2025 | TC | [hkuedl/Federated-Thermal-Dynamics-Modeling](https://github.com/hkuedl/Federated-Thermal-Dynamics-Modeling) |
| Blockchain-Secured CFL/DFL (Kagawa et al., 2025) | 2025 | EI | [5G-Framework/FL_Edge](https://github.com/5G-Framework/FL_Edge) |
| FTL Smart Building Energy Prediction (Ristovska et al., 2026) | 2026 | EII | [tamararistovska/FTL_Smart_Building_Energy_Prediction](https://github.com/tamararistovska/FTL_Smart_Building_Energy_Prediction) |
| SWIFT-KD (Al Achy et al., 2026) | 2026 | EI | [Git-Jess-Hub/swift-kd](https://github.com/Git-Jess-Hub/swift-kd) |

EI = Energy Intelligence; TC = Thermal Comfort & IEQ; EII = Edge Intelligence & IoT Infrastructure.

## Future research directions

The review proposes a prioritized research roadmap:

1. **Standardized evaluation and reliable evidence**
2. **Adaptive, resource-efficient, and trustworthy personalization**
3. **Digital-twin-assisted human-centric intelligence**

## How to use this repository

- Browse `Selected.xlsx` for the curated list of FL/PFL studies on human-centric smart buildings.
- Use `Searched.xlsx` together with the search query above to replicate, audit, or extend the review.
- Reuse the curated list as a starting point for benchmarking, secondary studies, or related surveys.
