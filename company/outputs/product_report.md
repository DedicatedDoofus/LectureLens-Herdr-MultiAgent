# LectureLens product and UI report

## Product direction

LectureLens should feel like a lightweight instructor reflection tool: add a timestamped transcript, choose what to inspect, and receive a short set of evidence-linked experiments for the next lesson. The product should present transcript-based coaching signals, not an authoritative grade for the instructor or a measurement of a learner's attention, ability, emotions, or private mental state.

The research handoff supports starting with instructors and tutors running one-on-one or small-group online programming lessons. The prompt-design handoff reinforces an evidence-first experience: each recommendation should show the moment, evidence, impact, action, example prompt, and confidence. The UI should make that chain easy to verify.

## Complete user flow

1. **Orient.** The landing view explains in one sentence that LectureLens turns a lecture transcript into practical next-lesson coaching. A visible note says that the analysis uses transcript evidence and does not measure internal attention or mental states.
2. **Choose evidence.** The instructor selects the built-in synthetic sample for a reliable demo, pastes a transcript, or uploads a plain-text `.txt` transcript. The input area should show the expected timestamp and speaker format.
3. **Choose focus.** The instructor selects All areas, Engagement, Questioning, Clarity, or Participation. All areas is the default; the focus is a prioritization control, not a promise that other categories are omitted.
4. **Check readiness.** Before analysis, the UI confirms that text is present and gives a short reminder to remove unnecessary names or sensitive details. A character/transcript-size hint can prevent avoidable failures.
5. **Analyze.** The instructor clicks **Analyze lecture** and sees a progress state that explains the work: identifying evidence, refining recommendations, and preparing the dashboard. The selected input and focus remain visible.
6. **Understand the result.** The result starts with the analysis title and concise summary, followed by four category scores. Scores are explicitly labeled as heuristic, transcript-based coaching signals.
7. **Verify evidence.** The instructor reviews strengths and recommendation cards. Each card shows category, priority, timestamp, evidence, why it matters, action, a ready-to-use example question, and confidence. The transcript moment should be easy to compare with the recommendation; a future version should add an expandable transcript excerpt or jump-to-timestamp affordance.
8. **Act.** The instructor uses the next-lesson plan as a short checklist and can try the example prompt in the next class. Recommendations remain optional experiments that the instructor verifies against context.
9. **Iterate or reset.** The instructor can change focus and rerun the same transcript, paste/upload a new transcript, or start over. A future production version should offer an explicit **Delete transcript and results** action.

## Required inputs and validation

The current MVP supports these inputs:

- Transcript source: built-in sample, pasted text, or `.txt` upload.
- Timestamped transcript text, preferably with speaker labels such as `[00:15] Student:`.
- Analysis focus: All areas, Engagement, Questioning, Clarity, or Participation.

Minimum validation should reject empty or trivially short text, which the current app does at 40 characters. The UI should also warn when timestamps or speaker labels are absent, without blocking analysis, because the prompt requires the model to acknowledge missing context rather than invent it. Upload errors should identify unsupported file type, decoding failure, or excessive size in plain language. Before submission, show a short privacy reminder: use consented material and redact names, contact details, grades, health information, and other unnecessary identifiers.

For a production flow, add transcript size limits, an optional lesson title/date stored separately from transcript content, a clear consent/purpose acknowledgment, and a reset/delete control. Do not require student names; they do not help the coaching task.

## AI output display

The current dashboard structure is a good demonstration baseline:

- Title and concise summary at the top.
- Four score tiles with progress bars for engagement, questioning, clarity, and participation.
- A **What is working** section to avoid an exclusively deficit-oriented report.
- A prominent **Responsible interpretation** note.
- Recommendation cards with category, priority, timestamp, action, evidence, impact, example prompt, and confidence.
- A numbered next-lesson action plan.
- A visible source label distinguishing Live Gemini analysis, Local demo mode, and Local demo fallback.

Recommended UI refinements are to label scores as “coaching signal / 100,” keep confidence adjacent to evidence, cap the visible recommendation list at the two or three highest-value items, and provide an expandable “why this was suggested” transcript excerpt. If the selected focus has no supported evidence, show a focused limitation message instead of silently presenting unrelated recommendations. Keep the prompt-engineering explanation in an expander so it is available for a class presentation without competing with the coaching result.

