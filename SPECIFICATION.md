# Tactical PvP Card Game - Game Specification

## Game Overview

A **turn-based tactical PvP game** with:
- **5-15 unique heroes** with fixed abilities
- **Hex grid** battlefield with procedural map generation
- **Card-based ability system** with deck building and collection
- **Equipment system** with 6 slots per hero
- **1v1 PvP matches** with 5 heroes per player
- **2D Pixel Art** visual style

---

## Core Game Modules

### 1. Hero System

**Hero Entity:**
```typescript
interface Hero {
  id: string;
  name: string;
  baseStats: HeroStats;
  abilities: string[]; // Ability IDs
  equipment: EquipmentSlot[];
  level: number;
  xp: number;
}

interface HeroStats {
  hp: number;
  attackPower: number;
  defense: number;
  movementRange: number; // Hex tiles per turn
}
```

**Initial Roster:** 5-15 unique heroes, each with:
- Unique base stats
- 3-5 fixed abilities (card-based)
- Visual sprite (pixel art)

---

### 2. Equipment System

**Equipment Slots (6 per hero):**
- Weapon
- Armor
- Helmet
- Accessory 1
- Accessory 2
- Special

```typescript
interface Equipment {
  id: string;
  name: string;
  slot: EquipmentSlotType;
  statBonuses: Partial<HeroStats>;
  rarity: 'Common' | 'Uncommon' | 'Rare' | 'Epic' | 'Legendary';
  heroRestriction?: string; // Hero ID if hero-specific
}

interface EquipmentSlot {
  type: EquipmentSlotType;
  item: Equipment | null;
}

type EquipmentSlotType = 'Weapon' | 'Armor' | 'Helmet' | 'Accessory' | 'Special';
```

---

### 3. Card System

**Card Types:**
- **Attack Cards** - Deal damage, AoE, single-target
- **Defense/Support** - Heal, shield, buff allies
- **Equipment Cards** - Modify equipment stats temporarily
- **Trap/Environment** - Place traps, modify terrain

```typescript
interface Card {
  id: string;
  name: string;
  type: CardType;
  cost: number; // Energy cost
  rarity: 'Common' | 'Uncommon' | 'Rare' | 'Epic' | 'Legendary';
  effect: CardEffect;
  targetMode: TargetMode;
  range: number;
  description: string;
  heroAffinity?: string; // Hero ID
}

interface CardEffect {
  baseValue: number;
  scaling?: 'attack' | 'intelligence' | 'level';
}

enum TargetMode {
  SINGLE_ENEMY,
  SINGLE_ALLY,
  AREA,
  SELF,
  TILE,
}

enum CardType {
  ATTACK,
  DEFENSE,
  EQUIPMENT,
  TRAP,
}
```

**Deck Building Rules:**
- Deck size: 30-40 cards
- Players build decks before battle
- Heroes have their own card pools + shared pool
- Max 2 copies of any card per deck

---

### 4. Battle System

**Turn Structure:**
```
┌─────────────────────────────────────────────┐
│                 TURN FLOW                    │
│                                              │
│  Player A Turn                              │
│  ├── Move Phase (move heroes on hex grid)   │
│  ├── Action Phase (play cards, attack)      │
│  └── End Turn                               │
│                    ↓                         │
│  Player B Turn                              │
│  ├── Move Phase                             │
│  ├── Action Phase                           │
│  └── End Turn                               │
└─────────────────────────────────────────────┘
```

**Energy System:**
- Players gain energy each turn (starts at 1, increases per turn)
- Playing cards costs energy
- Unused energy does NOT carry over

**Hex Grid Map:**
- Procedurally generated per match
- Cover system (tiles provide defensive bonuses)
- Map size: TBD based on hero count

```typescript
interface HexTile {
  x: number;
  y: number;
  terrainType: TerrainType;
  coverBonus: number; // e.g., 0.2 = +20% defense
  elevation: number;
  occupant: Hero | null;
}

enum TerrainType {
  PLAIN,       // Normal terrain
  FOREST,      // Cover bonus
  MOUNTAIN,    // Elevation + cover
  WATER,       // Impassable or slowed
}
```

**Win Conditions:**
- **Elimination:** Defeat all enemy heroes
- **Capture Points:** Hold strategic hex tiles for X turns
- **Objective-based:** Complete map-specific objectives
- **Time-based:** Most HP remaining when timer expires

---

### 5. Matchmaking System

**Features:**
- Private rooms (invite friends)
- Skill-based matchmaking (ELO/MMR)
- Random queue (quick play)
- Friend challenge system

