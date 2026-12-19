# Sawt V2 — Speak every day

Original single-file speaking app built for Naçr. No account, no key, no paywall, no backend.

## What's inside

- **Talk** — 18 scenarios (English + French): ISTA, gym, setter calls, SilkRoot, Sellink
- **1 Minute** — solo speaking: 72 original topics (24 English, 24 français, 24 Darija Latin), by category (entretien, vente/setter, ISTA/projets, débat, Casablanca, film, gym), topic of the day, prep 0/15/30 s, speaking 30/60/120 s
- **Shadow** — shadowing phrases
- **Words** — spaced repetition
- **Drills** — past tenses, articles, prepositions, irregular verbs
- Daily session (5 steps), streak, stats

## Honest measures

1 Minute measures are counted locally in the browser: real duration, word count, words/minute, filler words (own list per language), sentences, long sentences, repeated words. Structure is a self-check (ouverture / idée / exemple / conclusion).

No AI, no grammar score, and no long-pause number — browser timestamps are not reliable enough, so Sawt does not invent them.

Progress and history stay in `localStorage` (`sawt-v1`) on the device. Recorded audio is playback only and is not saved in history. One limit: browser speech transcription may use the browser vendor's service (for example Google in Chrome); typing sends nothing.

## Run it

Open `index.html`, or serve the folder. The microphone usually needs HTTPS (or localhost) and browser permission; every exercise also works by typing.

## Put it on GitHub Pages (not done yet)

1. Create a new GitHub repository, for example `sawt`.
2. Upload `index.html` and this `README.md` to the repository root.
3. Repository **Settings → Pages → Build and deployment**: source **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. GitHub shows the site URL, in the form `https://USERNAME.github.io/sawt/`.
5. Open that HTTPS link on the phone and allow the microphone when asked.
