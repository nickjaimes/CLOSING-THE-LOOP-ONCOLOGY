# CLOSING THE LOOP — ONCOLOGY · BLUEPRINT

**The founding specification.**

*Closing the Loop: AI-Assisted Discovery of Biomarker-Linked Therapeutics
from Multi-Modal Diagnostic Data.*

Founded December 10, 2026 by **Nicolas E. Santiago** — Founder, QUENNE
Initiative, Tokyo / Saitama, Japan.

---

## The idea in one breath

Diagnosis produces data. That data contains biomarkers. Biomarkers point to
therapeutics. Testing those therapeutics produces knowledge. That knowledge
returns to diagnosis. One circle, four stages, no dead ends.

---

## Stage 1 — Multi-Modal Diagnostic Data

Three kinds of evidence, gathered at diagnosis and read **together**:

- **Imaging** — CT, MRI, PET and related scans; quantitative image features
  (radiomics) extracted alongside the clinician's reading.
- **Genomics** — tumour and germline sequencing: mutations, fusions,
  copy-number changes, and expression signatures.
- **Pathology** — tissue slides, digitised; morphology and staining patterns
  read by model and pathologist side by side.

The design principle is *joint representation*: the three modalities are
encoded into one shared picture of the case, so a signal visible in only one
modality can still be weighed against the other two. No single data type is
allowed to speak for the whole patient.

## Stage 2 — Biomarker Identification

From the shared picture, the system proposes **biomarkers** — measurable
signals that characterise the cancer and may mark a vulnerability:

- genomic signatures (a mutation, a fusion, a pathway switched on or off);
- imaging phenotypes that correlate with molecular behaviour;
- pathology patterns linked to known molecular drivers.

Every proposed biomarker carries its evidence with it: which modality it
came from, how strongly it is supported, and what would disprove it. A
biomarker is a hypothesis with a name, not a verdict.

## Stage 3 — Candidate Generation and Selection

Each confirmed biomarker becomes a target for candidate therapeutics, by
two roads:

- **Selection / repurposing** — searching existing, already-characterised
  compounds (approved drugs and studied investigational agents) whose known
  action matches the biomarker, and ranking them by fit, evidence, and
  safety record.
- **Generation** — using generative models to propose new candidate
  compounds shaped against the biomarker's target, for later synthesis and
  testing by qualified laboratories.

The output of this stage is a **ranked shortlist with reasons** — never a
prescription. Each candidate states which biomarker it answers, what
evidence supports it, and what remains unknown.

## Stage 4 — Validation, and the Loop Closes

Candidates are tested in the ordinary, disciplined order of science:
computational checks first, then laboratory models, then — only under full
clinical governance — human studies. Results at every level flow back:

- a candidate that fails teaches the biomarker stage what a false lead
  looks like;
- a candidate that succeeds sharpens the diagnostic stage, which learns to
  spot its biomarker earlier and more surely;
- resistance, when it appears, is itself new diagnostic data — the loop
  turns again.

This feedback is the heart of the design. A pipeline forgets; a loop
learns.

---

## Data principles

1. **Privacy by design.** Patient data belongs to the patient and the
   treating institution. The design assumes data stays where it was
   gathered wherever possible.
2. **Federated where possible.** Models travel to the data; the data does
   not travel to the model. Institutions can collaborate without pooling
   raw patient records.
3. **Human clinician authority, always.** The AI proposes; clinicians
   decide. No output of this system diagnoses, prescribes, or treats. Every
   medical decision remains with qualified human professionals, under the
   laws and ethics of their own institutions and countries.
4. **Evidence travels with every claim.** No silent scores. Each biomarker
   and each candidate carries its supporting evidence and its uncertainty.
5. **No patient data in this blueprint.** This repository contains design
   only — no datasets, no records, no real cases.

---

## What exists / what is future — honest

**Exists today (December 10, 2026):**

- this founding specification and the loop design;
- the founder's twenty sibling project designs, kept as future chapters in
  [ROADMAP.md](ROADMAP.md);
- the companion designs it grows from: QUENNE-MED-AI-OS and the
  Crystalline Genomic Medicine line.

**Future — not yet built:**

- any working model, pipeline, or software implementation;
- any dataset, partnership, or laboratory validation;
- any clinical use of any kind.

Nothing in this repository is a medical product, and nothing here claims a
result. It is a map, drawn carefully, of a road worth building.

---

## License

Apache License 2.0 — see [LICENSE](LICENSE).
Copyright © 2026 Nicolas E. Santiago.
