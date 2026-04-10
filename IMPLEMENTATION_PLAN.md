# Implementation Plan - Tactical PvP Card Game

> **Project:** Turn-based tactical PvP card game with heroes, equipment, and card-based abilities  
> **Tech Stack:** React + TypeScript / Node.js + Express / Socket.io / PostgreSQL  
> **Last Updated:** 2026-04-10  
> **Repo:** https://github.com/olimdzhon/lesson2-group2

---

## How to Use This Document

This document is the **single source of truth** for AI agents starting a new session.

### At the start of every session:
1. Read this file to understand current progress
2. Find the next `pending` task with all dependencies met
3. Update task status (`pending` → `in_progress` → `done`)
4. After completing a task, update this file and commit
5. If blocked, note the blocker and pick another task

### Task Status Legend
| Status | Meaning |
|--------|---------|
| `pending` | Not started, dependencies may be unmet |
| `ready` | Dependencies met, ready to start |
| `in_progress` | Currently being worked on |
| `done` | Completed and verified |
| `blocked` | Waiting on a decision or external factor |

---

## Current Progress Summary

| Phase | Total Tasks | Done | In Progress | Pending | Progress |
|-------|-------------|------|-------------|---------|----------|
| Phase 0: Project Setup | 5 | 1 | 0 | 4 | 20% |
| Phase 1: Shared Types & Game Core | 6 | 0 | 0 | 6 | 0% |
| Phase 2: Backend Foundation | 8 | 0 | 0 | 8 | 0% |
| Phase 3: Frontend Foundation | 7 | 0 | 0 | 7 | 0% |
| Phase 4: Game Data Systems | 6 | 0 | 0 | 6 | 0% |
| Phase 5: Battle Engine | 10 | 0 | 0 | 10 | 0% |
| Phase 6: Battle UI | 7 | 0 | 0 | 7 | 0% |
| Phase 7: Multiplayer | 7 | 0 | 0 | 7 | 0% |
| Phase 8: Progression & Economy | 8 | 0 | 0 | 8 | 0% |
| Phase 9: Polish & Testing | 6 | 0 | 0 | 6 | 0% |
| **TOTAL** | **70** | **1** | **0** | **69** | **1.4%** |

---

## AI Agent Skills Required

### Skill Matrix

| Skill ID | Skill Name | Description | Used In Phases |
|----------|-----------|-------------|----------------|
| `backend-dev` | Backend Development | Node.js, Express, REST API design | 2, 4, 5, 7, 8 |
| `db-engineer` | Database Engineering | PostgreSQL schema, migrations, queries | 1, 2, 4, 7 |
| `frontend-dev` | Frontend Development | React, TypeScript, state management | 3, 6, 7, 9 |
| `game-dev` | Game Development | Game engines, rendering, game logic | 1, 5, 6 |
| `network-dev` | Network Programming | WebSocket, Socket.io, real-time sync | 5, 7 |
| `ui-ux-dev` | UI/UX Development | Component design, responsive layouts | 3, 6, 8, 9 |
| `pixel-artist` | Pixel Art Design | 2D sprite creation, animation frames | 9 |
| `qa-tester` | QA & Testing | Unit tests, integration tests, E2E | All phases |
| `devops` | DevOps & Deployment | CI/CD, hosting, environment config | 0, 9 |
| `technical-writer` | Technical Writing | Documentation, API docs | All phases |

### Recommended Agent Count by Phase

| Phase | Agents | Parallel Tasks | Skills Needed |
|-------|--------|----------------|---------------|
| Phase 0 | 2 | 2 | `devops`, `backend-dev` |
| Phase 1 | 3 | 3 | `game-dev`, `backend-dev`, `qa-tester` |
| Phase 2 | 4 | 3 | `backend-dev`, `db-engineer`, `qa-tester` |
| Phase 3 | 3 | 2 | `frontend-dev`, `ui-ux-dev` |
| Phase 4 | 4 | 3 | `backend-dev`, `db-engineer`, `frontend-dev`, `qa-tester` |
| Phase 5 | 4 | 3 | `game-dev`, `network-dev`, `backend-dev`, `qa-tester` |
| Phase 6 | 3 | 2 | `frontend-dev`, `game-dev`, `ui-ux-dev` |
| Phase 7 | 4 | 3 | `network-dev`, `backend-dev`, `frontend-dev`, `qa-tester` |
| Phase 8 | 3 | 2 | `backend-dev`, `frontend-dev`, `ui-ux-dev` |
| Phase 9 | 3 | 2 | `pixel-artist`, `qa-tester`, `devops` |

