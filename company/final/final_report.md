# LectureLens final report

Status: APPROVED by QA review v3

## Problem and result

LectureLens supports instructors and tutors who need transcript-grounded coaching on engagement, questioning, clarity, and participation. The team result combines evidence-linked recommendations, confidence, responsible interpretation, and a next-lesson action plan while keeping the product low-stakes and human-in-the-loop.

## Roles and Herdr workflow

The coordinator decomposed the assignment into four task files for research, prompt engineering, product/UI engineering, and QA. Herdr delegated each task to its named role. Agents read their own task files, saved deliverables to the required output or review paths, and updated task status. Research fed prompt design; research and prompt design fed product; QA reviewed the complete output set.

## Handoffs and review loop

The handoffs are preserved in `company/tasks/` and `company/outputs/`. QA v1 marked CHANGES_REQUIRED with concrete revision requests. Each specialist revised its own file and marked its task DONE. QA then produced approved review v2, followed by the provenance/integrity review v3 at `company/reviews/review_v3.md`.

## Second AI tool and baseline

The independent Claude Code `single-baseline` response is preserved at `company/outputs/single_ai_baseline.md` and copied byte-for-byte to `company/baseline/single_prompt.md`. Its provenance, exact prompt, input files, and run context are recorded in `company/outputs/claude_baseline_provenance.md`. The team result is compared with that baseline in `company/final/comparison.md`.

## Requirement checklist

- Research user problem: PASS
- Gemini prompt improvement: PASS
- Product/interface plan: PASS
- Privacy and responsible-AI limits: PASS
- File-based specialist handoffs: PASS
- Herdr delegation and task statuses: PASS
- QA review and revision loop: PASS
- Second AI tool with provenance: PASS
- Independent baseline and comparison: PASS
- QA v3 approval: PASS
