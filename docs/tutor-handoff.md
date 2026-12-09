# AI tutor for Lingostep: handoff note

Paste this note and `docs/lingostep-ai-tutor-demo.html` into the other session.

## What the demo is
`lingostep-ai-tutor-demo.html` is a single-file clickable demo (a throwaway spike, not production code):
- A mock Italian A1 worksheet ("essere") with 3 exercises and instant fixed feedback.
- A tutor panel with two tabs:
  - **Ask the tutor**: knows the current exercise and the student's last answer, explains why in under 70 words.
  - **Café practice**: role-play with "Marco", a barista in Parma. He speaks simple Italian with English in brackets and adds a "Correction:" line when the student makes a mistake.
- "Listen" buttons read Italian aloud.

## Important: the demo's AI only works inside claude.ai
It uses claude.ai's built-in `sample` and `tts` features. Opened as a normal file or on Netlify, it runs in "preview mode" (no live AI). To make it work on the real site:

1. **Add a server function** (the site is on Netlify, so a Netlify Function) that holds the AI API key. Never put the key in the web page.
2. **Replace the `sample` call** in `send()` with a `fetch()` to that function. Send `{ mode, history, exercise, userText }`, return `{ text }`. The prompts `TUTOR` and `CAFE` in the file move to the server.
3. **Add limits** so one person cannot drain the budget: a daily message cap per visitor, a short max reply length, and only paid workbooks get the tutor (or a monthly "Tutor" add-on).
4. **Read-aloud:** replace `tts` with the browser's `speechSynthesis` (voice `it-IT`), which Lingostep already uses for its sentences.
5. **Privacy:** show a short notice that chats are sent to an AI provider, store nothing, and ask students not to type personal details.

## Decisions still open (the owner has not answered)
- Who pays for the tutor: included free in each paid workbook with a daily limit, or a separate monthly subscription.
- Where the real worksheet files are. They are not in this repository yet, only the README.

## Guardrails to keep
- Tutor stays on the worksheet's topic, replies are short, plain text, and explain the "why".
- The tutor says it is an AI tutor.
- No claim of legal, tax or medical advice.