**Minimum concurrent agents:** 2  
**Optimal concurrent agents:** 3-4  
**Maximum useful parallelism:** 4 agents

---

## Key Decisions Needed (blocking tasks marked with 🔴)

| # | Decision | Options | Impact | Status |
|---|----------|---------|--------|--------|
| 1 | State Management | Redux / Zustand / Context API | Phase 3, 6 | 🔴 Undecided |
| 2 | Rendering Library | PixiJS / Phaser / Raw Canvas | Phase 5, 6 | 🔴 Undecided |
| 3 | Map Generation | Perlin noise / BSP / Custom | Phase 5 | 🔴 Undecided |
| 4 | Pixel Art Resolution | 16x16 / 32x32 / 64x64 | Phase 9 | 🔴 Undecided |
| 5 | Deployment Target | AWS / Vercel+Railway / Self-hosted | Phase 0, 9 | 🔴 Undecided |
| 6 | Monorepo Tool | pnpm workspaces / npm workspaces / Turborepo | Phase 0 | 🔴 Undecided |
| 7 | Card Art Style | Pixel art / Vector art / Minimalist | Phase 9 | 🔴 Undecided |

> **Note:** Decisions can be made incrementally. Default choices are recommended below to avoid blocking.

### Recommended Defaults (use if undecided)
1. **Zustand** (simpler than Redux, better than Context for game state)
2. **PixiJS** (good 2D performance, TypeScript support)
3. **Custom algorithm** with seeded random (reproducible maps)
4. **32x32** pixel art (balance of detail and performance)
5. **Vercel (frontend) + Railway (backend + DB)** (easiest deployment)
6. **pnpm workspaces + Turborepo** (fast builds, good caching)
7. **Pixel art** (consistent with 2D visual style)

---

## Task Breakdown

### Phase 0: Project Setup

**Goal:** Initialize monorepo, tooling, and infrastructure.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 0.1 | Initialize monorepo with pnpm workspaces + Turborepo | done | — | — | Root structure defined |
| 0.2 | Set up TypeScript configuration (root tsconfig) | ready | 0.1 | `backend-dev` | Shared compiler options |
| 0.3 | Set up database (PostgreSQL) — local dev instance + connection string | ready | — | `db-engineer` | Use Docker or local install |
| 0.4 | Set up development tooling (ESLint, Prettier, Husky) | ready | 0.1 | `qa-tester` | Linting, formatting, pre-commit hooks |
| 0.5 | Set up CI/CD pipeline (GitHub Actions) | ready | 0.1 | `devops` | Lint + build on push, test on PR |

---

### Phase 1: Shared Types & Game Core

**Goal:** Create shared TypeScript types and core game logic used by both client and server.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 1.1 | Define shared types: `Hero`, `HeroStats`, `Equipment`, `EquipmentSlot` | pending | 0.1 | `game-dev` | See SPECIFICATION.md §1, §2 |
| 1.2 | Define shared types: `Card`, `CardEffect`, `CardType`, `TargetMode` | pending | 0.1 | `game-dev` | See SPECIFICATION.md §3 |
| 1.3 | Define shared types: `Player`, `Deck`, `Match`, `BattleHero`, `StatusEffect` | pending | 0.1 | `game-dev` | See SPECIFICATION.md §5, §6 |
| 1.4 | Implement HexGrid utility (axial coordinates, distance, neighbors, pathfinding) | pending | 0.1, 0.2 | `game-dev` | Core hex math library |
| 1.5 | Implement Combat calculation module (damage formula, scaling, mitigation) | pending | 1.1, 1.2 | `game-dev` | See SPECIFICATION.md combat example |
| 1.6 | Implement StateMachine for turn/phase management | pending | 1.3 | `game-dev` | Turn flow: Move → Action → End |

---

### Phase 2: Backend Foundation

