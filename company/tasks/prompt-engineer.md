# Prompt-engineering task

Status: DONE

## QA v1 revision request

Read `company/reviews/review_v1.md`. Revise `company/outputs/prompt_design.md` in place, preserving the prompt engineer's own work. Add `## Tool provenance and comparison handoff`, record the actual second AI-tool usage or honestly record the gap, identify the single-AI baseline artifact status, and distinguish safeguards implemented in `lecturelens/app.py` from future recommendations. Add `Revision after QA v1`. Update this task to `Status: DONE` only after saving the revised output.
Owner: prompt engineer

Read `company/roles/prompt_engineer.md` and `company/inbox/assignment.md`. Wait until `company/outputs/research.md` exists, then inspect it along with any available README.md and app.py. Improve and explain the Gemini prompt used by LectureLens.

Cover persona and constraints, few-shot prompting, iterative refinement, structured output, safety limits, and how the prompt improves user experience. Never claim LectureLens can directly read student thoughts or attention. Save the deliverable exactly to `company/outputs/prompt_design.md`, then change this task file's Status to DONE.
