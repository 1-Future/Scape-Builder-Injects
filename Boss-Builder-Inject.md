# Boss Builder Inject

Feed this to AI when designing boss encounters in the Scape builder. This document defines what makes boss fights engaging for humans and challenging for RL agents, based on analysis of the best combat content ever designed.

## Core Principle: The Combat Puzzle

A boss fight is a combat puzzle. It is fun when every tick presents a decision with no perfect answer — only tradeoffs. The player must constantly prioritize between conflicting threats under time pressure.

Prayer switching alone is not a puzzle. It's pattern matching. An RL agent solves it in one episode. A human solves it in ten minutes.

The puzzle emerges when **multiple threats demand different responses simultaneously** and the player can only do one thing per tick.

## The Blitz Principle

Chess and blitz chess have the same rules, same pieces, same strategy. But time compression transforms the experience. In standard chess you calculate 10 moves deep. In blitz you rely on pattern recognition and instinct. The mistakes you make under time pressure create the drama. And you always feel like there's room to do it cleaner.

This maps directly to boss design:
- **Phase 1 at 5-tick attack speed** = standard chess. You can think, plan, react deliberately.
- **Phase 3 at 3-tick speed with adds** = blitz. Same mechanics, same rules, but now you're acting on instinct because there's no time to calculate.
- **Enrage at 2-tick speed** = bullet chess. Pure pattern recognition. One mistake and it's over.

The complexity doesn't increase — the time to process it shrinks. This is why players run the same boss hundreds of times. They KNOW they can do it cleaner. The skill ceiling is always visible but never quite reached.

When designing boss phases, don't just add new mechanics for later phases — **compress the decision window**. Same puzzle, less time. That's what creates the rush.

---

## What Makes Great Bosses Great

### Sol Heredit (Fortis Colosseum)

**Why it's fun:** Every run is different because of the modifier system. Before the boss, you pick modifiers across 11 waves that compound — Doom (die after 5 hits) + Frailty (40% less HP) creates a completely different fight than Bees (persistent chasers) + Solarflare (orbiting hazard that disables prayers). The boss itself has a pattern state machine — it remembers its previous attacks across phase transitions, so you're not just reacting, you're **predicting** based on sequence history. The dodge positions for Spear 1 vs Spear 2 are different tiles. Predicting wrong costs 45 damage.

**Key design patterns:**
- **Perfect parry risk-reward.** Grapple attack gives 4 ticks to respond. Click early = safe. Click on the LAST tick = guaranteed max hit on your next attack. A skill gradient, not binary pass/fail.
- **Shrinking arena.** Each phase transition spawns permanent molten sand. Dodge patterns that worked in Phase 1 may be physically impossible by Phase 4. Forces adaptation.
- **Rotating crystal as independent threat.** An orbiting hazard on its own timer overlapping with the boss's attack patterns. Two spatial puzzles simultaneously.
- **Enrage as blitz mode.** At 10% HP, molten sand spawns every 3 ticks on random tiles. Lasers fire with less reaction time. A DPS race where the arena is actively trying to kill you.

**What to steal:** Modifier systems that make each attempt different. Attack state machines that reward prediction over reaction. Shrinking safe space that forces mid-fight adaptation. Risk-reward timing windows with skill gradients.

### TzKal-Zuk (Inferno)

**Why it's fun:** The moving shield creates a spatial constraint that every other decision is relative to. "Can I tag that healer and get back behind the shield in time?" is a calculation you make every few seconds. The 68 waves before Zuk are a curriculum — each wave teaches a mechanic that Zuk combines into a final exam.

