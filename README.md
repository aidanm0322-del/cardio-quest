# Cardio Quest

A recovery companion for patients who just had heart surgery. Recovery tasks become daily quests, and a pixel-art character guides the patient through them.

**3rd place out of 11 teams, HackNCAT 10.0 (November 2026), Medtronic challenge**

**[Try the live demo](https://cardio-quest-two.vercel.app/login)** (choose the patient demo, no password needed)

> This is a hackathon prototype. The patient, hospital and care team are fictional. It is not a medical device and does not give medical advice.

## What it does

- **Daily quests:** medications, check-ins and recovery goals, with XP and rewards
- **AI companion:** answers questions using only the patient's own records and says when to ask the care team
- **Safety rules:** messages that mention things like chest pain are caught by fixed rules before the AI sees them, and the patient is told to call 911
- **Care team views:** separate, password-protected pages for clinicians and caregivers

## How it works

1. The patient sends a message to the companion.
2. The server checks it against the safety rules first (`lib/escalation.ts`).
3. If a rule matches, the app shows an emergency alert and skips the AI.
4. If not, the AI replies using the patient's records (`lib/server/companion.ts`).
5. The chat and progress are saved to Postgres (`lib/server/store.ts`).

## My part

Built by a team of four. I was the only computer science major.

- Connected the Postgres database, which fixed characters and medical information disappearing between pages
- Connected the AI companion
- Deployed the app on Vercel and debugged it
- Added the demo login after the hackathon

We used AI tools throughout: a teammate generated the first version with AI, and I used AI to help with my parts.

## Built with

Next.js, React, TypeScript, Tailwind CSS, Postgres (Neon), Claude, Vercel

## Run it locally

```bash
pnpm install
pnpm dev
```

Then open http://localhost:3000. Without a database it saves to a local file, and without an AI connection the companion uses built-in demo replies.

Optional environment variables:

| Variable | What it does |
| --- | --- |
| `DATABASE_URL` | Saves data to Postgres |
| `CLINICIAN_PASSWORD` | Turns on the clinician view |
| `CAREGIVER_PASSWORD` | Turns on the caregiver view |

## What's next

- Real accounts for each patient
- Alerts that reach an emergency contact
- Safety rules and AI answers reviewed by clinicians
