# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| 📋 | [Testing](#testing) | 🔴 High | ? | 0/3 |
| 📋 | [Documentation](#documentation) | — | ? | 0/2 |
| 🔨 | [Public release checklist](#public-release-checklist) | — | ? | 7/11 |
| 💭 | [Ideas](#-ideas) | — | ? | — |
| ✅ | [Shipped](#-shipped) | — | Phases 1–4 | 26/26 |

<sub>✅ Done · 🔨 In progress · 📋 Planned · 💭 Idea · 🚫 Not planned · Last updated: 2026-12-02</sub>

Design and history live in [BUILD_PLAN.md](BUILD_PLAN.md) and [PHASE4_GAME_SYNC.md](PHASE4_GAME_SYNC.md). This repo syncs to the public heroes-wizards-online repo with artwork stripped, so this file appears there too.

---

## 🔨 In progress

### Public release checklist
<sub>— · ? · from [PRE_PUBLIC_CHECKLIST.md](PRE_PUBLIC_CHECKLIST.md)</sub>

- [x] `package.json` no longer marked `"private"`
- [x] `DOCUMENTATION_UPDATE_SUMMARY.md` removed
- [x] "--- do I need this?" removed from `public/images/README.md`
- [x] Root `cards/` folder dealt with
- [x] `.env.local` not tracked
- [x] LICENSE file
- [x] Public repository live (heroes-wizards-online, synced from here with artwork stripped)
- [ ] Double-check git history for secrets
- [ ] Review README.md for accuracy
- [ ] Add CONTRIBUTING.md (optional)
- [ ] Test-clone the public repo and verify the setup instructions work

## 📋 Planned

### Testing
<sub>🔴 High · ? · BUILD_PLAN.md lists it as the first next priority</sub>

- [ ] Fix the Jest dependencies (`npm test` fails with module errors)
- [ ] Expand test coverage for edge cases, wizard abilities and win conditions
- [ ] Add multiplayer sync tests

### Documentation
<sub>— · ?</sub>

- [ ] README instructions for online play
- [ ] Troubleshooting guide

## 💭 Ideas

- Game statistics
- Spectator mode
- Chat
- Mobile responsive improvements
- Animations and sound effects
- Server-side validation of actions, so a cheating host can't alter state (the host is trusted today, fine for friendly games)
- Persist game state (a `games` table) so a refresh doesn't send players back to the lobby
- CI on pull requests: tests, linter, build verification, deploy previews
- Consider UI component tests

## ✅ Shipped

<details>
<summary>Show completed work</summary>

**December 2026**
- [x] Cover image in the README

**October 2026**
- [x] Supabase replaced with a Cloudflare Worker + Durable Object realtime backend (`realtime/`, `REALTIME_SETUP.md`)

**July 2026**
- [x] Footer fix

**March 2026**
- [x] Heartbeat cron

**February 2026** · Phase 4 multiplayer, public release
- [x] **4.1** Lobby UI: Create Lobby / Join Game with a shareable code and invite link
- [x] **4.2** Backend: lobby tables, lobby operations, realtime player list
- [x] **4.3** Sync: host-authoritative game channel, actions from clients, state broadcast from the host
- [x] **4.4** Player management: each client sees only its own hand; leave, disconnect and reconnect; host migration; session persistence
- [x] **4.5** Polish: status notifications, lobby cleanup cron, reconnection flow, local vs online mode selection
- [x] Play and draw declaration modals; Fortune Reading and Hunting Expedition modals; Event Pile view; disconnect grace period
- [x] Target selector as an overlay; no-effect event notification explains why
- [x] Docs and config prepared for public release; private-to-public sync workflow with artwork stripped

**January–February 2026** · Phases 1–3
- [x] **1.1** Card data for all 72 cards with image paths
- [x] **1.2** State types: `GameState`, `Player`, `Party`
- [x] **1.3** Setup: shuffle, deal 3, first player
- [x] **1.4** Validation: `getLegalActions`, `canPlayQuest` (with Spellcaster)
- [x] **1.5** Actions: draw, play, dump, pass, summon from the event pile, player left / reconnected
- [x] **1.6** Event resolvers: Archery, Feast, Fortune, Hunting, Royal, Spell of Summoning, Tavern, Eagles, Unguarded, Wizard Tower
- [x] **1.7** Wizard rules: Healer, Spellcaster, Stargazer, Summoner
- [x] **1.8** Engine tests: setup, validation, actions, events (currently broken, see Testing)
- [x] **2.1** Next.js app: Start, Game and Win screens
- [x] **2.2** Card, Hand, Party, Deck, EventPile; card zoom
- [x] **2.3** Action bar and turn flow with hints
- [x] **2.4** Event UI: target selector, Hunting Expedition select and confirm
- [x] **2.5** Win screen with confetti, new game, Fortune Reading modal
- [x] **3.x** Polish: wizard and event edge cases, table rotation, leave-game modal, target hints, Play with No Effect, card images, typography, style guide, background, footer

</details>
