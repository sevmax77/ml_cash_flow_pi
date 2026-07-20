# ML Cashflow Coaching Case Study

End-to-end design proposal for an ML-powered coaching feature that helps small businesses forecast cashflow and receive plain-language, actionable recommendations.

This repository contains:
- Full and condensed design documents
- Architecture diagrams (Mermaid sources + SVG exports)
- Presentation materials (slides + speaker assets)
- Sample system outputs across pipeline stages

## Repository Purpose

This is a portfolio/case-study deliverable, not a production service codebase.
It demonstrates system thinking across:
- Platform architecture for ML + LLM-assisted coaching
- Delivery strategy (MVP-first, progressive rollout, guardrails)
- Stakeholder communication (technical and non-technical)

## Key Deliverables

- Full technical design: [DESIGN_DOC_FULL.md](DESIGN_DOC_FULL.md)
- Condensed 2-3 page version: [DESIGN_DOC_SUMMARY.md](DESIGN_DOC_SUMMARY.md)
- Original case prompt: [MLEngineerCaseStudy_Clean.md](MLEngineerCaseStudy_Clean.md)
- Slide deck source: [SLIDES.md](SLIDES.md)
- Speaker materials:
  - [SPEAKER_NOTES.md](SPEAKER_NOTES.md)
  - [SPEAKER_SCRIPT.md](SPEAKER_SCRIPT.md)

## Architecture Diagrams

- Full architecture (Mermaid): [diagrams/full_arch.mmd](diagrams/full_arch.mmd)
- Slide architecture (Mermaid): [diagrams/slide_arch.mmd](diagrams/slide_arch.mmd)
- Summary architecture (Mermaid): [diagrams/summary_arch.mmd](diagrams/summary_arch.mmd)
- Exported SVGs:
  - [assets/full_arch.svg](assets/full_arch.svg)
  - [assets/slide_arch.svg](assets/slide_arch.svg)
  - [assets/summary_arch.svg](assets/summary_arch.svg)

## Sample Outputs

The [sample_outputs](sample_outputs) folder includes representative outputs from each stage of the proposed system pipeline.

Start here for an index and walkthrough:
- [sample_outputs/README.md](sample_outputs/README.md)

Examples include:
- Structured trigger records
- LLM prompt/output examples
- Guardrail evaluation logs
- Monitoring dashboards and model governance artifacts
- User-facing UI mockups

## Suggested Reading Order

1. [MLEngineerCaseStudy_Clean.md](MLEngineerCaseStudy_Clean.md) for context and constraints
2. [DESIGN_DOC_SUMMARY.md](DESIGN_DOC_SUMMARY.md) for a quick executive pass
3. [DESIGN_DOC_FULL.md](DESIGN_DOC_FULL.md) for complete architecture and rationale
4. [SLIDES.md](SLIDES.md) for presentation framing
5. [sample_outputs/README.md](sample_outputs/README.md) for concrete artifact walk-through

## How To Review This Repository

1. Read the summary doc first for scope and assumptions.
2. Validate architecture choices in the full design doc.
3. Cross-check with sample outputs to see how design decisions show up in user/system artifacts.
4. Use slide and speaker docs for a 30-minute presentation narrative.

## Included Exported Assets

This repo includes rendered and shareable files for convenience:
- PDF exports of design docs and speaker notes
- PPTX and PDF slide exports
- PNG mockups and monitoring visuals

## Scope and Non-Goals

In scope:
- Architecture and delivery design
- Model/LLM integration strategy
- Guardrail, monitoring, and collaboration strategy

Out of scope:
- Production application source code
- Infrastructure deployment scripts
- Executable training/inference pipelines

## License

No explicit license file is currently included. If this repository is intended for reuse, add a license file (for example, MIT) in a follow-up update.
