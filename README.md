# Project Echo // Shadow Museum Provenance Atlas

[![Live Demo](https://img.shields.io/badge/Live_Demo-echo.aethelburg.network-16a34a.svg)](https://echo.aethelburg.network)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](LICENSE)
[![Engine](https://img.shields.io/badge/Engine-FastAPI%20%2B%20Embedded%20Graph%20%7C%20Neo4j-black)](#architecture)
[![Tests](https://img.shields.io/badge/Tests-10%2F10_unittest_passing-brightgreen.svg)](#integrity--security-test-suite)
[![Legal Basis](https://img.shields.io/badge/Forensics-Hague%20IV%20Art.%2056%20%7C%20Washington%20Principles-991b1b)](#core-capabilities)

> **Serverless Live Demo (instant in-browser, zero login or install — trilingual EN / DE / FR):** **[https://echo.aethelburg.network](https://echo.aethelburg.network)**

**Project Echo (`Shadow Museum Provenance Atlas`)** is a local-first, open-source provenance and restitution research workbench built as a privacy-preserving alternative to proprietary museum software. It enables small archives, independent provenance researchers, journalists, and communities of origin to reconstruct colonial object biographies, expose conflicting acquisition narratives (*"donation"* vs. *military looting raid*), verify historical photo-chains without cloud AI, and generate audit-ready Freedom-of-Information (`IFG`/`FOIA`) and restitution dossiers.

---

## Visual Overview

### 1. Forensic Knowledge Graph & Narrative Dissonance (`1,999` Contested Claims)
![Project Echo Knowledge Graph and Entity Index](docs/screenshots/01_echo_overview.png)
*Interactive knowledge graph juxtaposing official museum acquisition labels (`SCHENKTE` / donated) directly against primary archival and military records (`RAUBTE` / looted, `ENTEIGNETE` / confiscated), alongside the searchable object and actor index.*

### 2. Geospatial Restitution Map (`48` Polities · `71` Depot Vectors)
![Project Echo Geospatial Restitution Map](docs/screenshots/02_echo_map_or_view.png)
*Geospatial projection of historical Cameroonian polities (`1884–1916`), documented military/punitive expeditions (`243`), and museum transfer routes into European depots (`71` vectors).*

### 3. Visual Photo-Chain Forensics (`RootSIFT-128D` + 6-DOF Affine RANSAC)
![Project Echo Visual Photo-Chain Forensics](docs/screenshots/03_echo_forensics.png)
*Deterministic, offline structural image comparison reconstructing object biographies across dated historical plates (`1902 -> 1908 -> 2024`) without continuous inventory numbers — achieving `29/32` geometric inliers (`91 %`, `0.74 px` RMSE, calibrated Shannon entropy `H(p) = 0.2423`) while explicitly rejecting stylistically similar cousin carvings under Human-in-the-Loop sign-off.*

---

## Verified Key Metrics (Current Prototype)

| Dimension | Verified Baseline | Technical Basis |
| :--- | :--- | :--- |
| **Knowledge Graph Snapshot** | **`2,223` nodes · `6,628` sourced edges** | Embedded `seed_graph.json.gz` (Zero-Docker) + optional Neo4j 5 scaling (`> 40,000` objects) |
| **Cataloged Heritage Corpus** | **`2,148` objects · `60` actors · `8` depots · `7` primary sources** | Multilingual extraction (`DE / EN / FR`), page-level citations |
| **Forensic Conflict Detection** | **`1,999` narrative collisions · `83` provenance gaps** | First-class multigraph dissonance + 1-click `IFG`/`FOIA` ledger inquiry generator |
| **Geospatial Coverage** | **`48` origin polities · `243` expeditions · `71` depot routes** | Interactive Leaflet/Canvas restitution map + Key Objects watchlist (`POIs`) |
| **Visual Photo-Chain Forensics** | **`29/32` inliers (`91 %`), `0.74 px` RMSE, `H(p) = 0.2423`** | OpenCV `RootSIFT-128D` + 6-DOF Affine RANSAC + Human-in-the-Loop commit gate |
| **Runtime Footprint & License** | **Zero-Docker · 100 % Offline · `AGPL-3.0`** | Local Python FastAPI + React/TypeScript (Vite), `10/10` integrity/security tests passing |

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Multilingual Sources (DE / EN / FR)"]
        Docs["PDF, TXT, CSV, XLSX - Planned: LIDO-XML & CIDOC-CRM"]
        Photos["Historical Plates & Catalog Scans"]
    end

    subgraph Core["Project Echo Local Workbench (Zero-Docker)"]
        Ingest["Provenance Extractor - Inventory & Actor Normalizer"]
        Graph[("Embedded Multigraph Store - JSON/SQLite + Optional Neo4j 5")]
        Dissonance["Dissonance & Gap Detector - Contested Narratives + Provenance Gaps"]
        Vision["Visual Photo-Chain Engine - RootSIFT-128D + 6-DOF RANSAC + Entropy"]
        HitL["Human-in-the-Loop Gate - Curator & Researcher Approval"]
    end

    subgraph Outputs["UI & Court-Ready Outputs"]
        UI["React / TypeScript Atlas - Graph + Geo-Map + Case Board"]
        Dossiers["PDF Dossiers, IFG/FOIA Letters, HLKO Art. 56 ZIP Bundles"]
        Share["Planned: Signed Offline Case Archives - Decentralized Exchange"]
    end

    Docs --> Ingest --> Graph
    Photos --> Vision --> HitL --> Graph
    Graph --> Dissonance --> UI
    Graph --> Dossiers
    Graph --> Share
```

---

## Core Capabilities

1. **Dual-Engine Knowledge Graph (Zero-Docker Embedded Store + Optional Neo4j Bolt)**:
   - Launches **instantly without Docker** directly from the verified research snapshot `seed_graph.json.gz` (`2,223` nodes, `6,628` sourced relations, `2,148` cultural-heritage objects, `60` colonial actors, `8` German museum depots, `7` primary publications).
   - Automatically connects to a local or remote **Neo4j 5 instance** (`bolt://localhost:7687`) whenever available (scaling to `> 40,000` objects in macro-cluster mode).

2. **Multigraph Dissonance & Forensic Filters**:
   - **Contested Narratives (`1,999` collisions)**: Juxtaposes official museum inventory claims (`SCHENKTE` / *donated*, `VERKAUFTE_AN` / *sold*) directly against primary military sources (`RAUBTE` / *looted*, `ENTEIGNETE` / *confiscated*, with page-level citations including the *Atlas der Abwesenheit*).
   - **Provenance Gaps (`83` depot holdings without an acquisition chain)** including a one-click Freedom-of-Information (`FOIA` / German `IFG`) accession-ledger inquiry generator.
   - **Ghost Objects & Probabilistic Suspicion Edges (`VERDACHT_AUF`)**: Surfaces missing looted artifacts with no confirmed current depot alongside spatio-temporal military expedition correlations.

3. **Geospatial Restitution Map (`[GEO-MAP (RESTITUTION)]`) & Key-Object Case Board (`POIs`)**:
   - Interactive projection of `48` historical Cameroonian polities/districts, `243` documented military and punitive expeditions, and `71` depot transfer vectors to Europe, paired with a curatable **Key Objects watchlist (`POIs`)** for targeted restitution casework.

4. **Visual Photo-Chain Forensics (`[VISUAL FORENSICS (PHOTO-CHAIN)]`)**:
   - Reconstructs object biographies **without continuous inventory numbers** solely across dated historical photo series (*1902 glass-plate field photograph* -> *1908 dealer sales catalog* -> *contemporary depot digitization*).
   - **Culturally respectful structural geometry instead of generic style AI**: Illumination-invariant `RootSIFT-128D` microstructure descriptors paired with strict **6-DOF Affine RANSAC** and calibrated **Shannon entropy `H(p)`** cleanly reject stylistically related carvings from the same culture as non-identical, committing candidate chains to the knowledge graph only after **Human-in-the-Loop** specialist approval.

5. **Multilingual Source Ingestion (`EN / DE / FR`) & Hague Convention Restitution Packages**:
   - Recognizes German (`III C`, `VK`) and international inventory formats (`British Museum Af1897,...`, `Musée du quai Branly 71.1892...`, `AfricaMuseum Tervuren EO.0.0...`), international museums, communities of origin (including *Benin/Edo, Asante, Dahomey, Nso, Bamum, Ovaherero/Nama, Maji-Maji, Maqdala, Rapa Nui*), and dynamically titled historical actors across PDF, TXT, CSV, and XLSX sources.
   - One-click generation of print-ready **individual restitution dossiers (PDF)**, **route/actor batch archives (ZIP)**, and asynchronous **international-law restitution packages citing Hague Convention IV (HLKO) Arts. 46, 47, and 56**.

---

## Roadmap & Verifiable Milestones (10-Month Plan)

### Phase 1 — Core Productization & Pilot Co-Design (Months 1–6)

| Month | Work Package | Verifiable Deliverable |
| :---: | :--- | :--- |
| **M1** | **Pilot Group & Domain Discovery** | 5–8 practitioner pilot group formed (Berlin restitution initiatives, provenance researchers, small municipal archives); structured format & workflow interviews documented. |
| **M2** | **Generic Data Model & Standards** | Corpus-agnostic collection schema plus open **LIDO-XML**, **CIDOC-CRM**, and CSV import/export adapters tested against real partner spreadsheets. |
| **M3** | **Zero-CLI Desktop Packaging & i18n** | Standalone 1-click desktop bundles (Linux, macOS, Windows) and full trilingual UI (`DE / EN / FR`); first non-technical usability test round. |
| **M4** | **Decentralized Case Exchange & Forensics UX** | Signed offline `JSON/ZIP` case-file bundles for peer-to-peer partner collaboration without a central server; refined photo-chain review workflow from pilot feedback. |
| **M5** | **Public Practice Workshops & Hardening** | 2 public hands-on workshops (Berlin & remote), security/privacy hardening review, and pilot feedback integration. |
| **M6** | **Release v1.0 & Handbooks** | Tagged `v1.0` desktop & source release, trilingual user manuals (`DE / EN / FR`), GLAM/heritage showcase demos, transition into sustainability phase. |

### Phase 2 — Community Adoption, Governance & Sustainability (Months 7–10)

| Month | Work Package | Verifiable Deliverable |
| :---: | :--- | :--- |
| **M7** | **Independent Field Testing & Training Kit** | Field deployment tests with `>= 3` independent archives/initiatives; short trilingual video tutorials, `IFG` request templates, and LIDO import playbooks (`DE / EN / FR`). |
| **M8** | **Train-the-Trainer Workshops** | 2 dedicated Train-the-Trainer sessions (Berlin & remote with heritage partners in communities of origin) enabling self-sufficient dataset curation. |
| **M9** | **Governance & Follow-On Funding** | Public Maintainer Handbook, Co-Maintainer onboarding, fiscal-host / Open Collective or non-profit stewardship setup, and submitted follow-on grant proposals (e.g. NLnet, Deutsches Zentrum Kulturgutverluste). |
| **M10** | **Evaluation & Long-Term Handover** | Public adoption evaluation report, active community support channels, and documented multi-maintainer release/maintenance schedule. |

---

## Community, Governance & Long-Term Sustainability

Open-source public-interest tools only outlive their initial grant when adoption, governance, and maintenance are designed in parallel with code:

1. **Direct Practice Roots (Not Build-and-Hope)**: Project Echo grew directly out of archival and exhibition collaboration with **PAWLO-Masoso e.V.** in the context of the **Global Cultural Assembly** (*Beziehungsweise Familie*, Humboldt Forum Berlin). Pilot co-design starts in Month 1 with real provenance practitioners rather than after release.
2. **Low-Friction Onboarding for Non-Developers**: Cultural heritage contributors can help without writing code — by testing desktop installers, translating UI strings (`DE / EN / FR`), validating LIDO/CSV mappings, or contributing anonymized edge-case formats. See **[CONTRIBUTING.md](CONTRIBUTING.md)**.
3. **Transparent Governance Path**: Releases follow semantic versioning, public issue triage (`good first issue` / `help wanted`), and lightweight RFCs for schema changes (`LIDO`/`CIDOC-CRM`), explicitly onboarding co-maintainers from the GLAM and civic-tech communities during Months 7–10.
4. **Sustainable Non-Proprietary Funding**: The core tool remains permanently free and open under **`AGPL-3.0`** with zero cloud lock-in. Long-term maintenance is designed around a mix of public heritage/open-infrastructure grants (NLnet, cultural heritage foundations), community fiscal hosting (Open Collective / German non-profit partner), and optional institutional integration/training support for larger archives.

---

## Quick Start (Zero-Docker)

```bash
# 1. Install Python dependencies & build the frontend bundle once
pip install -r requirements.txt
cd shadow-museum-atlas && npm install && npm run build && cd ..

# 2. Launch the complete system (API + compiled Shadow Museum frontend) on port 8088
python3 serve_graph_api.py
```

Open in your browser: **[http://localhost:8088](http://localhost:8088)**

*(For write operations such as annotations, manual edges, or document uploads, set `ECHO_RESEARCHER_KEY`, e.g. `ECHO_RESEARCHER_KEY=my-secret-key python3 serve_graph_api.py`.)*

### Optional: Frontend Dev Mode & Neo4j Scaling
```bash
# Optional Neo4j backend via Docker:
docker run -d --name project-echo-neo4j -p 7474:7474 -p 7687:7687 -e NEO4J_AUTH=none neo4j:5
python3 import_seed.py

# Rebuild frontend:
cd shadow-museum-atlas && npm install && npm run build
```

---

## Integrity & Security Test Suite

```bash
python3 -m unittest discover tests -v
```
Verifies authentication (`{SHA}`, `sha256$`, POSIX `$6$` crypt, guest/researcher isolation), all embedded-graph API endpoints, multilingual provenance extraction, visual photo-chain decoy rejection (`RootSIFT` + 6-DOF Affine RANSAC), PDF/ZIP/HLKO dossier generation, path-traversal hardening, and Shannon-entropy calibration invariants (`backend/echo_lgnn_tensor.py`).

---

## Contributing & License

Contributions from software engineers, provenance researchers, archivists, and translators are warmly welcome — please read **[CONTRIBUTING.md](CONTRIBUTING.md)** to get started.

*License: GNU Affero General Public License v3.0 (`AGPL-3.0`)*
