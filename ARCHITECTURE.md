# Tactical PvP Card Game - Architecture Document

## Game Overview

A **turn-based tactical PvP game** built for web browsers, featuring:
- **5-15 unique heroes** with fixed abilities
- **Hex grid** battlefield with procedural map generation
- **Card-based ability system** with deck building and collection
- **Equipment system** with 6 slots per hero
- **1v1 PvP matches** with 5 heroes per player
- **2D Pixel Art** visual style
- **Full backend** with matchmaking, progression, and economy

Full game specifications: [SPECIFICATION.md](./SPECIFICATION.md)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React + TypeScript |
| **Game Rendering** | HTML5 Canvas / PixiJS (TBD) |
| **Backend** | Node.js + Express |
| **Real-time** | Socket.io |
| **Database** | PostgreSQL |
| **Deployment** | TBD |

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  React UI    │  │  Game Engine │  │  Socket.io Client    │  │
│  │  Components  │  │  (Canvas)    │  │  (Real-time sync)    │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│         │                  │                     │               │
│         └──────────────────┼─────────────────────┘               │
└───────────────────────────┼─────────────────────────────────────┘
                            │ HTTP + WebSocket
┌───────────────────────────┼─────────────────────────────────────┐
│                     SERVER (Node.js)                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Express API │  │ Socket.io    │  │  Game Logic Engine   │  │
│  │  (REST)      │  │ Server       │  │  (Authoritative)     │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│         │                  │                     │               │
│         └──────────────────┼─────────────────────┘               │
└───────────────────────────┼─────────────────────────────────────┘
                            │
┌───────────────────────────┼─────────────────────────────────────┐
│                      DATABASE (PostgreSQL)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  User Data   │  │  Game Data   │  │  Match History       │  │
│  │  & Progress  │  │  (Cards,     │  │  & Leaderboards      │  │
│  │              │  │   Heroes)    │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Project Structure (Monorepo)

```
tactical-card-game/
├── packages/
│   ├── client/                # React frontend
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── ui/        # Reusable UI components
│   │   │   │   │   ├── Button.tsx
│   │   │   │   │   ├── Card.tsx
│   │   │   │   │   ├── Modal.tsx
│   │   │   │   │   └── ...
│   │   │   │   ├── game/      # Game-specific components
│   │   │   │   │   ├── HexGrid.tsx
│   │   │   │   │   ├── Hand.tsx
│   │   │   │   │   ├── HeroUnit.tsx
│   │   │   │   │   ├── CardPreview.tsx
│   │   │   │   │   └── ...
│   │   │   │   └── screens/   # Full-page screens
│   │   │   │       ├── Home.tsx
│   │   │   │       ├── DeckBuilder.tsx
│   │   │   │       ├── Collection.tsx
│   │   │   │       ├── Matchmaking.tsx
│   │   │   │       ├── Battle.tsx
│   │   │   │       └── ...
│   │   │   ├── hooks/
│   │   │   │   ├── useSocket.ts
│   │   │   │   ├── useMatch.ts
│   │   │   │   ├── usePlayer.ts
│   │   │   │   └── ...
│   │   │   ├── store/         # State management (Redux/Zustand)
│   │   │   │   ├── gameStore.ts
│   │   │   │   ├── playerStore.ts
│   │   │   │   └── uiStore.ts
│   │   │   ├── services/
│   │   │   │   ├── api.ts
│   │   │   │   ├── socket.ts
│   │   │   │   └── gameEngine.ts
│   │   │   ├── types/         # Shared type definitions
│   │   │   │   ├── hero.ts
│   │   │   │   ├── card.ts
│   │   │   │   ├── equipment.ts
│   │   │   │   ├── match.ts
│   │   │   │   └── player.ts
│   │   │   ├── utils/
│   │   │   │   ├── hexGrid.ts
│   │   │   │   ├── proceduralMap.ts
│   │   │   │   └── ...
│   │   │   └── assets/
│   │   │       ├── heroes/
│   │   │       ├── cards/
│   │   │       └── tiles/
│   │   └── package.json
│   │
│   ├── server/                # Node.js backend
│   │   ├── src/
│   │   │   ├── api/           # Express routes
│   │   │   │   ├── auth.ts
│   │   │   │   ├── users.ts
│   │   │   │   ├── collection.ts
│   │   │   │   ├── decks.ts
│   │   │   │   ├── matchmaking.ts
│   │   │   │   ├── matches.ts
│   │   │   │   └── shop.ts
│   │   │   ├── socket/        # Socket.io handlers
│   │   │   │   ├── match.ts
│   │   │   │   ├── chat.ts
│   │   │   │   └── index.ts
│   │   │   ├── engine/        # Game logic (server-authoritative)
│   │   │   │   ├── GameEngine.ts
│   │   │   │   ├── BattleSystem.ts
│   │   │   │   ├── MapGenerator.ts
│   │   │   │   └── WinConditions.ts
│   │   │   ├── services/      # Business logic
│   │   │   │   ├── MatchmakingService.ts
│   │   │   │   ├── CardService.ts
│   │   │   │   ├── TradeService.ts
│   │   │   │   └── ProgressionService.ts
│   │   │   ├── database/      # DB connections & queries
│   │   │   │   ├── connection.ts
│   │   │   │   ├── queries.ts
│   │   │   │   └── migrations/
│   │   │   ├── middleware/    # Auth, validation, error handling
│   │   │   │   ├── auth.ts
│   │   │   │   ├── validation.ts
│   │   │   │   └── errorHandler.ts
│   │   │   ├── types/         # TypeScript types
│   │   │   │   └── index.ts
│   │   │   ├── utils/         # Helpers
│   │   │   │   └── ...
│   │   │   └── index.ts       # Server entry point
│   │   └── package.json
│   │
│   ├── shared/                # Shared types and utilities
│   │   ├── types/
│   │   │   ├── hero.ts
│   │   │   ├── card.ts
│   │   │   ├── equipment.ts
│   │   │   ├── match.ts
│   │   │   └── player.ts
│   │   ├── constants/
│   │   │   ├── gameRules.ts
│   │   │   └── config.ts
│   │   └── utils/
│   │       └── validation.ts
│   │   └── package.json
│   │
│   └── game-core/             # Core game logic (shared)
│       ├── src/
│       │   ├── HexGrid.ts     # Hex math utilities
│       │   ├── Combat.ts      # Damage calculations
│       │   ├── CardEffects.ts # Card effect logic
│       │   └── StateMachine.ts # Turn/phase management
│       └── package.json
│
├── package.json               # Root workspace config
├── tsconfig.json
└── README.md
```