**Key design patterns:**
- **Moving cover as spatial anchor.** The shield moves on a cycle. You track its position while attacking, switching prayers, and managing adds. Every action has a spatial cost.
- **Minion triage.** Ranger+mager pairs attack the shield unless you aggro them. Aggroing means taking damage from minions while staying behind a moving shield while DPSing the boss. Kill order matters.
- **Jad convergence.** At 480 HP, you prayer-switch a Jad + track the moving shield + handle Zuk's attacks. Three independent threat timers simultaneously.
- **Healer race as blitz trigger.** At 240 HP, Zuk enrages to 1.8-second attacks. Four healers spawn. Tag all four while dodging triple-speed attacks behind a moving shield. Same mechanics, compressed time.
- **Pillar investment across the full run.** Every pillar saved in waves 1-66 gives you options later. A slow-burn resource game spanning 60-90 minutes.

**What to steal:** Moving safe zones that force constant repositioning. Minions that compete for attention with the boss. Content that teaches mechanics incrementally before combining them. Enrage as time compression, not just bigger numbers.

### Verzik Vitur (Theatre of Blood)

**Why it's fun:** Three completely distinct phases. Phase 2 is a multi-mechanic gauntlet — urnbombs, lightning balls bouncing between players, purple crabs that heal the boss unless poisoned, nylocas that self-destruct. All overlapping. Phase 3 adds tornadoes that chase individual players (getting hit heals the boss), webs that bind you (teammates must free you), yellow safe tiles where only ONE player fits, and a green ball that must bounce through every team member or the target takes 74% max HP.

**Key design patterns:**
- **Lightning ball as team geometry.** Players must be spread (avoid stacking AoE) but within bounce range (pass the ball). Spacing IS the mechanic.
- **Purple crab as preparation test.** Only dies properly to poison weapons. A strategic decision made BEFORE the fight.
- **Yellow pools as spatial scramble.** One safe tile per person. Getting there requires navigating webs, nylocas, and attacks. A positioning puzzle with a hard timer.
- **Tornado kiting + DPS tradeoff.** Melee range = more DPS but tornado risk. Range = safer but slower kill. Low HP reduces tornado healing for the boss but puts you at risk. Every position has consequences.
- **Green ball as trust mechanic.** Every player must participate. One person failing kills another.

**What to steal:** Mechanics requiring team coordination. Pre-fight gear decisions that affect in-fight mechanics. Punishment mechanics that heal the boss (mistakes extend the fight). Multiple simultaneous mechanics requiring different spatial responses.

### Great Olm (Chambers of Xeric)

**Why it's fun:** The head-turning mechanic is unique — Olm can only attack where his head faces, and you control where it faces by choosing where to stand. Skilled players make him skip attacks entirely through pure positioning. Solo "Perfect Olm" means zero avoidable damage through spatial execution alone. Not a gear check.

**Key design patterns:**
- **Active aggro manipulation.** You don't react to where Olm attacks — you CHOOSE where he attacks by controlling where you stand. Transforms combat from reactive to proactive.
- **Acid pathing as future-state management.** During acid drip, where you run creates tomorrow's hazards. You're managing present AND future arena state simultaneously.
- **Hand damage sequencing.** Wrong order causes auto-healing or defensive clenching. You must understand the state machine.
- **Lightning as cascading failure.** Getting hit strips prayers AND binds you. One mistake cascades into multiple unprotected hits. Punishes autopilot.
- **Final phase as full overlap.** Both hands destroyed. Head fires ALL mechanics from BOTH hands simultaneously. Same mechanics, maximum overlap, compressed timing.

**What to steal:** Mechanics where the player controls boss behavior through positioning. Ground hazards created by the player's own movement. Damage sequencing puzzles. Final phases that overlay all previous mechanics simultaneously.

---

## What Makes Bad Encounters Bad

### Nylocas Room (ToB Spider Room)

**Why it's not fun:** The decision is color matching. Grey = melee, green = ranged, blue = magic. No positioning puzzle, no priority system, no timing mechanic. The challenge is clicking fast enough, not thinking. The boss changes color every 6 seconds — watch and switch. Purely reactive with zero prediction, zero spatial dimension, zero tradeoffs.

**The anti-pattern:** When the only variable is reaction speed to a single stimulus, it's a reflex test, not a combat puzzle.

### Pestilent Bloat (ToB Gargoyle Room)

