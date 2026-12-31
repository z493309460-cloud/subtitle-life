# Subtitle Life — 把日常生活变成字幕

> I learned to read from TV subtitles as a child. Subtitle Life turns daily life itself into subtitles, so language learning happens naturally, every day.

AWS Amplify Your Ideas Hackathon entry · Category: **Daily Life Enhancement** (`#daily-life-enhancement`)

**▶ Try it live: https://subtitle-life.amplify.app/** · Demo video: https://youtu.be/u21bdC3OJ50

![Subtitle Life preview](docs/preview.svg)

No microphone handy? Open the live app and press **Demo mode** — it plays a few sample lines once and stops, or paste any sentence to see bilingual subtitles.

## What it does

- **Live bilingual subtitles** — speak into the mic and big, TV-style subtitles appear sentence by sentence (source + translation), using the browser Web Speech API.
- **Chinese / English / Japanese / Korean** — switch source and subtitle languages freely.
- **Click any word in either line** — instant definition lookup (Dictionary API for English, translation fallback otherwise); Chinese/Japanese are segmented into words, not single characters.
- **Review flashcards** — save words with their example sentence; flip cards and mark "know / don't know" (persisted in `localStorage`).
- **Demo mode + paste-text mode** — no microphone needed: judges can run the built-in demo lines or paste any sentence to generate subtitles.
- **Subtitle history** — everything said stays in a scrollable history panel.
- **Mobile-friendly** — on phones the word lookup opens as a bottom drawer (tap outside or ✕ to close), and long words wrap inside flashcards instead of overflowing.

## Run locally

No build step, no dependencies. Any static server works:

```bash
python3 -m http.server 8000
# open http://localhost:8000 in Chrome (best Web Speech API support)
```

Note: microphone access requires `localhost` or HTTPS.

## Tech

- Single-file static web app (`index.html`, vanilla JS/CSS) — zero backend, zero build.
- Speech recognition: Web Speech API (`SpeechRecognition`).
- Translation: free MyMemory API, with a small built-in word list as an offline fallback.

- Word definitions: free Dictionary API (dictionaryapi.dev).
- Persistence: `localStorage` for flashcards.

## Privacy

Speech recognition runs through your browser's Web Speech API (in Chrome, audio may be processed by Google's speech service). Subtitle text is sent to the MyMemory translation API, and English word lookups go to dictionaryapi.dev. Flashcards and history stay in your browser's `localStorage` — there is no account and no backend collecting your data.

## Deploy on AWS Amplify (free tier)

1. Push this folder to a public GitHub repository.
2. In the AWS Amplify console, create a new app from the GitHub repo (no build settings needed — it is a static site; set the app root to this folder if the repo root differs).
3. Amplify serves it over HTTPS on a public URL — microphone works there.
4. Running cost on the Amplify free tier: **$0** for hackathon-scale traffic.

Built with the AWS Agent Toolkit Amplify skill (proof of use to be attached in the Builder Center submission).

## Roadmap

- Scene modes (daily chat / drama shadowing / read-aloud practice) with adjustable subtitle timing.
- Spaced-repetition scheduling for flashcards.
- Optional Amazon Translate / Transcribe backend for higher-quality translation and recognition.