---

## Database Schema (PostgreSQL)

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  level INT DEFAULT 1,
  xp INT DEFAULT 0,
  mmr INT DEFAULT 1000,
  gold INT DEFAULT 100,
  shards INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Heroes (owned by users)
CREATE TABLE user_heroes (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  hero_template_id VARCHAR(50) NOT NULL,
  level INT DEFAULT 1,
  xp INT DEFAULT 0,
  UNIQUE(user_id, hero_template_id)
);

-- Cards (owned by users)
CREATE TABLE user_cards (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  card_id VARCHAR(50) NOT NULL,
  count INT DEFAULT 1,
  UNIQUE(user_id, card_id)
);

-- Equipment (owned by users)
CREATE TABLE user_equipment (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  equipment_id VARCHAR(50) NOT NULL,
  UNIQUE(user_id, equipment_id)
);

-- Decks
CREATE TABLE decks (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  name VARCHAR(100) NOT NULL,
  cards JSONB NOT NULL, -- [{cardId, count}]
  is_active BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Matches
CREATE TABLE matches (
  id UUID PRIMARY KEY,
  player_a_id UUID REFERENCES users(id),
  player_b_id UUID REFERENCES users(id),
  winner_id UUID REFERENCES users(id),
  map_seed VARCHAR(100),
  state JSONB, -- Full game state for replay/reconnect
  turn_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  ended_at TIMESTAMP
);

-- Match history / stats
CREATE TABLE player_stats (
  user_id UUID PRIMARY KEY REFERENCES users(id),
  wins INT DEFAULT 0,
  losses INT DEFAULT 0,
  total_matches INT DEFAULT 0,
  highest_rank VARCHAR(20),
  season INT DEFAULT 1
);
```

---

## API Endpoints (Express)

### Authentication
- `POST /api/auth/register` - Create account
- `POST /api/auth/login` - Login
- `POST /api/auth/logout` - Logout
- `GET /api/auth/me` - Get current user

### User Profile
- `GET /api/users/:id` - Get player profile
- `GET /api/users/:id/stats` - Get player stats
- `PUT /api/users/me` - Update profile

### Collection
- `GET /api/collection/cards` - Get owned cards
- `GET /api/collection/heroes` - Get owned heroes
- `GET /api/collection/equipment` - Get owned equipment
- `POST /api/collection/packs/open` - Open card pack

### Decks
- `GET /api/decks` - List decks
- `POST /api/decks` - Create deck
- `PUT /api/decks/:id` - Update deck
- `DELETE /api/decks/:id` - Delete deck
- `PUT /api/decks/:id/active` - Set active deck

### Matchmaking
- `POST /api/matchmaking/queue` - Join matchmaking queue
- `DELETE /api/matchmaking/queue` - Leave queue
- `POST /api/matchmaking/private` - Create private room
- `POST /api/matchmaking/challenge/:userId` - Challenge friend

### Matches
- `GET /api/matches` - Get match history
- `GET /api/matches/:id` - Get match details (replay)

### Shop/Economy
- `GET /api/shop/packs` - Available card packs
- `POST /api/shop/purchase` - Purchase with gold/shards
- `POST /api/trade/offer` - Create trade offer
- `POST /api/trade/accept/:id` - Accept trade

---

## Socket.io Events

### Client → Server
```typescript
// Match
socket.emit('match:join', { matchId });
socket.emit('match:move', { heroId, targetPosition });
socket.emit('match:playCard', { cardId, target, heroId });
socket.emit('match:endTurn');
socket.emit('match:concede');

// Chat
socket.emit('chat:message', { matchId, message });
```

### Server → Client
```typescript
// Match State
socket.on('match:started', (data: MatchState));
socket.on('match:stateUpdate', (data: MatchState));
socket.on('match:turnChanged', { currentTurn: 'A' | 'B', turn: number });
socket.on('match:ended', { winner: 'A' | 'B', reason: string });

// Actions
socket.on('match:moveResult', { heroId, newPosition, success: boolean });
socket.on('match:cardPlayed', { cardId, caster, effect, targets });
socket.on('match:damage', { targetId, amount, newHp });

// Errors
socket.on('error', { code: string, message: string });

// Chat
socket.on('chat:message', { userId, username, message, timestamp });
```

---

## Server-Authoritative Game Engine

All game logic runs on the **server** to prevent cheating:

```typescript
// Server-side game state validation
class GameEngine {
  match: Match;

  validateMove(heroId: string, targetPos: HexCoords): boolean {
    // Check movement range
    // Check pathfinding on hex grid
    // Check for obstacles/enemies
    // Return valid/invalid
  }

  validateCardPlay(cardId: string, target: Target): boolean {
    // Check player has card in hand
    // Check energy cost
    // Check target validity
    // Check range
    // Return valid/invalid
  }

  applyCardEffect(card: Card, target: Target): MatchState {
    // Calculate damage/healing
    // Apply status effects
    // Update hero positions
    // Check win conditions
    // Return new state
  }

  checkWinConditions(): MatchResult | null {
    // All heroes defeated?
    // Capture points held?
    // Time expired?
    // Objective complete?
  }
}
```

---

## Implementation Phases

### Phase 1: Foundation
- [ ] Set up project structure (monorepo)
- [ ] Configure PostgreSQL database with schema
- [ ] Build Express API with authentication
- [ ] Set up Socket.io server
- [ ] Create React app with TypeScript

### Phase 2: Core Systems
- [ ] Implement hero data and templates
- [ ] Implement card data and templates
- [ ] Implement equipment data and templates
- [ ] Build deck builder UI
- [ ] Build collection UI

### Phase 3: Battle System
- [ ] Implement hex grid rendering
- [ ] Implement procedural map generation
- [ ] Implement hero movement on grid
- [ ] Implement turn system (server-authoritative)
- [ ] Implement card playing mechanics
- [ ] Implement combat calculations

### Phase 4: Multiplayer
- [ ] Implement matchmaking queue
- [ ] Implement private rooms
- [ ] Implement real-time sync via Socket.io
- [ ] Implement reconnection logic
- [ ] Implement chat

### Phase 5: Progression & Economy
- [ ] Implement player leveling
- [ ] Implement hero leveling
- [ ] Implement card pack opening
- [ ] Implement crafting (dusting)
- [ ] Implement player trading
- [ ] Implement ranked system

### Phase 6: Polish
- [ ] Add pixel art assets
- [ ] Add animations
- [ ] Add sound effects
- [ ] Add tutorial
- [ ] Performance optimization
- [ ] Testing & bug fixes

---

## Key Design Decisions to Finalize

1. **State Management:** Redux, Zustand, or Context API?
2. **Rendering Library:** PixiJS, Phaser, or raw Canvas?
3. **Map Generation Algorithm:** Perlin noise, BSP trees, or custom?
4. **Card Art Style:** Pixel art resolution (16x16, 32x32, 64x64)?
5. **Deployment:** AWS, Vercel + Railway, or self-hosted?
6. **Monetization Details:** Pricing for card packs, subscription?
7. **Anti-Cheat:** Additional server-side validation needed?
8. **Replay System:** Store full match state for replays?

---

This architecture provides a solid foundation for your turn-based tactical PvP card game. The server-authoritative approach ensures fair play, while the modular design allows for easy expansion of heroes, cards, and game modes.
