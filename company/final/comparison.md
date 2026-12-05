# Multi-agent result vs. single-AI baseline

Comparison target: `company/baseline/single_prompt.md`, the complete byte-identical copy of the independently generated baseline in `company/outputs/single_ai_baseline.md`. Its provenance is recorded in `company/outputs/claude_baseline_provenance.md`.

| Dimension | Multi-agent team result | Single-AI baseline |
|---|---|---|
| Problem framing | Research report identifies instructors/tutors, pain points, value, assumptions, and evidence limits. | Concise instructor/tutor problem framing and transcript-coaching hypothesis. |
| Prompt design | Adds persona, constraints, few-shot examples, iterative refinement, structured output, injection resistance, uncertainty, and implementation caveats. | Provides a solid evidence-first Gemini prompt and JSON-output direction, with less implementation detail. |
| Product plan | Defines the complete Streamlit flow, inputs, focus filters, dashboard, recommendation cards, error states, privacy boundary, and demo path. | Defines the core inputs, dashboard, fallback label, privacy needs, and limitations. |
| QA and reviewability | Includes file handoffs, QA v1 changes, specialist revisions, provenance checks, and approved v2/v3 reviews. | No team review loop; preserved as an independent response. |
| Privacy | Separates current MVP gaps from future safeguards and keeps the low-stakes human-in-the-loop boundary. | Recommends consent, de-identification, deletion, retention, and access controls. |

The multi-agent result is more reviewable and operationally complete. The baseline remains a useful independent concise response. This is an artifact comparison, not a user study, benchmark, or claim of superior model quality.
