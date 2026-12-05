# Independent delegated AI baseline

- **Provenance:** Independent delegated AI baseline, prepared without consulting specialist outputs or QA reviews.
- **Input files read:** `company/inbox/assignment.md`; `lecturelens/README.md`; `lecturelens/app.py`; `lecturelens/sample_transcript.txt`; `lecturelens/env.example`; `lecturelens/requirements.txt`.
- **Run context/date:** Baseline response generated in the LectureLens workspace on 2026-12-04 (America/Los_Angeles), from the assignment brief and available application files only.
- **Baseline result:** The response below is preserved faithfully as this independent baseline.

## User problem

Online instructors can see attendance but rarely receive specific feedback about where a lesson lost clarity, elicited weak participation, or missed a useful understanding check. LectureLens should turn a timestamped lecture transcript into evidence-linked coaching actions an instructor can try in the next lesson. The initial user is a one-on-one or small-group programming instructor or tutor.

## Gemini prompt

Use Gemini as a supportive instructional coach. Analyze only observable transcript evidence: timestamps, questions, pauses, explicit uncertainty, errors, and completed responses. Do not infer attention, motivation, emotion, ability, or learning from silence or a score alone. Separate evidence from interpretation, cite exact timestamps, and state uncertainty.

Ask the model to:

1. Identify strengths and the highest-value opportunities for engagement, questioning, clarity, and participation.
2. Produce concise recommendations with category, priority, timestamp, evidence, likely instructional impact, concrete action, example teacher prompt, and confidence.
3. Provide a short next-lesson action plan and an explicit note that the system does not measure internal attention.
4. Return only schema-constrained JSON for reliable rendering; use a low confidence or omit a claim when the transcript does not support it.

Example transformation: replace a broad “Does that make sense?” with a timestamped recommendation for a retrieval or prediction question, such as “What value will `scores[1]` contain, and why?”

## Product/interface plan

Build a Streamlit MVP with three input options: built-in sample, pasted timestamped transcript, and `.txt` upload. Let the instructor choose All areas, Engagement, Questioning, Clarity, or Participation, then run analysis.

Present a dashboard containing:

- Four 0–100 indicators, clearly labeled as transcript-based coaching signals rather than measurements of a learner.
- A short summary and strengths.
- Filterable recommendations showing category, priority, timestamp, evidence, impact, action, example prompt, and confidence.
- A next-lesson plan with a few practical steps.
- A responsible-interpretation note and a visible label when deterministic local demo mode is used instead of Gemini.

Keep the workflow simple: add evidence → select focus → analyze → inspect evidence and actions. Preserve the local fallback for demos, but make its status explicit and add an API health check, authentication, deletion controls, and cost limits before production use.

## Privacy

Treat transcripts as potentially sensitive educational records. Minimize collection, avoid storing raw transcripts by default, use `store=False` for model calls, provide clear deletion controls, protect API keys and credentials, encrypt data in transit and at rest if storage is introduced, restrict access, and document retention. Obtain appropriate instructor/learner consent and avoid using the tool for surveillance, grading, discipline, admissions, or labeling a student’s ability or internal state. Prefer de-identification and configurable retention for any saved history.

## Limitations

Transcript-only analysis misses tone, pacing, visuals, code-screen context, nonverbal participation, and speaker-attribution errors. Silence is ambiguous, and scores are heuristic indicators rather than validated measures. Gemini may hallucinate, overgeneralize, or produce uneven recommendations even with a schema. Timestamp quality and transcript completeness limit evidence quality. The MVP does not yet provide speech-to-text, diarization, audio/video analysis, longitudinal instructor history, expert-validated evaluation, or robust fairness testing. Recommendations should therefore support instructor reflection and human judgment, not replace it.
