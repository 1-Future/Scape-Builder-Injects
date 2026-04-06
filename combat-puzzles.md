# Combat Puzzles

A framework for designing boss encounters that are engaging for humans and challenging for RL agents. Feed this to AI when designing bosses, raids, or any combat content in the Scape builder.

## Core Principle

A boss fight is a combat puzzle. The fight is fun when every tick presents a decision with no perfect answer — only tradeoffs. The player (or RL agent) must constantly prioritize between conflicting threats under time pressure.

Prayer switching alone is not a puzzle. It's just pattern matching — see magic projectile, click pray mage. An RL agent solves this in one episode. A human solves this in ten minutes.

The puzzle emerges when **multiple threats demand different responses simultaneously** and the player can only do one thing per tick.

## The Inferno Formula

The Inferno is the gold standard. Here's why it works:

**Overlapping threats with conflicting prayers.** A mager attacks from the north (pray mage). A ranger attacks from the east (pray range). Both projectiles land on the same tick. You can only pray against one. Which do you block with prayer? Which do you block with a pillar?

**Spatial pressure.** The correct position depends on what's alive. Pillar blocks line of sight from one direction but not another. Moving to block the mager exposes you to the ranger. Standing still means nibblers destroy your pillar. Every tile is a tradeoff.

**Resource drain as a clock.** Brews heal HP but drain stats. Restores fix prayer but use inventory space. You can't bring infinite supplies. This creates urgency — you can't play perfectly safe forever, you need to kill things efficiently or you run out.

**Escalating complexity.** Early waves teach individual mechanics. Later waves combine them. By wave 63 you're dealing with every mob type simultaneously. The learning curve is the content.

## Design Principles

### 1. No Single Optimal Action

If the player can always do the same thing and win, it's not a puzzle. Every tick should have at least two reasonable actions with different risk/reward profiles.

Bad: Boss attacks with magic every time. Player prays mage and AFKs.
Good: Boss alternates magic and ranged unpredictably. Player must react to each attack.
Better: Boss and 2 adds attack with different styles on overlapping timers. Player must prioritize.

### 2. Spatial Decisions Matter

The player's position should change what threats they face. Standing in tile A blocks threat X but exposes to threat Y. Pillars, walls, and terrain create the puzzle board.

- Pillars that block line of sight (force positioning choices)
- AoE zones that deny tiles temporarily
- Adds that attack from different directions
- Boss abilities that target areas, not just the player

### 3. Time Pressure Per Tick

The player has 0.6 seconds per tick. They can move OR switch prayer OR eat — not all three. Mechanics should create situations where the player wants to do 2-3 things but can only do 1.

- Projectile about to land (switch prayer?) while HP is low (eat?) while standing in AoE (move?)
- This is where skill expression lives

### 4. Threats That Interact

Individual threats should be manageable alone. The difficulty comes from their interaction.

- Crystallite adds are easy to kill. But they heal the boss.
- AoE ground slam is easy to dodge. But it pushes you away from the adds you need to kill.
- Prayer switching is straightforward. But doing it while managing adds, position, and supplies is the puzzle.

### 5. Pillars Are the Board Game

Pillars (or any LoS blockers) turn combat into a spatial board game. Without pillars, combat is just "pray correctly and eat." With pillars:

- Player chooses which threat to pillar and which to pray against
- Losing a pillar removes options (escalating difficulty)
- Protecting pillars is a competing objective against killing the boss
- Different pillar positions create different safe tiles for different threat combinations

### 6. Destructible Environment

If the arena never changes, the optimal position is static. Destructible pillars, changing terrain, or shifting safe zones force the player to adapt their spatial strategy mid-fight.

## RL Difficulty Test

If an RL agent with max stats and best gear kills the boss on its first episode with 0 damage taken, the boss is not a combat puzzle. It's a stat check.

A well-designed combat puzzle should:
- Take the RL agent hundreds of episodes to solve consistently
- Show emergent strategies (pillar usage, add prioritization, prayer timing)
- Have a visible learning curve in the training metrics
- Still occasionally kill the agent even after training (RNG + decision complexity)

The Inferno RL agent took thousands of episodes to reliably clear wave 35. That's the bar.

## Builder Tab Connections

A combat puzzle isn't built in one tab. It's the interaction between:

- **Bosses** tab: Phases, HP thresholds, mechanic triggers
- **Monsters** tab: Add definitions with different attack styles and AI behaviors
- **Items** tab: Supply limits that create resource pressure
- **Equipment** tab: Gear tradeoffs (tank gear = slow kills, DPS gear = fragile)
- **NPC Personas** tab: Boss dialogue/taunts that telegraph mechanics
- **Event Triggers** tab: Phase transitions, environmental changes
- **Locations** tab: Arena layout, pillar positions, tile properties

The builder makes all of these individually. This framework is about how they combine.

## Example: Redesigning the Crystal Wyrm

Current design (too easy):
- Phase 1: Ranged barrage. Pray range. Stand still.
- Phase 2: AoE + adds. Walk away. Kill adds.
- Phase 3: Random magic/ranged. Prayer switch. Stand still.

Combat puzzle redesign:
- Phase 1: Ranged barrage from boss + magic crystallite adds spawn at pillars. Boss targets player, adds target pillars. Do you kill adds (protect pillars for later) or DPS boss (end phase faster)?
- Phase 2: Boss does AoE ground slam (move or die) + adds heal boss if alive + boss scans prayer (attacks opposite). You need to: move out of AoE, pray correctly against the scan, AND kill adds before they heal. Three objectives, one tick.
- Phase 3: Boss destroys one pillar per 30 ticks. Remaining pillars = remaining safe tiles. Boss alternates magic/ranged with 1-tick tell. Crystallite adds respawn endlessly. DPS race — kill boss before all pillars gone, while prayer switching, while managing adds, while not running out of brews.

Now the RL agent has to learn: pillar management, add prioritization, prayer timing, position optimization, supply conservation, and DPS racing. That's a combat puzzle.
