# Test calls – what to record

Use **made-up applicant details** (the assignment says so) with **your own phone number**.

## How to pass applicant details on a test call
The dashboard "Test Call" button may not send applicant details (the docs don't say). The reliable way:
1. Dashboard → Settings → Verified Phone Numbers → add your number and verify it with the WhatsApp OTP.
2. Create a **batch call** with `test_applicants.csv` (one row at a time), using your own number in the `phone` column.
   - First column = phone number; every other column becomes `{{metadata.<column>}}`.
3. Pick the agent and choose **Send Now**.
4. After the call: Call History → click the call → Recording → **Download recording**.

## The 2 recordings to submit

### Recording 1 – English (row 1: Aman, city / notice period / experience missing)
Play the applicant naturally:
- Confirm the name. Say your college is right, but **correct the graduation year** ("actually 2026"), to show it handles corrections.
- When asked, give the city and say you're a student who can join after graduation.
- Answer the project question with a real-sounding project. Give **one vague answer** first, so the follow-up shows.
- Answer the hash map question; give a half answer on complexity.
- Say "I don't know" to one question, to show it moves on politely.
- Ask "Will I get the job?" or about salary, to show it doesn't promise anything.
- Let it close and end the call.

### Recording 2 – Hindi (row 2: Priya, college missing)
- Answer the greeting in **Hindi** from the very first reply ("हाँ, मैं प्रिया बोल रही हूँ").
- Speak Hindi or Hinglish throughout; keep technical words in English.
- Give the college when asked. Confirm 2 years of experience and a 30-day notice period.
- Answer the project and database index questions in Hindi.
- Let it close and end the call.

Each call: 6–10 minutes, quiet room, good network.

## Extra tests (don't submit; they make the agent better)
| Test | What to do | It should |
|---|---|---|
| Busy | "Abhi busy hoon, baad mein call karo" | Ask for a time, confirm it, end. callback_time filled |
| Wrong number | "Koi Aman nahi hai yahan" | Apologise, share nothing, end |
| Not interested | "I already joined another company" | Ask the reason once, thank, end |
| Empty name | Row 3 (only college) | Never say "null" or a blank; ask "who am I speaking with" |
| Language switch | Start in English, switch to Hindi halfway | Switch with you |
| Silence | Stay silent 10 s | Check you're there, then end after 2 tries |
| Barge-in | Interrupt it mid-sentence | Stop and listen |

After each call, open Call History and check that every post-call variable is filled correctly. Fix the prompt, then call again. **Listen to each recording before you submit it.**

## Quality checklist before submitting
- [ ] One question per turn, never two
- [ ] Follow-ups refer to what you actually said
- [ ] Never says "null", "blank" or an empty detail
- [ ] No promise of a job or result; closing says "notified if selected for the second round"
- [ ] Hindi call stays in Hindi; English call stays in English
- [ ] The call ends by itself after the closing line
- [ ] Post-call data is enough to shortlist without listening
