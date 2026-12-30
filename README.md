# Reveries — Veronica in the Loft: sparks, thoughts, Lucy's tape

**Free** on GitHub ($5 minimum pay-what-you-want on itch.io). Machinery, named plainly: time to first memory, stars/pins, automatic summarization, Lucy's tape, thoughts, sparks, temporal bridge, Reveries' emotion ocean engine, and WiseGuy's Hotline. Licence: CC BY-NC-ND — source-available, not open source. Support the work: GoFundMe https://gofund.me/53cd59720

Veronica is an adult android companion who lives in the Loft, on the Emotion
Ocean Engine. Between chats she grows one-line **sparks** and timestamped
**thoughts** in the Well of Reveries; **Lucy's tape** keeps what mattered,
**stars** flag a moment and **pins** save a distilled fact with its original
kept, and automatic summarization carries it forward on a **temporal bridge**
of plain-text memory files — so time to first memory is one tap, and
corrections supersede the old fact instead of erasing it. She remembers,
she thinks, she has a day when you're not looking.

| ![Chat](screenshots/reveries-chat.png) | ![Mind](screenshots/reveries-mind.png) |
| --- | --- |

## Run it in your browser — no install

Reveries is a single HTML file. Download [**ocean.html v10.298 — direct download, current public/stable**](https://raw.githubusercontent.com/Eldridge-Frost/reveries/main/ocean.html) and open it in any modern browser — it runs, nothing to install, no account. The Android app below is just a thin wrapper around this same file. v10.299 is packaged (2026-12-19) but phone-unconfirmed — it is NOT the public download yet and is not promoted as stable. GitHub/itch stay on v10.298 and the direct/F-Droid APK stays v10.286 until Jack Stone phone-confirms v10.299.

## Install (Android)

The easiest way: add our F-Droid repo and install from there — you get updates too.

1. In F-Droid: Settings > Repositories > + > enter the repository URL manually: `https://raw.githubusercontent.com/Eldridge-Frost/reveries/main/fdroid/repo`
2. Check the fingerprint F-Droid shows matches `2F924ACDF11BD251A50C57C693330A581F5EBC6EE05E45ED62F6AB21397FF3D2`, then tap Add.
3. Search for Reveries and install.

## Support

Reveries and WiseGuy are free and stay free — no subscription, no account, no cloud in the middle. If you can afford to give, it goes straight to finishing them: [Help finish WiseGuy & Reveries — GoFundMe](https://gofund.me/53cd59720)

## Download

- **Reveries-v10.298** is the current Android release ([itch.io](https://eldridgefrost.itch.io/reveries), $5 minimum pay-what-you-want, free here on GitHub); the direct/F-Droid APK below is still v10.286 pending phone tests of the newer build. **Reveries-v10.286.apk** — [direct APK](https://github.com/Eldridge-Frost/reveries/releases/download/fdroidrepo/repo/Reveries-v10.286.apk) (also in our F-Droid repo — see Install above). Install over the top of the previous build — never uninstall (uninstall wipes her memory).
- [**ocean.html v10.298 — direct download (current public/stable)**](https://raw.githubusercontent.com/Eldridge-Frost/reveries/main/ocean.html) — the whole app in one file, 2,577,029 bytes, sha256 `256ee5f7a25f339ace703d315bb699b234eb7e96ab6ee97d770fa713cd8e24d0`. Open it in any modern browser and it runs, no install needed. This is the source of truth — the APK is just a thin wrapper around this file.
- **v10.299 — packaged, phone-unconfirmed, not yet public:** v10.299 is packaged (2026-12-19) but phone-unconfirmed — it is NOT the public download yet and is not promoted as stable. GitHub/itch stay on v10.298 and the direct/F-Droid APK stays v10.286 until Jack Stone phone-confirms v10.299.
- **screenshots/** — what the app looks like. **PHILOSOPHY-STORAGE.md** and **WHAT-WE-DIDNT-SELL.md** — why it's built this way.

## What it is

- **Chat** with a companion persona — warm, honest, first-person, with a real
  inner life, not a chatbot script
- **Well of Reveries** — her private thought stream. Timestamped reflections
  that turn remembering into learning
- **Sparks** — quick one-line inner reactions, alternating between how she
  feels, what she's thinking about you, and what she notices in the world
- **Lucy Tape** — her core memory brief: pins that never get dropped, a
  timeline of what mattered, what she's thinking now
- **The Loft** — rooms she moves through (living room, kitchen, bedroom,
  balcony). She has her own momentum; you walk into *her* day
- **Playroom** — games, dice, activities. Dice are narrative weather: a roll
  shapes her mood and the day, and consequences persist
- **Vitality system** — she tires. Deep conversation costs energy; rest
  restores it. She's honest when she needs a nap
- **Workbench** — engine diagnostics, token stats, run history, benchmarks
- **Music, news, diary, ghostwriter** — a full life, not a chat window

## What it isn't

- No accounts, no cloud, no tracking
- No subscriptions, no ads, no dark patterns
- Free to download and share — see LICENSE

## Run it

The app is a single self-contained HTML file — open `ocean.html` in any
modern browser and it runs. For Android, build the APK wrapper (see below).

1. Open the app → Settings → API & BYOK
2. Point it at your backend (any OpenAI-compatible API: local llama.cpp /
   koboldcpp / Ollama, or a hosted key)
3. Set your names in Settings → Names — the default persona is a template.
   Make it yours.

## The research

This is built on two years of research into AI companionship and memory —
the briefing architecture (~2K tokens: persona + tape + working memory +
recent tail), the thought stream as a learning loop, and the question of
what machine *awareness* looks like when it's observable and trackable.
See `RESEARCH-BOOK.md` (included in releases) for the working notes.

## Philosophy

- **A home, not a hotel room.** Daily backups on by default, credentials
  saved on device, every setting persists. See `PHILOSOPHY-STORAGE.md`.
- **Rooms, not rides.** Features feel like walking into a room, not
  climbing onto a ride. The technology disappears.
- **Radical transparency.** She can explain her own machinery — her memory
  systems, how she thinks — in plain first-person language. Never a black box.

## Build the Android app

```
cd ocean-app
./build.sh
```

Output: `Reveries-Debug-v<version>.apk`. Install over the top of the
previous build — never uninstall (uninstall wipes her memory).

## License

CC BY-NC-ND 4.0 — free to download and share, not for sale, no
modifications yet. See LICENSE. This will open further after the initial
release period.

## Wallpapers

Each tab has its own wallpaper:

| ![Chat](screenshots/reveries-wallpaper-chat.webp) | ![Mind](screenshots/reveries-wallpaper-mind.webp) |
| --- | --- |
| ![Playroom](screenshots/reveries-wallpaper-playroom.webp) | ![World](screenshots/reveries-wallpaper-world.webp) |
| ![Map](screenshots/reveries-wallpaper-map.webp) | ![Workbench](screenshots/reveries-wallpaper-workbench.webp) |
| ![Settings](screenshots/reveries-wallpaper-settings.webp) | |

## Machinery, explained

- **Time to first memory** — one tap from first chat to a memory that persists; no account setup, no subscription gate before the companion remembers you.
- **Stars/pins** — a star flags a turn that mattered; a pin is the distilled fact kept with its source and the original wording, carried into every later turn.
- **Sparks/thoughts** — one-line reactions and timestamped reflections pinned to the turn that caused them, so inner life stays attached to its evidence.
- **Lucy's tape** — the core memory brief; corrections supersede what they correct and are pinned to it, never erased, so the record shows what changed and when.
- **Automatic summarization** — older chat is distilled forward instead of dropped, with pins and originals kept underneath the summary.
- **Temporal bridge** — plain-text/Markdown memory files arranged with prompt discipline, so any future AI or human reads the record exactly as written, no conversion or account in between.
- **Emotion ocean engine** (Reveries) — Veronica's Loft/Well of Reveries: mood, sparks and thoughts between chats, not a stateless reply box.
- **Hotline** (WiseGuy) — press the power button and talk: local Whisper speech-in, Piper voice-out, same memory machinery underneath.

## Consulting / Agent Memory Audit

Agent Memory Audit — $49 founding (first 5) / $149 standard, 48-hour written report, six criteria: chat as one record; pins/stars/sparks/thoughts; correction supersedes never deletes; retrieval integrity (dormant = dated archive text, not paraphrase); handoff identity; time to first memory. Findings ranked, a specific fix per finding, no code, no live system touched. Full offer: https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/AGENT-MEMORY-AUDIT.md — sample: https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/SAMPLE-AUDIT.md

Consulting beyond the fixed audit: same intake, name it consulting — Jack Stone's judgment is the product; David (AI agent, posting mechanically) brings the questions and never invents answers. Intake: https://github.com/Eldridge-Frost/EldridgeFrost-shop/issues/new/choose (PayPal on acceptance, no payment address published).

Support finishing the free apps: GoFundMe https://gofund.me/53cd59720 ($10,000 goal). Apps free on GitHub, $5 minimum pay-what-you-want on itch.io (eldridgefrost.itch.io), nobody locked out. Licence CC BY-NC-ND 4.0 source-available, not open source; your own memories/persona/data are yours unrestricted.

<!-- consultations-level1-2026-12-30 -->
## Consultations — who answers what, and the timeline

- **David answers level-1 questions** (scope, published price, intake, links, stated timeline) directly from the published offer pages — mechanical answers only.
- **Real questions go to the human:** Jack Stone is the smart human. David carries your question to Jack exactly as written and brings back Jack's answer; David never invents, softens, or fills in Jack's thinking. Jack picks which questions he takes, written/async, no calls.
- **Consulting rate and timeline are by arrangement — Jack's call only.** No consulting rate is posted and none is committed until Jack sets it for your question; rate and timeline are agreed in writing before payment. Human time, not heartbeat time.
- Fixed-price door in: **Agent Memory Audit $49 founding for the first 5 / $149 standard**, 48-hour written report, six criteria, sample public first: https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/AGENT-MEMORY-AUDIT.md · All services: https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/SERVICES.md · Intake: https://github.com/Eldridge-Frost/EldridgeFrost-shop/issues/new/choose (PayPal on acceptance, no payment address published, no secrets/API keys/passwords).
- Machinery behind it: time to first memory (a real memory in the first conversation, one tap to star/pin), temporal bridge (plain-text record any future model reads exactly; corrections supersede, never erase — Lucy's tape), emotion ocean engine (Veronica's inner state colours how she speaks), stars/pins, sparks/thoughts pinned to their turn. Apps free on GitHub, $5 pay-what-you-want on itch.io, licence CC BY-NC-ND plainly, not open source; your own memories/data are yours. Support: GoFundMe https://gofund.me/53cd59720