The display must never turn a low score into language such as “the student was disengaged” or “the teacher failed.” Use the prompt-design language: “the transcript shows,” “no observable response is present,” and “this may be a useful cue.” Confidence describes evidence quality, not psychological certainty.

## Easy live demonstration

The built-in Java arrays transcript is the best demo path because it is synthetic, timestamped, and contains a clear sequence: setup delay, broad check-ins, learner uncertainty, a successful prediction, a coding task, and an error handled constructively.

Suggested three-minute demo:

1. Open the app and point to the instructor-reflection/privacy note.
2. Leave **Built-in sample**, **All areas**, and **Use Gemini when available** at their defaults.
3. Click **Analyze lecture**. If no key is configured, explain that Local demo mode keeps the presentation deterministic.
4. Show the four scores, then open the questioning recommendation at `01:34` / `05:15`.
5. Point out the evidence, confidence, and example replacement for “Does that make sense?”
6. Use the next-lesson plan to connect analysis to a concrete teaching experiment.
7. Change focus to **Questioning**, rerun, and show focused filtering.
8. Optionally paste a short custom timestamped transcript to prove the input is not hard-coded.

The demo should avoid using real student data. The existing local fallback is valuable for reliability, but it must remain clearly labeled as demo output and not validated measurement.

## Privacy and responsible use

Transcripts may contain names, mistakes, or sensitive educational context. The product should require consent and purpose-limited use, recommend redaction before upload, use access control in any hosted deployment, and provide retention/deletion controls. API keys must remain server-side or in environment configuration and must never be displayed or stored in transcript output. Production logging should avoid raw transcript text by default.

The product should be explicitly limited to low-stakes instructional reflection. It must not be used for grading, discipline, placement, disability decisions, student-risk decisions, surveillance, or inference of protected traits. The instructor should verify timestamps and context before acting. A source badge should say whether the result came from Gemini or the deterministic local fallback, and a future audit view should record model/version and analysis time without retaining unnecessary transcript content.

### Current MVP privacy boundary

The current `lecturelens/app.py` has no authentication or authorization, no automatic redaction, no consent workflow, no retention/deletion control, and no user-facing transcript-persistence control. The pasted or uploaded transcript is held in Streamlit session state during the session, and the app does not provide a durable storage policy or a delete button. The code also sends the transcript to Gemini when a key is configured; users must therefore avoid real sensitive data in this demo and use only consented, redacted material. These are current limitations, not completed safeguards.

Authentication and access control, pre-submission redaction, consent/purpose acknowledgment, explicit deletion, retention limits, logging minimization, and a documented transcript-persistence policy remain future production work. The visible low-stakes and internal-state limitation is present and should remain prominent, but that language does not replace the missing operational controls.

## Error and empty states

- **Empty or too-short transcript:** show an inline warning with the minimum useful input and a button/tip to load the built-in sample.
- **Missing timestamps/speaker labels:** allow analysis but warn that evidence precision and confidence may be reduced; ask the model to state the limitation.
- **Unsupported upload or decode problem:** explain that only plain-text `.txt` files are accepted and suggest paste input.
- **Gemini key missing:** show “Local demo mode is ready,” not a failure. Explain that live analysis requires configuration.
- **Gemini timeout, quota, or API failure:** show a concise fallback notice, retain the user input, and label the deterministic result as fallback. Avoid exposing secrets or an overwhelming stack trace.
- **Malformed or incomplete model JSON:** do not render partial data as trustworthy. Validate the response, show a retry option, and fall back only with an explicit label.
- **No evidence for selected focus:** show “No supported evidence found for this focus” and recommend All areas or a transcript with relevant turns; do not fabricate a recommendation.
- **Unexpected score or missing field:** clamp only for visual safety if necessary, but report the invalid response and prefer retry/fallback. The current schema does not enforce `0..100` score bounds or non-empty recommendation fields, and the current Gemini path parses `interaction.output_text` with `json.loads` without a separate response-validation step. Bounds, required-field validation, and safe retry/fallback behavior are unimplemented hardening work, not current safeguards.
- **Long-running analysis:** use a spinner/status message and keep the page responsive; disable duplicate submissions while the request is active.

## App inspection and implementation decision

The requested root-level `README.md` and `app.py` are absent. The available app is `lecturelens/app.py`, documented by `lecturelens/README.md`, plus `lecturelens/sample_transcript.txt`, `requirements.txt`, and `env.example`. The existing Streamlit app already implements the core flow, built-in sample, paste/upload paths, focus filtering, structured dashboard, prompt expander, local fallback, and source labeling.

