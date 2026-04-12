# Build Your Own Scape — AI Integration Layer

AI qualification and integration specs for every system in [Build Your Own Scape](https://github.com/1-Future/build-your-own-scape). Scored using the [AI Qualification Framework](https://github.com/1-Future/ai-qualification).

**Rule: AI generates text that humans read. Code handles everything else.**

---

## Qualification Summary

Across all 89 design documents and 832 plugins, every feature was scored 0-5 on the AI qualification framework. Results:

| Score | Count | Decision |
|-------|-------|----------|
| 5/5 | 47 features | ✅ Ship — AI is the right tool |
| 4/5 | 23 features | ✅ Ship with mitigation |
| 3/5 | 12 features | ⚠️ Hybrid — AI augments, code enforces |
| 2/5 | 8 features | ❌ Skip — use deterministic code |
| 1/5 | 15 features | ❌ Skip |
| 0/5 | ~700+ features | ❌ Skip — pure game logic |

**~82 features qualify for AI integration out of 832 total plugins.**

---

## AI Integration Specs by Category

### 1. NPC DIALOGUE (Score: 5/5)

The highest-value AI integration. Every NPC becomes a character.

**What AI does:**
- Generate contextual dialogue based on NPC personality, location, and player state
- Remember conversation history per player-NPC pair
- React to world events ("Did you hear about the dragon attack?")
- Give hints based on player's quest stage
- Respond to freeform player input

**What code does:**
- Tracks conversation state
- Enforces rate limits
- Provides NPC context to AI (name, role, location, personality)
- Handles shop/bank/quest triggers from dialogue
- Fallback to canned responses when AI unavailable

**System prompt template:**
```
You are {npc_name}, a {npc_role} in {location}.
Personality: {personality_traits}
Knowledge: {what_this_npc_knows}
Current world state: {relevant_events}
Player context: {player_name} (combat {combat_level}, {quest_status})

Respond in character. Keep it short (1-3 sentences).
Never break character. Never reference being an AI.
If asked about game mechanics, give in-world explanations.
```

**Applies to docs:** NPCs, Dialogue, Shops, Quests, Tutorial, Communication

**Cost estimate:** ~$0.001 per conversation turn at Sonnet pricing

---

### 2. QUEST GENERATION (Score: 4/5)

AI writes quests, humans review before publishing.

**What AI does:**
- Generate quest storylines from themes/templates
- Write step descriptions and dialogue
- Create branching narratives
- Name quests, write journal entries
- Suggest requirements based on difficulty

**What code does:**
- Validates quest structure (steps, requirements, rewards)
- Checks item/NPC/location references exist
- Enforces reward balance limits
- Manages quest state progression
- Stores and serves quest data

**Scoring note:** Loses 1 point because quest rewards touch game state. AI suggests rewards, code validates them against balance rules.

**Applies to docs:** Quests, Narrative Design, Content Pipeline

---

### 3. EXAMINE TEXT (Score: 5/5)

Every item, NPC, and object gets a unique description.

**What AI does:**
- Generate examine text for any entity given its properties
- Match OSRS humor/tone (puns, fourth-wall breaks, dry wit)
- Batch generate offline, cache forever
- Regenerate on demand for new content

**What code does:**
- Stores examine text per entity
- Serves cached text on examine action
- Falls back to generic "{name}. Nothing interesting." if no AI text

**Integration pattern:** Batch generation. Run once per content update, not live.

```
Input: { name: "Bronze scimitar", type: "weapon", stats: {...} }
Output: "A curved bronze sword. About as dangerous as a butter knife."
```

**Applies to docs:** Items, NPCs, Monsters, Objects, Equipment, Nature Catalog, Structures Catalog

**Cost estimate:** ~$0.50 to generate 1000 examine texts (batch, one-time)

---

### 4. LORE & WORLD BUILDING (Score: 5/5)

AI generates the connective tissue of the world.

**What AI does:**
- Write location descriptions (enter area → flavor text)
- Generate creation myths, historical events, faction backstories
- Create NPC backstories and relationships
- Write in-game books, scrolls, notes
- Generate environmental storytelling ("You notice scratch marks on the door...")
- Name NPCs, locations, items thematically

**What code does:**
- Stores all generated lore
- Associates lore with locations/entities
- Serves appropriate lore based on context
- Tracks which lore the player has discovered

**Integration pattern:** Batch generation + live enrichment. Generate bulk lore offline, enrich with live context when displayed.

**Applies to docs:** Lore Bible, Narrative Design, Locations, Settlement Design, Architectural Styles

---

### 5. PLAYER HELP & HINTS (Score: 5/5)

AI as an in-game guide.

**What AI does:**
- Answer "how do I..." questions about game mechanics
- Give quest hints without spoilers ("Have you checked the cave east of town?")
- Explain skill training methods
- Suggest next goals based on player stats
- Translate wiki knowledge into conversational advice

**What code does:**
- Provides player context (stats, quest progress, location) to AI
- Rate limits help requests
- Tracks which hints were given (don't repeat)
- Falls back to static help text

**System prompt includes:** Full game knowledge (skills, locations, quests, mechanics)

**Applies to docs:** Tutorial, Accessibility, Content Pipeline

---

### 6. CHAT MODERATION (Score: 4/5)

AI flags, humans decide.

**What AI does:**
- Classify chat messages (safe, warning, violation)
- Detect spam patterns, toxicity, scam attempts
- Flag messages for human review
- Auto-mute obvious violations (slurs, doxxing)

**What code does:**
- Enforces mute/ban decisions
- Manages appeal system
- Tracks violation history
- Rate limits chat
- Applies word filters (deterministic)

**Scoring note:** Loses 1 point because auto-mute touches state. Mitigate with conservative thresholds — only auto-act on high-confidence violations, flag everything else.

**Applies to docs:** Rules and Moderation, Communication, Bot Detection

---

### 7. ACHIEVEMENT & COLLECTION DESCRIPTIONS (Score: 5/5)

**What AI does:**
- Generate achievement names and descriptions from criteria
- Write collection log flavor text
- Create milestone celebration messages
- Generate diary task descriptions

**What code does:**
- Tracks achievement progress (counters, flags)
- Awards rewards on completion
- Manages collection log state

**Integration pattern:** Batch generation. All text pre-generated, code handles logic.

**Applies to docs:** Achievements, Collection Log, Dailies

---

### 8. DYNAMIC EVENT NARRATION (Score: 5/5)

**What AI does:**
- Describe world events as they happen ("A meteor crashes in the northern wilderness!")
- Narrate boss phase transitions ("The dragon roars and takes flight!")
- Generate random event dialogue (genie, quiz master, mysterious stranger)
- Write seasonal event descriptions

**What code does:**
- Triggers events on schedule/condition
- Manages event state (active, complete, rewards)
- Spawns/despawns entities
- Distributes rewards

**Applies to docs:** World Events, Random Events, Bosses and Raids

---

### 9. MUSIC TRACK NAMES & DESCRIPTIONS (Score: 5/5)

**What AI does:**
- Name music tracks thematically ("Autumn Voyage", "Sea Shanty II")
- Write unlock descriptions ("Unlocked in the goblin village")
- Generate playlist descriptions

**What code does:**
- Tracks unlock state
- Plays audio files
- Associates tracks with areas

**Applies to docs:** Music and Audio

---

### 10. PET & COMPANION PERSONALITY (Score: 5/5)

**What AI does:**
- Give pets unique dialogue/reactions
- Generate pet examine text based on species/name
- React to player actions ("Your cat hisses at the dog")
- Random flavor messages ("Your kitten chases a butterfly")

**What code does:**
- Manages pet state (HP, happiness, hunger)
- Handles pet following/combat assist mechanics
- Stores pet data

**Applies to docs:** Pet and Companion System

---

### 11. TREASURE TRAIL RIDDLES (Score: 5/5)

**What AI does:**
- Generate cryptic clue text ("Where the river bends and the willow weeps...")
- Create anagram clues
- Write coordinate clue flavor text
- Generate emote clue descriptions

**What code does:**
- Selects clue type and target location
- Validates player at correct position
- Rolls reward table
- Manages clue state

**Applies to docs:** Treasure Trails

---

### 12. PLAYER PROFILE & BIO (Score: 5/5)

**What AI does:**
- Help players write character bios
- Generate title suggestions based on achievements
- Suggest clan descriptions
- Format hiscores announcements

**What code does:**
- Stores profile data
- Enforces character limits
- Filters inappropriate content
- Displays profiles

**Applies to docs:** Account Management, Character Overview, Clan System

---

## Features That DO NOT Get AI (Score 0-2)

These are the bulk of the game. Every formula, every calculation, every state change.

| System | Why no AI |
|--------|-----------|
| XP formulas | Must be exact (OSRS: floor(sum(floor(x + 300*2^(x/7))/4))) |
| Damage calculation | Accuracy roll, max hit — deterministic |
| Drop tables | Weighted random, must be reproducible |
| Pathfinding | A* algorithm, must be instant |
| Tick system | 600ms heartbeat, zero tolerance for delay |
| Inventory management | Slot math, stack rules |
| Equipment stats | Lookup tables, not generation |
| Economy/GE | Price matching, supply/demand formulas |
| Combat level | 7-variable formula |
| Run energy | Drain/regen formulas based on weight/agility |
| Prayer drain | Points per tick per active prayer |
| Farming growth | Timer + disease chance per stage |
| Construction | Material requirements, level checks |
| Cooking burn rate | Linear interpolation formula |
| Smithing recipes | Input → output mapping |
| Death mechanics | Item value sorting, keep 3 |
| World/server selection | Player count, region routing |
| Tile walkability | Bitmask collision |
| Wall blocking | Edge-based movement checks |
| NPC spawning | Position, timer, respawn logic |
| Skill requirements | Level >= threshold |
| Bank operations | Slot management, stacking |
| Trade system | Two-screen confirmation, item swap |
| Duel arena | Rule enforcement, safe death |
| Bounty hunter | Target matching by combat level |
| Clan permissions | Rank-based access control |
| Agility courses | Obstacle sequence, fail chance formula |
| Slayer tasks | Weighted assignment, streak tracking |
| Quest requirements | Skill/item/quest prerequisite checks |
| Minigame rules | Per-game state machines |

---

## Integration Architecture

```
┌─────────────────────────────────────────────┐
│                 SCAPE ENGINE                 │
│  (deterministic — code handles all logic)   │
│                                             │
│  Tick → Combat → Skills → Economy → State   │
└──────────────────┬──────────────────────────┘
                   │ Context (NPC data, player stats,
                   │          location, quest state)
                   ▼
┌─────────────────────────────────────────────┐
│              AI LAYER (this repo)           │
│  (soft output — text only, never state)    │
│                                             │
│  Dialogue → Lore → Hints → Moderation      │
│  Examine  → Quests → Events → Riddles      │
└──────────────────┬──────────────────────────┘
                   │ Text responses
                   ▼
┌─────────────────────────────────────────────┐
│              DELIVERY (Discord webhook,     │
│              direct API, or cached)          │
└─────────────────────────────────────────────┘
```

### Fallback Chain (every AI feature)

```
1. Live AI response (ideal)
2. Cached AI response (if same context seen before)
3. Templated response (pre-written per NPC role/type)
4. Generic response ("The shopkeeper nods at you.")
```

The game works at level 4. Each level above adds flavor, not functionality.

---

## Implementation Priority

| Priority | Feature | Effort | Impact |
|----------|---------|--------|--------|
| 1 | NPC Dialogue | Medium | Massive — transforms every interaction |
| 2 | Examine Text | Low | High — batch generate, cache forever |
| 3 | Player Help | Low | High — replaces wiki dependency |
| 4 | Lore Generation | Medium | Medium — enriches world |
| 5 | Quest Generation | High | High — but needs human review |
| 6 | Event Narration | Low | Medium — flavor for events |
| 7 | Chat Moderation | Medium | Medium — safety |
| 8 | Treasure Trail Riddles | Low | Low — niche content |
| 9 | Achievement Descriptions | Low | Low — one-time generation |
| 10 | Pet Personality | Low | Low — flavor |
| 11 | Music Descriptions | Low | Low — flavor |
| 12 | Player Bio Help | Low | Low — optional |

---

## Delivery Methods

| Method | Latency | Cost | Best for |
|--------|---------|------|----------|
| Discord webhook | 1-3s | Free (bot) | NPC dialogue, moderation |
| Claude API (Sonnet) | 1-2s | ~$0.001/turn | Live dialogue, help |
| Claude API (Haiku) | <1s | ~$0.0003/turn | Moderation, simple responses |
| Ollama (local) | 1-5s | Free | Development, testing |
| Batch generation | Offline | Pennies | Examine text, lore, descriptions |
| Cached responses | Instant | Free | Repeated contexts |

---

## Design Philosophy Reference

Analysis and transcripts from key videos that define what makes RuneScape *RuneScape* — and what our AI layer must protect.

- [Design Philosophy Analysis](docs/design-philosophy-analysis.md) — cross-video analysis of core principles and AI implications
- [Mod Kieren: A Golden Age and Balancing New Content](docs/transcripts/a-golden-age-and-balancing-new-content-in-osrs-mod-kieren.md) — OSRS Design Director on preservation vs. innovation
- [TheoryWise: Why Runescape's Grinding Works](docs/transcripts/why-runescapes-grinding-works.md) — why players invest thousands of hours and what makes it satisfying
- [Marstead: RuneScape is Awesome, And Here's Why](docs/transcripts/runescape-is-awesome-and-heres-why.md) — 3.5-hour deep analysis of RuneScape's unique design

---

## Links

- [Build Your Own Scape](https://github.com/1-Future/build-your-own-scape) — 89 design docs, 832 plugins
- [ScapeAPI](https://github.com/1-Future/ScapeAPI) — command-based game engine
- [AI Qualification Framework](https://github.com/1-Future/ai-qualification) — the scoring methodology
- [Game2Tools+](https://github.com/1-Future/game2tools-plus) — the development pipeline