**Goal:** Set up Express server, database, authentication, and base API routes.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 2.1 | Run database migrations (all tables from ARCHITECTURE.md schema) | pending | 0.3, 1.1-1.3 | `db-engineer` | Users, user_heroes, user_cards, etc. |
| 2.2 | Set up Express server entry point + basic middleware (cors, json, helmet) | pending | 0.1, 0.2 | `backend-dev` | Server skeleton |
| 2.3 | Implement JWT authentication (register, login, logout, auth middleware) | pending | 2.1, 2.2 | `backend-dev` | bcrypt + jwt |
| 2.4 | Implement `/api/auth/*` routes (register, login, me) | pending | 2.3 | `backend-dev` | |
| 2.5 | Implement `/api/users/*` routes (profile, stats, update) | pending | 2.3 | `backend-dev` | |
| 2.6 | Implement error handling middleware (standardized error responses) | pending | 2.2 | `backend-dev` | |
| 2.7 | Implement request validation middleware (Zod or Joi schemas) | pending | 2.2 | `backend-dev` | Validate all inputs |
| 2.8 | Write unit tests for auth flow | pending | 2.3, 2.4 | `qa-tester` | Register, login, protected routes |

---

### Phase 3: Frontend Foundation

**Goal:** Set up React app, routing, state management, and base UI components.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 3.1 | Create React + TypeScript app (Vite recommended) | pending | 0.1 | `frontend-dev` | Configure in packages/client |
| 3.2 | Set up routing (React Router) with base pages: Home, Login, Register | pending | 3.1 | `frontend-dev` | |
| 3.3 | Set up state management (Zustand recommended) — auth store, player store | pending | 3.1, 1.3 | `frontend-dev` | Decision #1 needed |
| 3.4 | Implement API client service (wrapper around fetch/axios) | pending | 3.1 | `frontend-dev` | Typed API calls |
| 3.5 | Build reusable UI components: Button, Card, Modal, Input, Select | pending | 3.1 | `ui-ux-dev` | Design system foundation |
| 3.6 | Build Login/Register screens with form validation | pending | 3.2, 3.3, 3.5 | `frontend-dev` | Connect to auth API |
| 3.7 | Build Home screen with navigation to all main sections | pending | 3.2, 3.5 | `ui-ux-dev` | Hub screen |

---

### Phase 4: Game Data Systems

**Goal:** Implement backend APIs and frontend UI for heroes, cards, equipment, collections, and deck building.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 4.1 | Create hero template data (5-15 heroes with stats and abilities) | pending | 1.1 | `game-dev` | JSON data files |
| 4.2 | Create card template data (initial card pool) | pending | 1.2 | `game-dev` | JSON data files |
| 4.3 | Create equipment template data (items for all 6 slots) | pending | 1.1 | `game-dev` | JSON data files |
| 4.4 | Implement `/api/collection/*` routes (get cards, heroes, equipment) | pending | 2.5, 4.1-4.3 | `backend-dev` | |
| 4.5 | Implement deck CRUD API (`/api/decks/*`) | pending | 2.5, 1.3 | `backend-dev` | Create, read, update, delete, set active |
| 4.6 | Implement card pack opening API (`/api/collection/packs/open`) | pending | 2.5 | `backend-dev` | Random card selection from pool |
| 4.7 | Build Collection screen (browse owned cards, heroes, equipment) | pending | 3.5, 4.4 | `frontend-dev` | Grid/list view with filters |
| 4.8 | Build Deck Builder screen (drag & drop cards, validate deck rules) | pending | 3.5, 4.5 | `frontend-dev` | 30-40 card limit, max 2 copies |
| 4.9 | Build Card Pack Opening screen (pack opening animation/UI) | pending | 3.5, 4.6 | `ui-ux-dev` | Reveal animation |
| 4.10 | Write tests for deck validation and pack opening | pending | 4.5, 4.6 | `qa-tester` | |

---

### Phase 5: Battle Engine (Server)

**Goal:** Implement the server-authoritative game engine, turn system, map generation, and battle logic.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 5.1 | Implement MapGenerator (procedural hex map with terrain & cover) | pending | 1.4, 4.1 | `game-dev` | Decision #3: seeded random |
| 5.2 | Implement GameEngine class (match lifecycle: start → turns → end) | pending | 1.6, 5.1 | `backend-dev` | Core state machine |
| 5.3 | Implement turn system (alternating turns, energy calculation) | pending | 5.2 | `backend-dev` | Energy = turn number |
| 5.4 | Implement movement validation (hex pathfinding, range check) | pending | 1.4, 5.2 | `game-dev` | validateMove() |
| 5.5 | Implement card play validation (energy check, target check, range) | pending | 1.2, 5.2 | `backend-dev` | validateCardPlay() |
| 5.6 | Implement card effect execution (damage, heal, buff, terrain) | pending | 1.5, 5.5 | `game-dev` | applyCardEffect() |
| 5.7 | Implement win condition checker (elimination, capture, time, objective) | pending | 5.2 | `backend-dev` | See SPECIFICATION.md §4 |
| 5.8 | Implement status effect system (buffs, debuffs, DoT, HoT, stun, silence) | pending | 5.6 | `game-dev` | Duration tracking |
| 5.9 | Implement battle state serialization (for Socket.io & replays) | pending | 5.2 | `network-dev` | JSON-safe state |
| 5.10 | Write unit tests for battle engine (movement, combat, win conditions) | pending | 5.4-5.8 | `qa-tester` | |

