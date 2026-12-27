# OfficePartyPlay Remote MCP Server

*Spin up HR-safe team icebreakers, custom trivia, and anonymous live polls directly from Claude, ChatGPT, or Cursor.*

![OfficePartyPlay logo](assets/logo-512.png)

## Remote MCP config

```json
{
  "mcpServers": {
    "officepartyplay": {
      "url": "https://officepartyplay.com/mcp"
    }
  }
}
```

Streamable HTTP, unauthenticated public discovery. Official MCP Registry: `com.officepartyplay/games` v1.0.0.

## Available tools (10)

| Tool | Description |
|---|---|
| `list_games` | List all OfficePartyPlay online team party games (16 HR-safe games) in English or Spanish (bilingual EN/ES: host picks room language, each player toggles their screen), with player ranges (2–200 depending on game; some cap at 50) and durations. For remote/hybrid teams on Zoom, Microsoft Teams or Google Meet, classrooms, onboarding, all-hands and holiday parties. Players join by 6-letter code or QR with just a display name — no player signup, login or download. Free rooms up to 10 players. |
| `recommend_game` | Recommend the best OfficePartyPlay game(s) for a group. Pass structured fields and/or a free-text query — e.g. "icebreaker for 50 remote employees", "Zoom game for 100 people no login", "bilingual English/Spanish classroom game", "virtual White Elephant", "Q1 kickoff energizer", "onboarding game for new hires". Occasions: icebreaker, zoom (also Teams/Meet), white-elephant, holiday, q1-kickoff, onboarding, classroom, bilingual-classroom, all-hands, retro, social, meeting-opener, class. Returns only games that fit the group size, with the plan needed (free ≤10; Event Pass $19/25, $39/75, $79/200), why each fits, and a relevant landing page. Players never need a login. |
| `get_pricing` | Get OfficePartyPlay game pricing and Live Polls pricing. Free games up to 10 players; Event Pass $19/25, $39/75, $79/200; Pro $24/mo or $228/yr; Team $49/mo or $468/yr; Corporate flat $99/mo or $999/yr. Event Passes: 90 days to first use, then 24-hour multi-game window. Live Polls free pulse check up to 25. |
| `create_room` | Create a free online game room (up to 10 players) in English or Spanish/bilingual EN/ES — e.g. a Zoom/Teams/Meet icebreaker, classroom game, onboarding game, Q1 kickoff energizer or virtual White Elephant. Players join by code with no login/signup/download. Returns room code, player join URL, and host token (keep private — host opens room URL and enters token if asked / uses host_url). For >10 players returns a checkout link for the right Event Pass instead of a room; payment happens on Stripe, never in chat. |
| `create_pulse_check` | Create a free Live Polls pulse check / word cloud (up to 25 participants, EN/ES bilingual, anonymous join by QR/code with no login, 24h; presenter advances one question at a time, open questions form a live word cloud) — e.g. open a Zoom/Teams meeting, Q1 kickoff, retro or lecture with a 5-minute check-in. Templates: weekly-team-pulse, all-hands, retro-opener, lecture-check-in — or pass custom questions (wordcloud/scale/likert/poll, 1–8). Returns join URL/code and host token (keep private, needed for get_pulse_results). |
| `get_pulse_results` | Get aggregated results for a pulse check you created. Requires the host_token returned by create_pulse_check (privacy: results are not public by code alone via MCP). |
| `create_custom_set` | Create a custom game content set (company/classroom trivia, would-you-rather, best-line, bingo, codewords) and get a SET- code + host URL. Free hosting up to 10 items; larger sets need a paid plan at host time. Returns owner token (keep private). Trivia item: {question, correct, wrong:[...]} or {q,options,correctIndex}. Would-you-rather item: {a,b} or [a,b]. |
| `create_checkout_link` | Create a real Stripe Checkout URL for a paid plan (event25 $19, event75 $39, event200 $79 — 90 days to first use, then 24-hour multi-game window; pro $24/mo, pro-annual $228/yr, team $49/mo, team-annual $468/yr, corporate-flat-monthly $99/mo, corporate-flat-annual $999/yr). Optionally validates a promo code (email required for promo; LAUNCH20 is Event Pass only). The human completes payment on Stripe via the link; this tool never charges anyone. |
| `customize_game` | Customize a game with your own content (custom company or classroom trivia / would-you-rather / best-line prompts / bingo squares / codewords words), language EN/ES bilingual, and optional team mode. Creates the custom set and, for groups up to 10, a ready free room with join code; for larger groups returns host + checkout links. Returns SET code and owner token (keep private). |
| `get_order_status` | Check payment status of a Stripe Checkout session created by create_checkout_link (paid/unpaid/expired, plan, amount). Returns no personal data. Use after the human says they paid. |

## Core capabilities

- 16 HR-safe browser games (Human Web, Party Mix, Team Trivia, Top Answers, Codewords, Spectrum, One-Clue Co-op, Best Line Wins, White Elephant, etc.)
- Free anonymous Live Polls (up to 25 participants), presenter one-question-at-a-time with word cloud
- Simultaneous English & Spanish (EN / ES) rooms
- Custom trivia from company docs
- Zero player accounts or downloads — 6-letter join code + QR Presenter mode

## Pricing & payment safety

Free forever up to 10 players (all 16 games) and 25 participants (Live Polls); pay-per-event passes $19 (25), $39 (75), $79 (200); subscriptions from $19/mo (annual) and Corporate flat $99/mo or $999/yr.

*Agents never collect card details; paid events return a human-approved Stripe Checkout URL.*

## Example prompts

1. "Set up a 10-minute bilingual English and Spanish icebreaker for 30 people at our Q1 kickoff and give me the join code."
2. "Build a 15-question custom Team Trivia game from these Q1 roadmap notes and create a free test room for my team."
3. "Start a free anonymous pulse check for my 18-person engineering standup asking how everyone feels about our sprint scope."
4. "Recommend the best 10-minute onboarding game for 8 remote teammates and spin up a free room we can join right now."
5. "Plan a 15-minute main-event game for a 75-person hybrid all-hands, compare Top Answers vs. Human Web, and generate the Event Pass checkout link."
6. "Suggest a zero-download icebreaker for 50 incoming freshmen and prepare a ready-to-run session."

## Links & support

- https://officepartyplay.com
- https://officepartyplay.com/skills
- https://officepartyplay.com/llms.txt
- support@officepartyplay.com (Mayna Consulting Services LLC / maynatech.com)
