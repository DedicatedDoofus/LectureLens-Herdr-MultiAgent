# LectureLens QA and responsible-AI review v1

Status: CHANGES_REQUIRED

## Scope checked

Reviewed `company/inbox/assignment.md`, `company/roles/qa_reviewer.md`, all current specialist outputs in `company/outputs/`, the five role files, and the available application under `lecturelens/` (`app.py`, `README.md`, `requirements.txt`, `env.example`, and the sample transcript).

## What is working

- All required specialist roles and the QA role exist.
- The work is passed through named files, and each specialist output is present.
- The research, prompt, and product outputs are practical and consistently frame LectureLens as transcript-based instructional reflection rather than a grader or surveillance tool.
- The prompt design and `lecturelens/app.py` include evidence-linked timestamps, confidence, a next-lesson plan, a responsible-interpretation note, prompt-injection resistance, and a clearly labeled deterministic fallback.
- Unsupported claims about learning gains, market demand, time savings, or objective engagement measurement are generally identified as hypotheses or validation needs.
- Privacy limitations are explained in the specialist outputs, including consent, redaction, access, retention/deletion, and low-stakes-use boundaries.

## Required changes

1. `company/outputs/product_report.md`: add a concrete `## Single-AI comparison` section. Name the single-AI baseline artifact or explicitly record that it is missing, then compare the team result against that baseline across evidence grounding, prompt constraints, product practicality, privacy limitations, and reviewability. Do not claim a comparison happened without an artifact. If the baseline is unavailable, state that limitation and specify the exact artifact needed to complete the comparison.

2. `company/outputs/research.md`: add a short `## AI-tool and evidence provenance` section identifying the AI tools actually used for the team result and the evidence each tool contributed. Distinguish the Gemini model from the deterministic local fallback; the fallback is not a second AI tool. Remove or label any statement that could read as measured user behavior or market fact when the workspace only supports a product hypothesis.

3. `company/outputs/prompt_design.md`: add a short `## Tool provenance and comparison handoff` section that records the second AI tool required by the assignment (or honestly records that it was not used), explains which output was reviewed, and points the coordinator to the single-AI comparison artifact. Keep the prompt’s safety rules, but explicitly state which are implemented in `app.py` versus recommendations only.

4. `lecturelens/app.py` and `company/outputs/product_report.md`: reconcile implementation claims with the code. The current schema does not enforce `0..100` score bounds or non-empty recommendation fields, and the Gemini result is parsed with `json.loads` without response validation. Either implement those hardening changes in `app.py` or clearly mark them as unimplemented follow-ups in the product handoff; do not describe them as current safeguards.

5. `company/outputs/product_report.md`: make the privacy boundary operationally specific for the current MVP. State that the app currently has no authentication, redaction, consent workflow, retention/deletion control, or transcript persistence control, and keep the production safeguards as future work. Preserve the visible low-stakes and internal-state limitation.

6. Each revised specialist output must retain its own file path, add a `Revision after QA v1` note, and the owning task file must be updated to `Status: DONE` only after that specialist has completed its revision. Do not copy text manually between agents.

## Gate for v2 approval

Approve only after the revised files show: a documented two-AI-tool workflow, an honest single-AI comparison or explicit baseline gap, this v1-to-v2 review loop, practical instructor-facing output, removal or labeling of unsupported claims, explicit current-versus-future privacy limitations, and complete file/status handoffs.