**Why it's not fun:** Binary state — Bloat walks (hide) or stops (DPS). One threat at a time, alternating. Pattern memorization with no adaptation: run 1 and run 100 are identical. No team coordination — everyone does the same thing independently.

**The anti-pattern:** When you solve the encounter once and it never changes, there's no mastery curve. Difficulty from execution of a known solution rather than ongoing decision-making.

### The Common Thread

Both test **execution of a known solution** rather than **ongoing decision-making under overlapping pressure**. Once you know "kill the right color" or "hide when it walks," there is no remaining puzzle.

---

## Design Principles

### 1. No Single Optimal Action
Every tick should have at least two reasonable actions with different risk/reward profiles. If the player can always do the same thing, it's not a puzzle.

### 2. Spatial Decisions Matter
Position should change what threats you face. Tile A blocks threat X but exposes to Y. Pillars, cover, and terrain are the puzzle board.

### 3. Time Compression Creates the Rush (Blitz Principle)
Don't add mechanics for later phases — compress the decision window. Same puzzle, less time. Phase 1 teaches. Phase 3 is blitz. Enrage is bullet chess.

### 4. Threats That Interact
Individual threats should be manageable alone. Difficulty comes from interaction — adds heal the boss, AoE pushes you away from adds, prayer switching conflicts with positioning.

### 5. Mistakes Extend the Fight
Best punishment mechanics heal the boss or waste resources. Verzik tornadoes heal her. Olm right hand heals from your attacks. Mistakes make the fight longer, draining more supplies, making future mistakes more likely. Compounding pressure.

### 6. Pillars Are the Board Game
LoS blockers turn combat into a spatial board game. Player chooses which threat to pillar, which to pray. Losing pillars removes options. Protecting pillars competes with killing the boss.

### 7. Curriculum Before the Final Exam
Teach mechanics individually, then layer them. The Inferno's 68 waves each teach one thing. Sol's 11 waves each introduce a threat. The boss combines everything. Don't drop players into max complexity.

### 8. Variation Across Attempts
If every attempt is identical, mastery plateaus. Sources: modifier systems (Sol Heredit), team composition (Verzik), supply state (Zuk), scaling (Olm), arena degradation (pillar health, molten sand).

### 9. The Mastery Gradient
Binary pass/fail has no depth. Design so that first clear and 100th clear feel different. Perfect parry timing, 4:1 Olm ratios, zero damage taken runs, glory scores. Always room to do it cleaner.

---

## RL Difficulty Test

If an RL agent with max stats kills the boss on episode 1 with 0 damage, it's not a combat puzzle. It's a stat check.

A well-designed combat puzzle should:
- Take the agent hundreds of episodes to clear consistently
- Show emergent strategies in training metrics
- Still occasionally kill a trained agent
- Have a visible learning curve, not a cliff

---

## Builder Tab Connections

A combat puzzle isn't built in one tab. It's the interaction between:

- **Bosses** — Phases, HP thresholds, mechanic triggers, attack state machines
- **Monsters** — Adds with different styles, AI behaviors, heal/shield mechanics
- **Items** — Supply limits creating resource pressure
- **Equipment** — Gear tradeoffs (tank = slow kill, DPS = fragile)
- **Event Triggers** — Phase transitions, environmental changes, arena degradation
- **Locations** — Arena layout, pillar positions, tile properties, shrinking safe space

The builder makes each individually. This framework defines how they combine.

---

## Quick Reference

| Quality | Great Bosses | Boring Encounters |
|---|---|---|
| Threat simultaneity | Multiple independent timers overlapping | One threat at a time |
| Decision type | Prediction + tradeoff | Reaction only |
| Spatial dimension | Movement IS the mechanic | Movement is binary |
| Time compression | Phases speed up (blitz principle) | Same speed throughout |
| Mastery gradient | Always room to do it cleaner | Binary pass/fail |
| Variation | Different every attempt | Identical once learned |
| Mistake punishment | Extends fight / heals boss | Flat damage |
| Team coordination | Roles, passing, geometry | Everyone independent |
