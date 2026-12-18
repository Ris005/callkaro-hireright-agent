# Prompts for Codex (or any AI)

Paste one prompt at a time. Attach the files named in each.

---

## Prompt A – Review and improve the agent before testing

```
You are a senior voice-AI agent designer acting as a strict reviewer for a hiring assignment.

CONTEXT
CallKaro AI (Forward Deployed Engineer, final round) asked for a voice agent on app.callkaro.ai for a client, HireRight Tech.
The agent calls SDE job applicants and takes the first-round screening interview:
1. Introduce itself as an AI interviewer, then reconfirm the details already in the metadata variables.
2. Ask for anything missing: college, graduation year, city, notice period.
3. Ask three to five SDE questions, with follow-ups based on the answers.
4. Say they will be notified if selected for the second round, then end the call.
Language: Hindi and English, following whichever the applicant speaks.
Never: read out empty details, or promise a job or a result.
Handle sensibly: a busy person, a wrong number, someone not interested.
They judge: (1) Does it work, in both languages, and end cleanly? (2) Is the post-call data enough for HR to shortlist without listening? (3) Is it a good interviewer: natural, one question at a time, follow-ups that react to answers? (4) Sensible handling of missing details, busy, wrong number, not interested.

PLATFORM FACTS (from docs.callkaro.ai)
- Variables in the prompt use {{metadata.key}}. Batch CSV: first column is the phone number, every other column becomes metadata.
- Prompt Mode 2 Advanced has six boxes: Role, Goal, Instructions, Call Flow, Guardrails, Rebuttals.
- Docs rules for prompts: clear numbered sections, say each rule once, no contradictions, be literal, no maths or logic, no arrow symbols, no emojis or special characters, cover every path.
- Post-call variable types: Text, Selector, Boolean, Number. There is a Post Call Analysis Prompt.
- In-call function "End Call" with a description of when to end.

FILES ATTACHED
2_Agent_Prompt_PASTE_THIS.txt (the six prompt boxes) and 1_Dashboard_Settings.md (settings and post-call variables).

YOUR TASK
1. Score the current agent against each of the 4 judging criteria, 1 to 10, with the exact lines that cause each lost point.
2. List every path the call can take (right person, wrong number, family member, busy, not interested, silent, abusive, asks for salary, asks if a bot, switches language, stops halfway, empty name, all details empty, a detail corrected). For each, quote the prompt line that handles it, or say MISSING.
3. Find contradictions, repeated rules, double questions in one turn, and any wording that sounds written rather than spoken.
4. Check that no empty metadata can ever be spoken, including in the greeting.
5. Check that each post-call variable is filled only from the transcript, is useful for shortlisting, and has a clear description and allowed values.
6. Output the improved six boxes in full, ready to paste, plus a short changelog. Keep it short: a voice LLM follows shorter prompts better. No emojis, no arrows, no special symbols.
Do not invent platform features that are not in the facts above.
```

---

## Prompt B – Fix the agent from a real test call (run after every test call)

```
Below is the transcript of a test call (and the post-call variables the platform filled in) for my CallKaro SDE screening agent. The agent prompt is attached.

For this call:
1. List every moment the agent broke a rule: two questions in one turn, a generic follow-up that ignored the answer, praise or judgement of an answer, a read-out empty detail, a promise of a job or result, wrong language, a missed or late end of call, talking over the applicant, a too-long turn.
2. For each, quote the line and give the smallest prompt change that fixes it.
3. Check each post-call variable against the transcript: correct, wrong, or missing. Fix any variable description that caused an error.
4. Rate this call 1 to 10 on each of the 4 criteria: works, useful data, good interviewer, sensible handling.
5. Output only the changed prompt lines, as "replace X with Y".

TRANSCRIPT:
<paste>
POST-CALL VARIABLES:
<paste>
```

---

## Prompt C – Master prompt for ANY assignment (research first, then build)

```
You are my senior engineer and reviewer for a job assignment. I want to be selected, not just submit.

ASSIGNMENT: <paste the full problem statement>
PAST FEEDBACK FROM REJECTED ASSIGNMENTS: <paste any feedback you received>

Work in this order and show each step:
1. RUBRIC: Rewrite the assignment as a checklist of every requirement, deliverable and judging criterion, word for word. Mark what is "must", "nice to have", and what they explicitly do NOT want.
2. RESEARCH: Read the company's own docs and product pages. List the exact features, settings and limits that matter, with links. Note anything undocumented that we must test ourselves.
3. PLAN: The smallest solution that scores full marks on every rubric line, plus one or two touches that show judgement (edge cases, data quality, clear reasoning). No extra scope they did not ask for.
4. BUILD: Produce the deliverables in exactly the format they asked for.
5. TEST LIKE THE EVALUATOR: Run real tests (real calls, real data, real devices), not only synthetic ones. For each rubric line, show the evidence that it passes.
6. REVIEW: Act as the hiring panel. Score each rubric line, find the three weakest points, fix them, and score again.
7. SUBMIT CHECK: Every requested item, named exactly as they asked, nothing missing, nothing extra.

Rules: follow their rubric literally; real tests over claims; plain, specific language; never fake results or data; say clearly what was not tested.
```
