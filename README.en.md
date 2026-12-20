# Shunsuke

[日本語](README.md) | English

**Pharmacy / Life Science × Data Science & AI Engineering**

I build **reproducible analysis pipelines and evidence-linked AI software** for drug discovery and structural biology—focusing on independent verification rather than treating model scores as black boxes.

- **Try it live**: [FoldLens Live Demo](https://shunsuke-max.github.io/foldlens-portfolio/) (client-side, preloaded with real AF3 cases)
- **Read the code**: [foldlens-core](https://github.com/Shunsuke-max/foldlens-core/blob/main/README.en.md) (TypeScript · 145 tests) / [VAMP721 Ensemble](https://github.com/Shunsuke-max/vamp721-structural-ensemble/blob/main/README.en.md) (Python · pytest)
- **Explore site**: [Morphē Portfolio](https://shunsuke-max.github.io/)

---

## Featured Projects

### 1. FoldLens — Evidence-Linked AlphaFold 3 Workspace

A local-first AI research workspace for comparing and auditing AlphaFold 3 predictions without uploading unpublished structures.

<a href="https://shunsuke-max.github.io/foldlens-portfolio/">
  <img src="https://raw.githubusercontent.com/Shunsuke-max/foldlens-portfolio/main/assets/real-af3-case1-overview.png" alt="FoldLens live demo analyzing real AlphaFold 3 predictions in the browser" width="100%" />
</a>

- **Problem uncovered**: Summary scores (e.g., `ipTM 0.79`) mask cases with **5/5 geometric consensus but elevated interface PAE (11.0 Å)**, large 3-chain divergence (**60.3 Å** overall RMSD), and duplicate-coordinate files.
- **Design**: Runs deterministic geometry/PAE calculations locally in Web Workers, separated from a 6-tool read-only AI research agent (max 4 steps, Zod 4 validation) grounded in computed facts.
- **Stack**: TypeScript, React, Express, Web Workers, 3Dmol.js, OpenAI Responses API, Zod, Electron, Vitest (**20 files · 145 tests**)
- **Links**: [Live Demo](https://shunsuke-max.github.io/foldlens-portfolio/) · [Core Engine](https://github.com/Shunsuke-max/foldlens-core/blob/main/README.en.md) · [Case Studies](https://github.com/Shunsuke-max/foldlens-portfolio/blob/main/README.en.md) · [macOS Releases](https://github.com/Shunsuke-max/foldlens-releases/releases) *(commercial auth/billing app kept private)*

---

### 2. VAMP721–PICALM1a — Structural Ensemble Pipeline

A reproducible Python workflow using BioEmu-2 (`equilibrium` mode) to sample protein-complex ensembles with independent post-hoc quality checks.

<a href="https://github.com/Shunsuke-max/vamp721-structural-ensemble/blob/main/README.en.md">
  <img src="https://raw.githubusercontent.com/Shunsuke-max/vamp721-structural-ensemble/main/assets/helix_and_contact_frequency.png" alt="VAMP721–PICALM1a DSSP alpha-helix and interchain C-alpha contact frequencies (<8 A)" width="100%" />
</a>

- **Problem uncovered**: BioEmu-2's default `check_physicality` passed **8/8** frames despite residual interchain steric clashes.
- **Solution**: Added an independent `SciPy cKDTree` heavy-atom check (`< 2.2 Å`) that caught **2 frames (1.62 Å / 2.02 Å)**, paired with 6/8/10 Å sensitivity analysis, mean BSA (`2,411.3 Å²`), and a tested module (`pytest` + `ruff` CI).
- **Stack**: Python, Jupyter Notebook, BioEmu-2, PyTorch, MDTraj, SciPy, NumPy, pandas, Matplotlib, pytest
- **Links**: [Repository & Executed Notebook](https://github.com/Shunsuke-max/vamp721-structural-ensemble/blob/main/README.en.md)

---

### 3. AI-Driven Protein Design Portfolio

Computational design workflows, hypothesis tracking, and failure-mode logs for the Anthropic × Adaptyv Protein Design Competition 2026 (Open Track), covering **EGFR, TfR1, and KRAS G12D pMHC**.

- **Highlights**: Separates roles and limitations across backbone generation, sequence design, and structure re-prediction (RFdiffusion3, ProteinMPNN, LigandMPNN, Boltz-2, AlphaFold 3).
- **Links**: [Computational Research Portfolio](https://github.com/Shunsuke-max/protein-design-portfolio/blob/main/README.en.md)

---

## Other Projects

| Project | Overview | Links |
| :--- | :--- | :--- |
| **Part5 Pro** | Published TOEIC Part 5 iOS app. Fixed SM-2 scheduling edge cases with regression tests and ran an automated structural audit across **3,966 questions (59 dev files)**—finding zero structural errors while cataloging content-level review items. | [Portfolio (JP)](https://github.com/Shunsuke-max/part5-pro-portfolio) · [App Store](https://apps.apple.com/jp/app/part5-pro/id6748593708) |
| **English Expressions** | Zero-dependency static web tool with **108 conversation expressions (168 dialogues)** and **300 EIKEN Grade 1 expressions (900 examples)**, plus search, filters, and data-validation scripts. | [Repository](https://github.com/Shunsuke-max/eiken-grade1-speaking) |
| **Data Science Lab** | Bilingual learning project connecting intuition, math, code, and teaching notes (Module 01: linear regression, browser app, notebook, and tests). | [Repository](https://github.com/Shunsuke-max/data-science-lab) |
| **Hitokoto English** | Personal iOS app giving AI feedback on everyday English writing (private repo). | — |

---

## Technical Stack

| Area | Technologies & Tools |
| :--- | :--- |
| **Data Science & Scientific Computing** | Python, Jupyter Notebook, Google Colab, NumPy, pandas, SciPy, Matplotlib, PyTorch, pytest |
| **Structural Biology & Molecular Analysis** | MDTraj (DSSP / SASA / contact analysis), 3Dmol.js, py3Dmol |
| **Biomolecular AI Models** | AlphaFold 3, Boltz-2, BioEmu-2, RFdiffusion3, RFD4-Proteina, ProteinMPNN, LigandMPNN |
| **AI Agents & Web / Desktop** | TypeScript, React, Express, Web Workers, OpenAI Responses API, Zod, Electron, Supabase, Stripe |
| **Mobile, Testing & CI** | Swift, SwiftUI, Core Data, Combine, Vitest, GitHub Actions, Fastlane |

---

## Technical Writing

- [UX Writing in Scientific AI Software (JP)](https://github.com/Shunsuke-max/foldlens-portfolio/blob/main/docs/ux-writing-in-scientific-ai.md) — FoldLens case studies and an [8-point content quality checklist](https://github.com/Shunsuke-max/foldlens-portfolio/blob/main/docs/ux-writing-checklist.md).

---

## Core Principles

1. **Separate prediction from proof**: Never equate confidence scores or geometric agreement with experimental binding; always show uncertainty and falsification conditions.
2. **Automate verification**: Track environments, parameters, and failure logs, and validate model outputs with independent checks.
3. **Split computation from LLM reasoning**: Keep numerical metrics deterministic and ground AI explanations in those facts.
4. **Treat language as software quality**: Review naturalness, factual precision, terminology consistency, and signal-to-noise alongside code and tests.
