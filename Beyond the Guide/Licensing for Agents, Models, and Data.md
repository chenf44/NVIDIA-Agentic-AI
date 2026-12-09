---
type: "beyond-the-guide"
related_subtopics: ["9.5"]
---

# Licensing for Agents, Models, and Data

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [9.5 Licensing and Regulatory Compliance](../Safety%2C%20Ethics%2C%20and%20Compliance/Licensing%20and%20Regulatory%20Compliance.md)

## Three things to license-check *(general knowledge)*
1. **Code** (frameworks, libraries) — open-source software licenses.
2. **Models** (weights) — model licenses, which often add use restrictions.
3. **Data and outputs** — dataset terms, and whether outputs may train other models.

## Software licenses

| License | Type | Key points |
|---|---|---|
| MIT | Permissive | Keep the copyright notice; no explicit patent grant |
| Apache 2.0 | Permissive | Explicit patent grant; licence ends for anyone who sues over patents in the work; NOTICE and change-notice rules |
| GPL 3.0 | Copyleft | Distributed derivatives must also disclose source under the same licence |

*(FOSS Resources: MIT vs Apache; EU licence comparison)*

## NVIDIA model licenses (examples)
- **NVIDIA Open Model License:** models are commercially usable; you may create and distribute derivative models; NVIDIA claims no ownership of outputs, and an output is not a derivative model. Use must follow NVIDIA's Trustworthy AI terms, and NVIDIA may update the agreement. *(NVIDIA Open Model License)*
- **NVIDIA Community Model License:** production use generally requires running the model with NIM under an NVIDIA AI Enterprise subscription (with listed exceptions), and you may not use the models or their outputs to improve other AI models without NVIDIA's written approval. *(NVIDIA Community Model License)*
- **Internal Scientific R&D Model License:** non-production research only; no distribution or deployment. *(NVIDIA R&D Model License)*

## Exam angle
- "Distil a teacher model into your own student" → check the teacher's licence for output-use restrictions first.
- "Ship a product commercially" → confirm the model licence permits commercial and production use, not just research.

## Sources

- [NVIDIA Open Model License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license)
- [NVIDIA Open Model License text (ScanCode LicenseDB copy)](https://scancode-licensedb.aboutcode.org/nvidia-open-model-2025.LICENSE)
- [NVIDIA Community Model License](https://www.nvidia.com/en-gb/agreements/enterprise-software/nvidia-community-models-license.md)
- [NVIDIA Internal Scientific Research and Development Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-internal-scientific-research-and-development-model-license.md)
- [MIT and Apache 2.0 Licenses Compared (FOSS Resources)](https://www.fosshub.com/resources/licensing/mit-vs-apache/)
- [Licence comparison: MIT, Apache-2.0, MPL-2.0, EUPL-1.2, GPL-3.0 (Interoperable Europe)](https://interoperable-europe.ec.europa.eu/licence/compare/MIT;Apache-2.0;MPL-2.0;EUPL-1.2;GPL-3.0-or-later)