---

### Phase 6: Battle UI (Client)

**Goal:** Build the in-game battle screen with hex grid rendering, card hand, and hero interaction.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 6.1 | Set up game rendering engine (PixiJS recommended) in React | pending | 3.1, 1.4 | `game-dev` | Decision #2 needed |
| 6.2 | Implement HexGrid renderer (draw hex tiles with terrain colors/sprites) | pending | 6.1, 5.1 | `game-dev` | Interactive hex map |
| 6.3 | Implement hero rendering on hex grid (sprites, HP bars, selection) | pending | 6.2, 4.1 | `game-dev` | |
| 6.4 | Implement card hand UI (drawn cards, hover preview, energy display) | pending | 3.5, 1.2 | `ui-ux-dev` | Bottom of screen |
| 6.5 | Implement hero movement interaction (click tile → send move event) | pending | 6.2, 6.3, 7.3 | `frontend-dev` | Socket emit |
| 6.6 | Implement card play interaction (drag/click card → select target → send event) | pending | 6.4, 7.3 | `frontend-dev` | Socket emit |
| 6.7 | Implement battle HUD (turn indicator, timer, win/lose overlay, end turn button) | pending | 6.2 | `ui-ux-dev` | |

---

### Phase 7: Multiplayer (Socket.io)

**Goal:** Implement real-time multiplayer: matchmaking, Socket.io sync, private rooms, chat.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 7.1 | Set up Socket.io server with authentication middleware | pending | 2.2, 2.3 | `network-dev` | JWT in socket handshake |
| 7.2 | Implement matchmaking service (queue, skill-based match, random match) | pending | 2.5 | `backend-dev` | MMR-based matching |
| 7.3 | Implement match Socket.io handlers (join, move, playCard, endTurn, concede) | pending | 5.2, 7.1 | `network-dev` | Server-authoritative |
| 7.4 | Implement Socket.io client integration (connect, listen, emit) | pending | 3.3, 7.1 | `frontend-dev` | React hook: useSocket |
| 7.5 | Implement private rooms (create, join by code, invite) | pending | 7.2 | `backend-dev` | |
| 7.6 | Implement in-match chat (client + server) | pending | 7.1, 7.3 | `network-dev` | Socket events |
| 7.7 | Implement reconnection logic (store state, rejoin match) | pending | 5.9, 7.3 | `network-dev` | Handle disconnects |

---

### Phase 8: Progression & Economy

**Goal:** Implement player levels, hero levels, crafting, trading, and ranked system.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 8.1 | Implement player XP and leveling system | pending | 5.7 | `backend-dev` | XP from match results |
| 8.2 | Implement hero XP and leveling system | pending | 5.7 | `backend-dev` | Per-hero progression |
| 8.3 | Implement crafting system (dust duplicates, craft packs) | pending | 4.6 | `backend-dev` | Shard economy |
| 8.4 | Implement player-to-player trading API | pending | 4.5 | `backend-dev` | Trade offers, accept, cancel |
| 8.5 | Implement ranked system (MMR adjustments, rank tiers) | pending | 7.2 | `backend-dev` | See SPECIFICATION.md Rank enum |
| 8.6 | Build Profile screen (stats, rank, level, match history) | pending | 3.5, 8.1 | `frontend-dev` | |
| 8.7 | Build Trading UI (create offer, browse trades, accept) | pending | 3.5, 8.4 | `ui-ux-dev` | |
| 8.8 | Build Leaderboard screen (ranked ladder) | pending | 8.5 | `frontend-dev` | |

---

### Phase 9: Polish & Testing

**Goal:** Add art, animations, sound, tutorial, and finalize for launch.