```typescript
interface Match {
  id: string;
  playerA: string; // User ID
  playerB: string;
  state: MatchState;
  map: HexTile[][];
  turn: number;
  currentTurn: 'A' | 'B';
  playerAHeroes: BattleHero[];
  playerBHeroes: BattleHero[];
  startTime: Date;
  endTime?: Date;
  winner?: 'A' | 'B';
}

interface BattleHero {
  heroId: string;
  currentHp: number;
  position: { x: number; y: number }; // Hex coords
  currentStats: HeroStats;
  statusEffects: StatusEffect[];
}

interface StatusEffect {
  id: string;
  type: 'BUFF' | 'DEBUFF' | 'DOT' | 'HOT' | 'STUN' | 'SILENCE';
  duration: number; // Turns remaining
  value: number;
}
```

---

### 6. Progression System

**Player Progression:**
- Player levels (account-wide)
- Seasonal rewards and ranked tiers
- Unlock new cards and equipment through play

**Hero Progression:**
- Heroes gain XP from matches
- Level up increases base stats
- Unlocks cosmetic variants (TBD)

```typescript
interface Player {
  id: string;
  username: string;
  level: number;
  xp: number;
  mmr: number; // Matchmaking rating
  rank: Rank;
  collection: CardCollection;
  heroes: Hero[];
  equipment: Equipment[];
  decks: Deck[];
  activeDeck: string;
  currency: {
    gold: number;
    shards: number; // For crafting
  };
}

enum Rank {
  BRONZE,
  SILVER,
  GOLD,
  PLATINUM,
  DIAMOND,
  MASTER,
}

interface Deck {
  id: string;
  name: string;
  cards: { cardId: string; count: number }[];
  isActive: boolean;
}
```

---

### 7. Card Economy

**Acquisition Methods:**
- Earn card packs from playing matches
- Craft duplicates into shards (dusting)
- Craft specific packs from shards
- Player-to-player trading
- Real money purchases (monetization)

```typescript
interface CardCollection {
  cards: {
    cardId: string;
    count: number; // Can have multiple copies
  }[];
}

interface CardPack {
  id: string;
  name: string;
  contents: string[]; // Card IDs
  cost?: {
    gold?: number;
    shards?: number;
    realMoney?: number; // Cents
  };
}
```

---

## Battle Flow Example

```
1. MATCH START
   ├── Both players select 5 heroes
   ├── Both players load their deck (30-40 cards)
   ├── Procedural map generated
   └── Heroes placed on starting positions

2. TURN 1 - Player A
   ├── Draw 3 cards
   ├── Gain 1 energy
   ├── Move Phase: Move heroes (up to movementRange hexes)
   ├── Action Phase: Play cards (costs energy)
   └── End Turn

3. TURN 1 - Player B
   ├── Draw 3 cards
   ├── Gain 1 energy
   ├── Move Phase
   ├── Action Phase
   └── End Turn

4. TURN 2+ (Energy increases each turn)
   ├── Draw 1 card
   ├── Gain energy (turn number)
   ├── Move Phase
   ├── Action Phase
   └── End Turn

5. WIN CONDITION CHECKED AFTER EACH ACTION
   ├── All enemy heroes defeated? → WIN
   ├── Capture points held for X turns? → WIN
   ├── Objective complete? → WIN
   └── Time expired? → Most HP wins
```

---

## Combat Calculation (Example)

```typescript
function calculateDamage(
  attacker: BattleHero,
  defender: BattleHero,
  card: Card,
  tile: HexTile
): number {
  const baseDamage = card.effect.baseValue;
  const attackStat = attacker.currentStats.attackPower;
  const defenseStat = defender.currentStats.defense;
  const coverBonus = tile.coverBonus;

  const rawDamage = baseDamage + (attackStat * 0.5);
  const mitigatedDamage = rawDamage * (1 - (defenseStat / (defenseStat + 100)));
  const finalDamage = mitigatedDamage * (1 - coverBonus);

  return Math.max(1, Math.floor(finalDamage));
}
```

---

## Card Effect Types

```typescript
// Damage effects
interface DamageEffect {
  type: 'DAMAGE';
  targetMode: 'SINGLE' | 'AOE' | 'LINE' | 'CONE';
  baseValue: number;
  scaling?: 'attack' | 'level';
}

// Healing effects
interface HealingEffect {
  type: 'HEAL';
  targetMode: 'SINGLE' | 'AOE';
  baseValue: number;
}

// Buff/Debuff effects
interface StatusEffect {
  type: 'BUFF' | 'DEBUFF';
  stat: 'attackPower' | 'defense' | 'movementRange';
  value: number;
  duration: number; // Turns
}

// Movement effects
interface MovementEffect {
  type: 'TELEPORT' | 'PULL' | 'PUSH';
  distance: number;
}

// Terrain effects
interface TerrainEffect {
  type: 'CREATE_TERRAIN' | 'DESTROY_TERRAIN';
  terrainType: TerrainType;
}
```

---

This specification defines all game mechanics, rules, and data structures for the tactical PvP card game.
