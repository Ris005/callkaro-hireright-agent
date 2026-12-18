# CallKaro dashboard – every setting to choose

Source: docs.callkaro.ai, read on 17 Dec 2026. Field names match the docs; the screen labels may differ slightly.

## Agent
- **Agent name** (this exact name goes in the email): `HireRight Tech - SDE Screening - Rishu Anand`
- **Prompt mode:** Mode 2 – Advanced. Paste the six boxes from `2_Agent_Prompt_PASTE_THIS.txt`.
- **Prompt snippets:** turn on **Language Switching Snippet** and **Security Guardrails Snippet**.

## Call start and end
- **Call initiation:** Agent Initiates with Custom Message:
  `Hello, this is Riya, an AI interviewer calling from HireRight Tech's HR team about your application for the Software Development Engineer role. Am I speaking with {{metadata.name}}?`
  - If your test row has no name, the call flow already handles it. If the box shows the raw `{{metadata.name}}`, switch to "Agent Initiates Naturally" instead.
- **Initial Delay for Outbound Calls:** 1 second
- **Allow Initial Message Interruption:** ON
- **In-call function, End Call.** Description:
  `End the call right after you have said the closing line, or when it is a wrong number, the person is busy and a callback time is noted, the person is not interested, the person asks to stop, or the person is abusive. Never end the call in the middle of a question.`
- **End Call Message:** leave it empty. The closing line is already in the call flow.

## Voice, language model, speech-to-text
- **Voice provider:** ElevenLabs (the docs say it's the one for Hindi and English). Pick a clear Indian female voice that sounds natural in **both** Hindi and English. Try 2–3 voices with a test call.
  - **Voice Speed:** about 1.0 (slower if it sounds rushed)
  - **Voice Stability:** medium-high, so the tone stays steady
- **LLM:** `callkaro/arjuna-2.5` (recommended in the docs)
  - **Temperature:** 0.3 (stable but still natural)
  - **Secondary LLM:** any GPT option, as a backup
- **Transcriber (speech-to-text):** **Sarvam**, because it supports Hindi and Hinglish.
  - **Transcriber Language:** Hindi or multi/Hinglish if that's offered
  - If English answers get transcribed badly, try **Soniox** with both languages, and add these **Keywords**: hash map, array, time complexity, database, index, API, Redis, React, Node, Java, Python, DSA, notice period.

## Language switching (Agent Configurations)
- **Default Language:** English
- **Language Switching:** ON
- **Allowed Languages:** Hindi, English
- **Language Switch Min Words:** 3
- **Language Switching Instructions:** `Reply in the language the applicant is speaking. If they mix Hindi and English, reply in natural Hinglish and keep technical words in English.`

## Interruptions and turn-taking
- **Interrupt Min Words:** 2 (stops "hmm" and "okay" from cutting the agent off)
- **Silence Duration:** around 800–1000 ms, so the applicant gets time to think in technical answers before the agent jumps in. If the agent cuts people off mid-thought, raise it.
- **Max Endpointing Delay:** a bit higher than default, for the same reason.

## Silence
- **Silence Strategy:** Basic
- **Wait Till User Reply:** 8 seconds
- **Silence Message Count:** 2 (then the call ends)
- **Silence Instructions:** `If the applicant is silent, gently ask if they are still there, or if they want the question repeated. If they are thinking about a technical answer, say take your time.`

## Call settings
- **Time Limit:** 900 sec (15 min)
- **Leave Voicemail Message:** OFF
- **Noise Cancellation:** ON, Strategy = Callkaro
- **Background Noise:** OFF
- **Format To Number As Indian:** ON

## Post-call extraction
- **Post Call Strategy Model:** `callkaro/krishna-2.5` (recommended)
- **Post Call Analysis Prompt:**
  `You are helping HR shortlist SDE applicants. Read the transcript and fill each variable only from what the applicant actually said. If something was not asked or not answered, leave it empty or choose "Not discussed". Judge answers on correctness, depth and clarity, not on English fluency or accent. Hindi and English answers must be judged the same way.`

### Post-call variables (20)
Each one: **name** · type · description (the description tells the model what to fill in).

**Call outcome**
1. **call_outcome** · Selector: `Interview completed`, `Partially completed`, `Callback requested`, `Wrong number`, `Not interested`, `No response or call dropped` · How the call ended.
2. **callback_time** · Text · If they asked for a callback, the day and time they gave, word for word. Otherwise empty.
3. **not_interested_reason** · Text · If not interested, the reason they gave. Otherwise empty.
4. **language_used** · Selector: `English`, `Hindi`, `Hinglish` · The main language the applicant spoke.

**Confirmed details**
5. **full_name** · Text · Applicant's name, as confirmed or corrected on the call.
6. **college** · Text · College, as confirmed or corrected.
7. **graduation_year** · Number · Year of graduation, for example 2025.
8. **city** · Text · Current city.
9. **current_status** · Selector: `Student`, `Working`, `Between jobs` · Current status.
10. **experience_years** · Number · Total professional experience in years (0 for freshers).
11. **notice_period** · Selector: `Immediate`, `15 days`, `30 days`, `60 days`, `90 days or more`, `After graduation`, `Not discussed` · When they can join.
12. **details_corrected** · Boolean · True if the applicant corrected any detail HR had.

**Interview**
13. **questions_asked** · Number · How many main technical questions were asked.
14. **project_summary** · Text · One or two lines: what they built, their role, the tech used.
15. **tech_stack** · Text · Languages, frameworks and tools they mentioned, comma separated.
16. **technical_score** · Number · 1 to 10. Overall technical depth and correctness across all questions.
17. **communication_score** · Number · 1 to 10. Clarity of explanation, regardless of language or accent.
18. **strengths** · Text · Up to 2 specific strengths, with what they said.
19. **concerns** · Text · Up to 2 specific gaps or red flags, with what they said. Empty if none.
20. **recommendation** · Selector: `Strong yes`, `Yes`, `Maybe`, `No` · Should HR move them to round 2? Base it on technical_score and concerns.

Make **interview_completed** a Boolean too if you want the batch "Funnel Metrics" chart (it uses boolean variables).