| ID | Task | Status | Dependencies | Assigned | Notes |
|----|------|--------|--------------|----------|-------|
| 9.1 | Create hero pixel art sprites (idle, move, attack, death animations) | pending | 4.1 | `pixel-artist` | Decision #4: resolution |
| 9.2 | Create card art and icons | pending | 4.2 | `pixel-artist` | Decision #7: style |
| 9.3 | Create terrain hex tile sprites (plain, forest, mountain, water) | pending | 5.1 | `pixel-artist` | |
| 9.4 | Add animations (card play, damage numbers, movement, UI transitions) | pending | 6.1-6.7, 9.1-9.3 | `game-dev` | |
| 9.5 | Add sound effects and background music | pending | 6.1-6.7 | `game-dev` | |
| 9.6 | Build tutorial / onboarding flow (first-time user experience) | pending | All UI phases | `ui-ux-dev` | |
| 9.7 | Full integration testing (end-to-end battle, edge cases, anti-cheat) | pending | 7.7, 8.5 | `qa-tester` | |
| 9.8 | Performance optimization (render batching, lazy loading, DB indexes) | pending | 9.7 | `devops` | |
| 9.9 | Deploy to production environment | pending | 0.5, 9.7, 9.8 | `devops` | Decision #5 |
| 9.10 | Write final documentation (README, API docs, contributor guide) | pending | All phases | `technical-writer` | |

---

## Dependency Graph (Visual)

```
Phase 0 (Setup)
    ├── Phase 1 (Shared Types & Game Core)
    │       ├── Phase 4 (Game Data Systems)
    │       │       └── Phase 8 (Progression & Economy)
    │       └── Phase 5 (Battle Engine)
    │               └── Phase 7 (Multiplayer)
    │                       └── Phase 9 (Polish)
    ├── Phase 2 (Backend Foundation)
    │       └── Phase 4 (Game Data Systems)
    │               └── Phase 8 (Progression & Economy)
    └── Phase 3 (Frontend Foundation)
            └── Phase 6 (Battle UI)
                    └── Phase 9 (Polish)

Critical Path:
  Phase 0 → Phase 2 → Phase 5 → Phase 7 → Phase 9
  Phase 0 → Phase 3 → Phase 6 → Phase 9
```

---

## Next Actions (Current Session Entry Point)

### Immediate Next Tasks (all dependencies met or easily unblocked)

| Priority | Task ID | Task | Why | Skills Needed |
|----------|---------|------|-----|---------------|
| 🔴 HIGH | 0.2 | Set up TypeScript configuration | Blocks all code tasks | `backend-dev` |
| 🔴 HIGH | 0.3 | Set up PostgreSQL local instance | Blocks all backend | `db-engineer` |
| 🔴 HIGH | 0.4 | Set up ESLint, Prettier, Husky | Code quality from day 1 | `qa-tester` |
| 🟡 MED | 1.1 | Define Hero & Equipment types | Foundation for game data | `game-dev` |
| 🟡 MED | 1.2 | Define Card types | Foundation for card system | `game-dev` |
| 🟢 LOW | 0.5 | Set up CI/CD pipeline | Nice-to-have early | `devops` |

### Recommended Starting Order

```
Session 1: Tasks 0.2, 0.3, 0.4 (can be parallel)
Session 2: Tasks 1.1, 1.2, 1.3 (types), 2.1 (migrations)
Session 3: Tasks 1.4 (HexGrid), 2.2 (Express setup)
Session 4: Tasks 2.3-2.4 (auth), 3.1 (React app)
... continue sequentially or parallel where dependencies allow
```

---

## Session Template (copy-paste for new sessions)

```
# Session: [Brief description]
# Date: [Date]
# Agent: [Skill(s) used]

## Tasks Completed
- [x] Task ID: Description — notes

## Tasks Started
- [ ] Task ID: Description — notes

## Blockers / Decisions Made
- Decision #X: Chose [option] because [reason]

## Files Changed
- path/to/file.ts — description

## Next Session Should Start With
- Task ID: Description
```

---

## Glossary

| Term | Definition |
|------|-----------|
| MMR | Matchmaking Rating — hidden skill score |
| Hex Grid | Battlefield made of hexagonal tiles (axial coordinates) |
| Server-Authoritative | Server validates all game actions (anti-cheat) |
| Dusting | Converting duplicate cards into crafting shards |
| Axial Coordinates | Hex grid coordinate system (q, r) |
| Turborepo | Build system for monorepos (caching, parallel builds) |

---

## Related Documents

- [ARCHITECTURE.md](./ARCHITECTURE.md) — System architecture, tech stack, file structure
- [SPECIFICATION.md](./SPECIFICATION.md) — Game mechanics, rules, data structures

---

*This document should be updated after every session. Mark tasks as done, add notes, and update the progress summary.*