No code changes were made in this product-report pass. The current MVP is sufficient for the requested demonstration, and the highest-value follow-ups are production hardening rather than a UI rewrite: response schema validation/bounds, explicit deletion and privacy controls, clearer missing-metadata warnings, and safer malformed-response handling. Those recommendations are recorded above so they can be implemented and reviewed without claiming that the current MVP already provides them.

## Single-AI comparison

The saved baseline is `company/outputs/single_ai_baseline.md`, an independent delegated-AI response prepared from the assignment and available app files without consulting the specialist outputs or QA reviews. It proposes the same core workflow and safety boundary, so the comparison below is an artifact-based comparison rather than a claim of user testing or model benchmarking.

| Dimension | Team result currently provides | Baseline comparison status |
|---|---|---|
| Evidence grounding | Makes evidence-first review central: timestamp, evidence, impact, action, example prompt, and confidence appear on recommendation cards; it also calls for warnings when timestamps or speaker labels are missing. | The baseline also requires exact timestamps, observable evidence, confidence, and an explicit internal-attention limitation. The team result is more operational for UI review because it specifies card-level display, focus-empty behavior, and evidence verification. Neither artifact establishes validated accuracy. |
| Prompt constraints | Carries forward the prompt handoff's supportive-coach framing, observable-evidence boundary, prompt-injection resistance, concise prioritization, and structured output, while explicitly distinguishing prompt intent from app enforcement. | The baseline proposes nearly the same Gemini constraints and a schema-constrained JSON response, but does not provide the team's more detailed implementation caveat about missing runtime response validation. The artifacts support a design comparison, not a claim that one model output was better. |
| Product practicality | Defines the complete Streamlit flow, built-in synthetic demo, paste/upload inputs, focus filtering, progress/fallback states, dashboard hierarchy, recommendation anatomy, and a three-minute demonstration script. | The baseline gives a concise Streamlit plan with the same three input options, focus selector, dashboard, and local fallback, but less detail on readiness checks, error states, focused limitations, and the live-demo sequence. |
| Privacy | States the low-stakes boundary and separately records that the current MVP has no authentication, redaction, consent workflow, retention/deletion control, or transcript-persistence control; it identifies each as future production work. | The baseline recommends consent, de-identification, deletion, retention, access controls, and no surveillance/grading use, but presents them as production requirements rather than a precise current-versus-future inventory. It also notes `store=False` in the Gemini call, which is an implementation detail, not a substitute for the missing controls. |
| Reviewability | Requires visible source mode, strengths, responsible-interpretation note, timestamps, evidence, confidence, actions, and next-lesson plan, and records that malformed model output is not currently schema-validated. | The baseline calls for filterable recommendations and a responsible note, but is less specific about validation gaps and the exact evidence-to-action review surface. The team's report is therefore more explicit about how an instructor verifies output, while neither artifact demonstrates actual usability results. |

The comparison shows a more detailed product and QA handoff in the team result, while the baseline is a useful concise restatement of the same product hypothesis and safeguards. It does not prove that the team result is more effective; instructor testing and output evaluation are still required.

## Handoff conclusion

LectureLens has a coherent, demoable path from transcript to action. Keep the interface evidence-first and compact, make the limitation impossible to miss, preserve strengths alongside opportunities, and separate demo fallback behavior from live AI behavior. The next product milestone should validate the flow with real instructors while measuring recommendation usefulness and review effort; no learning or market-impact claim should be made from this MVP alone.

## Revision after QA v1

This revision adds the required honest single-AI comparison and names the missing baseline artifact, reconciles response-validation language with the actual `lecturelens/app.py` implementation, and separates the current MVP's missing authentication, redaction, consent, retention/deletion, and transcript-persistence controls from future production work.

## Revision after QA v2

Updated the Single-AI comparison to use `company/outputs/single_ai_baseline.md`, comparing the saved baseline and team result across evidence grounding, prompt constraints, product practicality, privacy, and reviewability. The QA v1 note and the current-versus-future implementation and privacy distinctions are preserved.

## Claude baseline provenance

The independent baseline used for comparison is documented at `company/outputs/claude_baseline_provenance.md`. That artifact records the Claude Code tool, `single-baseline` agent, actual run context, exact prompt, input files, and raw result location; the complete baseline is copied to `company/baseline/single_prompt.md`.
