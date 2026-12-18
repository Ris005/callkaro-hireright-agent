# HireRight Tech – SDE Screening Voice Agent (CallKaro AI)

A voice AI agent, built on [CallKaro AI](https://app.callkaro.ai), that phones SDE applicants for HireRight Tech and runs the first-round screening interview in **Hindi or English**, following whichever language the applicant speaks.

**Agent name on the platform:** `HireRight Tech - SDE Screening - Rishu Anand`

## What the agent does on a call
1. **Confirm:** introduces itself as an AI interviewer, then reconfirms the details HR already has (`{{metadata.*}}`). It never reads out an empty detail.
2. **Basics:** asks for anything missing: college, graduation year, city, current status, experience, notice period.
3. **Technical:** 3–5 SDE questions chosen by experience level, one at a time, with follow-ups based on what the applicant actually said.
4. **Close:** says they will be notified if selected for the second round, then ends the call. It never promises a job or a result.

It handles a **busy** applicant (notes a callback time), a **wrong number** (shares nothing), someone **not interested** (asks the reason once), silence, abuse, language switches, and questions about salary or results.

## Files
| File | Contents |
|---|---|
| `2_Agent_Prompt_PASTE_THIS.txt` | Agent instructions in CallKaro's six Advanced boxes: Role, Goal, Instructions, Call Flow, Guardrails, Rebuttals |
| `1_Dashboard_Settings.md` | Voice, LLM, transcriber, language switching, turn-taking, silence, End Call, and the **20 post-call variables** HR uses to shortlist |
| `3_Test_Calls_Plan.md` | How the agent was tested: the English and Hindi recordings, edge cases, and a quality checklist |
| `test_applicants.csv` | Made-up applicants, some with missing details, for batch test calls |
| `5_Codex_Prompts.md` | Review prompts used to improve the agent against the evaluation criteria and from real transcripts |

## Design choices
- **HR can shortlist without listening:** post-call data covers the outcome (completed / callback / wrong number / not interested), the confirmed details, a project summary, tech stack, technical and communication scores (1–10), strengths, concerns, and a Strong yes / Yes / Maybe / No recommendation.
- **Fair across languages:** the same questions in Hindi and English, technical words kept in English, and scoring on content, not accent or fluency.
- **Safe:** no promises of jobs or results, no personal or sensitive questions, no details shared on a wrong number, and it says honestly that it is an AI.
