<a href="https://memelab.ru"><img src="https://raw.githubusercontent.com/batalovmv/batalovmv/main/memelab.png" alt="memelab.ru — эфир без плагинов" width="100%"></a>

## Mikhail Batalov

I build **[MemeLab](https://memelab.ru)** — a broadcast rig for live streamers. The site calls itself
*вещательная аппаратная*, a broadcast control room, and that is the whole brief: the streamer adds one
browser source in OBS, and alerts, the chat bot, song requests, TTS and the multichat all arrive through
it. Nothing to install on their machine, nothing to update between streams.

Fourteen backend services, eleven frontends, four shared packages, one monorepo, one
author.

### What the viewer sees

| | |
|---|---|
| **alerts** | Donations, subs, raids and follows drawn on screen. Movement and hold time come from the event class, so a raid does not behave like a follow; `duration = NULL` means "you decide". |
| **chatbot** | A bot living in Twitch, YouTube and VK Video chat. Replies, reacts to channel-point redemptions, and knows which game is on the screen before it opens its mouth. |
| **multichat** | Every platform's chat in one dock — and the dock and the OBS overlay are literally the same renderer, so the preview can't lie about the broadcast. |
| **memes** | Viewers put memes on the stream; the streamer approves or kills them from a deck. |
| **music** | Song requests bought with channel points or a donation. Donations skip the queue. |
| **voice** | TTS for donation read-outs and bot lines, running on a monthly credit budget per service. |

### What the streamer sees

| | |
|---|---|
| **memalerts** | The account itself: login, OAuth tokens for every platform, and the profile every satellite service reads. |
| **statistics** | Viewer CRM — who showed up, how often, what they spent. |
| **notify** | "Stream is live" into Telegram and MAX. |
| **points** | Twitch channel-point miner: browser daemons orchestrated from a separate box. |
| **community** | The Telegram support forum, answered by a grounded assistant instead of a FAQ page. |
| **streamdeck** | Physical buttons and dials. One action catalog, deck tokens, and `/internal/deck/*` on six services. |

### What holds it up

| | |
|---|---|
| **ai-gateway** | One door to every model, with failover and a spend ledger. A service is issued a gateway secret; the provider keys live in exactly one place. |
| **server-core** | Express, health, logging, Redis and Prisma — copied into every service and rebuilt from source inside each image, never shipped as a stale `dist`. |
| **ui** | 69 React components, three self-hosted typefaces with full Cyrillic, one warm-charcoal palette, six motion intents. Animation that fits none of them does not ship. |
| **chrome-extension** | One MV3 extension, six modules. Settings live on each service's own site; the popup is a launcher, not a settings panel. |

### Five decisions I would defend

- **Self-hosted on purpose.** Coolify on my own VPS, Traefik in front, a Docker image per service. There is no GitHub Actions in the deploy path — the runner minutes cost more than the machine does.
- **The platform files bugs against itself.** Every 5xx goes into a journal that outlives the container log by two weeks; three of one signature inside 24 hours opens a report automatically, so a user's "it broke yesterday" is still checkable today.
- **One lockfile per service.** Each image builds from its own copied context, so a single root lockfile would be a promise the build cannot keep. A validator refuses the push when any of them drift.
- **Bot behaviour is measured before it ships.** A chat simulator replays real channel logs against every prompt change. "It feels better now" is not a result.
- **AI-look is a structural defect, not a palette problem.** The design charter has eleven tests, and none of them is about colour. "Looks like it was generated" is never answered by switching the theme.

### Counted in the repo on 6 September 2026

- ~476,000 lines of TypeScript — tests, builds and generated clients excluded
- 1,383 test files · 215 Prisma models · 11 frontends
- 4,148 commits since 29 March 2026, essentially all of them mine

### Elsewhere

[memelab.ru](https://memelab.ru) · [t.me/memelab_ru](https://t.me/memelab_ru) · [batalov94@gmail.com](mailto:batalov94@gmail.com)
