# QA record — reveries-2 Phase 0 foundations
Timestamp: 2026-12-24 23:51 EST (2026-12-25T04:51Z)
Static checks only (host-side, not phone testing; Jack says when it works):
- node --check agentic-foundations.js — syntax parsed.
- node harness.js — 13 static harness checks ran: router none/news/memory,
  validator accept/reject, parser native/fenced/abstain/malformed, ledger
  append+export, triad guard, TODO-JACK slots. One harness failure found and
  fixed during this run (unbalanced JSON now malformed, not abstain).
Deferred: wiring into ocean.html (public v10.298), settings toggles UI, live capability probe,
recorded E4B/26B malformed-call replay (50), Phase 1 tools. No build packaged.

## Phase 1 wiring into HTML copy — 2026-12-24 23:55 EST
Branch only: `part-two/ocean.html` = copy of public v10.298 ocean.html
(~/workspace/ocean-app/assets/ocean.html) with agentic-foundations.js inlined +
guarded executor (try/catch; breakage cannot kill chat) + settings checkbox
toggles (master + 9 tools, no sliders) injected into #tab-settings.
Prompt slots remain TODO-JACK. Ledger persisted localStorage
`reveries2.agentic.ledger.v1`; settings `reveries2.agentic.settings.v1`.
Main ocean.html untouched.

Executed headless (playwright-core, chromium headless_shell, file://, 420x900) —
not phone testing; Jack says when it works:
- Original AND wired: title Reveries; #chatInput TEXTAREA visible, typed text
  read back; #sendBtn visible (not clicked — would call model/network);
  ⭐ scoreBtn visible+clicked; 📌 Pinned button present but not visible (no
  per-message star/pin without messages); Settings nav [data-tab=settings]
  clicked, #tab-settings display block; ✦ New chat visible+clicked.
- Pageerrors: none in either. Console errors identical in both: 1x
  ERR_TUNNEL_CONNECTION_FAILED + 6x ERR_CONNECTION_REFUSED (resource loads in
  headless file:// context, pre-existing in original, not added by wiring).
- Wired only: 9 tool toggles + master in Settings, 0 range sliders in agentic
  box; dice toggle off -> execute refused "tool disabled", on -> enabled.
- Agentic stubbed-model turns (route -> parseCall fenced JSON -> validate ->
  execute -> ledger): calc 2+3*4=14, time_now ISO returned, dice d20 rolled,
  memory_search found seeded localStorage marker (read-only localStorage+chat
  DOM scan), news_headlines returned empty with honest note (no cached
  S.news.items headless; live fetch deferred).
- Direct execute: memory_pin_propose/spark_create/thought_create/
  correction_propose returned ledger-backed proposals only — real pin/spark/
  thought stores NOT written (shapes not verified safe).
- Malformed fenced call -> kind malformed, not executed. Plain text -> abstain,
  not executed. calc "1;alert(1)" -> refused (safe parser, no eval).
- Ledger: 9 entries appended and persisted to localStorage, export text read.
Deferred: real-store writes for pin/spark/thought/correction, live news fetch,
wiring into actual chat/model loop, prompt wording (TODO-JACK), phone test.
