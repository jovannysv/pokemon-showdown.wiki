# Requirements and Use Cases

## Part 1: Requirements (FURPS+)

### Functional

The server must resolve a full Pokémon battle turn by turn, applying every ability, item, move, and status effect in the correct order. Battle actions are collected into an action queue, sorted by order → priority → speed with ties broken by Fischer-Yates, then executed one at a time; this loop is described in the header comment of `sim/battle-queue.ts` (lines 5–12) and implemented by the `Battle` class in `sim/battle.ts`. Effects are applied through the event dispatch method `Battle.runEvent()` (`sim/battle.ts:758`), which fires a named event at every active ability, item, and condition. The content those events operate on lives in `data/abilities.ts`, `data/moves.ts`, and `data/items.ts`.

**Evidence:** `sim/battle-queue.ts:5-12`, `sim/battle.ts:758`, `data/abilities.ts`, plus behavioral tests such as `test/sim/abilities/intimidate.js`.

### Usability

Every user-facing command must ship with its own help text, and user-facing strings must be translatable. The chat command table follows a strict convention where a command `foo` is paired with a `foohelp` entry — for example `searchhelp` (`server/chat-commands/core.ts:1499`), `challengehelp` (line 1537), and `battlehelp` (line 264) — so that `/help [command]` always has something to return. Separately, user-facing messages are wrapped in the `this.TL` translation template tag (e.g. `server/chat-commands/core.ts:1519`, `1522`, `1528`), which resolves against the language files loaded at startup.

**Evidence:** the `*help` entries throughout `server/chat-commands/core.ts`; `this.TL` usage at `server/chat-commands/core.ts:1519-1534`.

### Reliability

The simulator must be deterministic so that a finished battle can be replayed and reproduced exactly, and the server must survive and record crashes rather than failing silently. Determinism is provided by `PRNG` in `sim/prng.ts`, whose header comment states that reproducing the on-cartridge RNG "makes it possible to record an 'input log' (a seed + initial teams + move/switch decisions) and 'replay' a simulation to get the same result" (`sim/prng.ts:7-10`). Crash handling is centralized in `crashlogger()` (`lib/crashlogger.ts:39`), which appends failures to `logs/errors.txt` and optionally emails operators, throttled to one message per five minutes (`CRASH_EMAIL_THROTTLE`, line 14). Battles that stall are also resolved rather than left hanging: `RoomBattleTimer` (`server/room-battle.ts:163`) forces a loss or a default choice when a player's clock reaches zero.

**Evidence:** `sim/prng.ts:7-10`, `lib/crashlogger.ts:14,39`, `server/room-battle.ts:65-86`.

### Performance

The server must remain responsive under heavy concurrent load, which it achieves by isolating expensive work in child processes and by hard-capping per-user resource use. Battle simulation and team validation each run in their own pools of worker processes, spawned through `lib/process-manager.ts` — see `PM.spawn(processCount['simulator'] ?? 1)` (`server/room-battle.ts:1369`) and `PM.spawn(processCount['validator'] ?? 1)` (`server/team-validator-async.ts:109`) — so a slow simulation never blocks the main chat process. The caps are explicit and their popup text names load as the reason: users are "limited to 5 games at the same time" (`Monitor.countConcurrentBattle`, `server/monitor.ts:243-248`) and to "12 battles and team validations every 3 minutes" (`Monitor.countPrepBattle`, `server/monitor.ts:231-238`). Matchmaking also trades match quality for latency, widening the acceptable Elo gap by 1 point every 0.3 seconds up to a ceiling of 600 (`server/ladders.ts:362-364`).

**Evidence:** `server/monitor.ts:231-248`, `server/room-battle.ts:1368-1369`, `server/team-validator-async.ts:109`, `server/ladders.ts:362-364`.

### Supportability

The system must be reconfigurable without code edits, extensible to new game generations without modifying the engine, and translatable into new languages by adding files. Configuration is externalized in `config/config-example.js` and loaded by `server/config-loader.ts`; format and tier definitions live in `config/formats.ts`, so banning a Pokémon is a data change, not a code change. Generation differences are handled by the mod system: `Dex.mod()` and `Dex.forFormat()` (`sim/dex.ts:179-192`) lazily construct a `ModdedDex` that overlays generation-specific data from `data/mods/` on top of the base data, rather than branching inside the engine. Internationalization is file-driven — `Chat.loadTranslations()` (`server/chat.ts:1864`) walks the `translations/` directory and registers each language it finds into `Chat.languages`, so adding a language requires no code change.

**Evidence:** `config/config-example.js`, `config/formats.ts`, `sim/dex.ts:179-192`, `data/mods/`, `server/chat.ts:1864-1910`, `translations/`.

### The Plus (constraints, interfaces, packaging, licensing)

The project carries several hard constraints. It requires Node.js 16 or newer (`"engines": { "node": ">=16.0.0" }`, `package.json:31-33`) and is published as an npm package with the simulator as its entry point (`"main": "dist/sim/index.js"`, `"bin": "./pokemon-showdown"`). It is MIT licensed (`package.json:67`). It depends on external systems: an authentication service reached over HTTP at `${this.uri}action.php` (`server/loginserver.ts:132`), a relational database through either `mysql2` or `better-sqlite3` (`package.json` dependencies; `lib/database.ts`, `databases/`), and WebSocket transport via `sockjs`. Finally, the build pipeline is a constraint in itself: `npm test` is gated by `pretest` (ESLint) and `posttest` (TypeScript compilation), so code that does not lint or typecheck cannot pass tests (`package.json:43-47`).

**Evidence:** `package.json:7-13,31-33,43-47,67`, `server/loginserver.ts:132`, `lib/database.ts`.

---

## Part 2: Actors

**Primary actor — Player.** A person connected to the server through a Pokémon Showdown client who wants to find opponents and play battles; represented in code by the `User` class in `server/users.ts` and reached through a `Connection`.

**Supporting actor — Login Server.** An external HTTP authentication and ladder-persistence service that the server calls out to at `${Config.loginserver}action.php` to verify user identities and record ladder results; wrapped by `LoginServerInstance` in `server/loginserver.ts:34` and used by `LadderStore` in `server/ladders-remote.ts`.

**Offstage actor — Staff Auditor.** A senior staff member or server operator who never participates in a given battle or chat exchange but requires that every punishment be permanently recorded and reviewable afterward; their interest is served by the `Modlog` class (`server/modlog/index.ts:97`), which persists entries via `writeSQL()` (line 206), and by the crash log at `logs/errors.txt`.

---

## Part 3: Brief Use Cases

**Play a Ranked Ladder Battle.** A Player chooses a competitive format and asks the server to find them an opponent. The server validates their team against the format's rules and looks up their current rating, then places them in a matchmaking pool. When an opponent of comparable rating becomes available, the server creates a battle room, both players submit move and switch decisions turn by turn until one side wins, and the server adjusts both players' Elo ratings to reflect the result. Implemented in `server/chat-commands/core.ts` (`search`, line 1480), `server/ladders.ts` (`Ladder.searchBattle`, line 311), `server/room-battle.ts` (`RoomBattle`, line 501), and `server/ladders-local.ts` (`LadderStore.updateRating`, line 189).

**Challenge a Specific Player to a Battle.** A Player wants to battle one particular opponent rather than a random one from the ladder. They issue a direct challenge naming the opponent and the format; the server checks that the challenge is permitted, validates the challenger's team, and delivers the challenge to the target. If the target accepts, their own team is validated and the server opens a battle room containing exactly those two players. Implemented in `server/chat-commands/core.ts` (`challenge`, line 1516; `accept`, line 1617), `server/ladders.ts` (`makeChallenge`, line 151; `acceptChallenge`, line 217), and `server/ladders-challenges.ts` (`BattleChallenge`, line 66).

**Lock a Rule-Breaking User.** A Staff Moderator observes a user breaking the rules and removes that user's ability to talk across the server. The moderator issues a lock naming the user and a reason; the server verifies the moderator's authority, applies the punishment to the user and to any alternate accounts sharing their identity, records the action in the permanent global modlog, announces it publicly in the room, hides the offender's recent messages, and notifies the offending user with the reason and a button to appeal. Implemented in `server/chat-commands/moderation.ts` (`lock`, line 866), `server/punishments.ts` (`Punishments.lock`), and `server/modlog/index.ts` (`Modlog`, line 97).

---

## Part 4: Fully-Dressed Use Cases

### Use Case 1: Play a Ranked Ladder Battle

**Primary Actor:** Player

**Stakeholders and Interests:**
- *Player* — wants a fair opponent near their skill level, a reasonable wait, and a rating that accurately reflects the result.
- *Opponent* — wants the same, and wants the match to be against a legal team.
- *Login Server (supporting)* — needs the finished result reported so the persistent ladder stays correct.
- *Server operator* — wants matchmaking and simulation to stay within resource limits under load.
- *Format council (offstage)* — wants the format's bans and clauses enforced on every team without exception.

**Preconditions:** The Player is connected and has chosen a username; a team is stored in `user.battleSettings.team`; the requested format exists and has `searchShow` enabled; the server is not in lockdown.

**Success Guarantee:** A battle room exists containing both players, the battle runs to a win condition, and both players' Elo ratings are recalculated and stored via `LadderStore.updateRating()`.

**Main Success Scenario:**
1. Player requests a ladder battle in a chosen format (`/search [format]`).
2. System confirms the Player meets any rank requirement for laddering and passes the request to the format's matchmaker.
3. System validates the Player's team against the format and retrieves the Player's current rating for that format, in parallel.
4. System creates a search record and informs the Player's client that a search is active (`|updatesearch|`).
5. System identifies another searching Player whose rating falls within the current acceptable range and who is not on the same IP address.
6. System creates a battle room, starts a simulator process for the battle, and places both Players in the room.
7. System sends each Player a request for their decision for the current turn.
8. Player submits a move or switch choice, which the System forwards to the simulator.
9. System resolves the turn once both Players have chosen and streams the result to both Players.
10. Steps 7–9 repeat until a win condition is reached.
11. System recalculates both Players' Elo ratings from the result and stores them.

**Extensions:**

- **2a. The server is restarting or under attack (lockdown):**
  1. System shows the Player a popup stating that battles are unavailable, and the search is abandoned. (`server/ladders.ts:42-49`)
- **2b. The Player is currently battle-banned:**
  1. System shows a popup stating they are barred from starting new games until the ban expires; the search is abandoned. (`server/ladders.ts:50-53`)
- **2c. The Player already has 5 games running, or has started more than 12 battles/validations in the last 3 minutes:**
  1. System shows a popup naming the limit and the search is abandoned. (`server/monitor.ts:231-248`)
- **3a. The team is illegal for the format:**
  1. System returns the list of specific validation problems in a popup and no search is created. (`server/ladders.ts:127-133`)
- **3b. A Pokémon's nickname is filtered, or the Player's Unown spell out a banned word:**
  1. System rejects the team with the reason and no search is created. (`server/ladders.ts:82-105`)
- **5a. No opponent is within the acceptable rating range:**
  1. System keeps the Player in the pool and widens the acceptable rating gap by 1 point every 0.3 seconds, up to a maximum gap of 600, retrying until a match is found or the Player cancels. (`server/ladders.ts:355-364`)
- **8a. The Player's choice arrives after the next turn has already begun (stale request id):**
  1. System rejects the choice with `|error|[Invalid choice] Sorry, too late to make a different move; the next turn has already started` and keeps the already-submitted choice. (`server/room-battle.ts:631-635`)
- **8b. The Player's turn timer reaches zero:**
  1. System either forces a default choice or awards the loss to the opponent, depending on the format. (`server/room-battle.ts:77-86`, `452`)

**Special Requirements:**
- Matchmaking starts with a rating window of 100 points (50 for OU and Random Battle) and widens over time as described in 5a.
- In a ladder battle each Player starts with a 210-second total clock and a per-turn clock capped at 150 seconds; both tick down in 5-second intervals, and the total clock regains 10 seconds per turn up to its starting value. (`server/room-battle.ts:65-86`)
- Team validation runs in a separate process pool so it cannot block the main server process.

**Implemented in:** `server/chat-commands/core.ts:1480` (`search`); `server/ladders.ts:36` (`Ladder.prepBattle`), `:311` (`searchBattle`), `:332` (`matchmakingOK`), `:376` (`addSearch`), `:473` (`Rooms.createBattle`); `server/team-validator-async.ts:46` (`TeamValidatorAsync`); `sim/team-validator.ts:334` (`TeamValidator`); `server/room-battle.ts:501` (`RoomBattle`), `:617` (`choose`), `:163` (`RoomBattleTimer`); `sim/battle.ts` (`Battle`); `server/ladders-local.ts:189` (`LadderStore.updateRating`).

---

### Use Case 2: Challenge a Specific Player to a Battle

**Primary Actor:** Player (challenger)

**Stakeholders and Interests:**
- *Challenger* — wants to battle one specific opponent in a format of their choosing.
- *Target Player* — wants to see who is challenging them and in what format before committing, and wants the right to decline.
- *Server operator* — wants challenges not to become a harassment channel for punished users.

**Preconditions:** Both Players are connected; the challenger has chosen a username; the challenger is not battle-banned; the requested format exists.

**Success Guarantee:** A private battle room exists containing exactly the challenger and the target, both teams having been validated for the format.

**Main Success Scenario:**
1. Challenger issues a challenge naming the target Player and the format.
2. System resolves the target username to a connected user and confirms the challenger is permitted to challenge.
3. System validates the challenger's team for the format and produces a ready-to-battle record.
4. System stores the challenge against the target and notifies the target's client, offering an accept option.
5. Target Player accepts the challenge.
6. System validates the target's team for the same format.
7. System creates a battle room for the two Players and places both in it.

**Extensions:**

- **2a. The named user is not online:**
  1. System replies with a popup, `The user '[name]' was not found.`, and no challenge is created. (`server/chat-commands/core.ts:1518-1520`)
- **2b. The challenger is locked but the target is not:**
  1. System refuses with a popup explaining that a locked user cannot challenge unlocked users and suggesting the target challenge them instead. (`server/chat-commands/core.ts:1521-1523`)
- **2c. The challenger is battle-banned, or has not chosen a username:**
  1. System refuses with the corresponding popup and no challenge is created. (`server/chat-commands/core.ts:1524-1529`)
- **3a. The challenger's team is illegal for the format:**
  1. System returns the validation problems in a popup and no challenge is created. (`server/ladders.ts:127-133` via `prepBattle`)
- **6a. The target's team is illegal for the format:**
  1. System returns the validation problems to the target and the battle room is not created; the challenge is discarded.
- **5a. The challenger disconnects or cancels before the target accepts:**
  1. System removes the pending challenge and notifies the target that it is no longer available. (`server/users.ts:1401`, `server/ladders-challenges.ts`)

**Implemented in:** `server/chat-commands/core.ts:1516` (`challenge`), `:1617` (`accept`); `server/ladders.ts:151` (`makeChallenge`), `:189`, `:217` (`acceptChallenge`), `:36` (`prepBattle`); `server/ladders-challenges.ts:66` (`BattleChallenge`), `:107` (`Challenges`), `:185` (`accept`).

---

### Use Case 3: Lock a Rule-Breaking User

**Primary Actor:** Staff Moderator

**Stakeholders and Interests:**
- *Staff Moderator* — wants to stop the disruption immediately and have the action recorded under their name.
- *Other users in the room* — want the offending messages removed and the disruption to end.
- *Locked user* — wants to know why they were punished and to have a route to appeal.
- *Staff Auditor (offstage)* — wants a permanent, searchable record of who was punished, by whom, and for what reason.

**Preconditions:** The Moderator is connected and holds at least the `lock` permission; the command is issued with a target username.

**Success Guarantee:** The target and their known alternate accounts are locked, a global modlog entry is written, the action is announced publicly, and the target is notified with the reason and an appeal option.

**Main Success Scenario:**
1. Moderator issues a lock naming the target user and a reason.
2. System resolves the target username to a user or to an existing punishment record.
3. System confirms the reason is within the maximum length and that the Moderator holds the required permission.
4. System applies the lock to the target and to all alternate accounts associated with them.
5. System writes a global modlog entry recording the action, the target, and the private reason.
6. System announces the lock publicly in the room, including the public reason.
7. System hides the offending user's recent messages in the room.
8. System sends the locked user a popup containing the reason and an "Appeal your punishment" button.

**Extensions:**

- **1a. No target is supplied:**
  1. System responds with the help text for the command instead of taking action. (`server/chat-commands/moderation.ts:871-874`)
- **2a. The username does not match a connected user and has no punishment history:**
  1. System raises an error telling the Moderator to use `/forcelock` if they intend to punish the name anyway; no lock is applied. (`server/chat-commands/moderation.ts:879-883`)
- **3a. The reason exceeds the maximum length:**
  1. System raises an error naming the character limit; no lock is applied. (`server/chat-commands/moderation.ts:884-886`)
- **3b. The Moderator lacks the required permission:**
  1. `checkCan` rejects the command and no lock is applied. (`server/chat-commands/moderation.ts:887-888`)
- **4a. The target is a trusted user:**
  1. System refuses and instructs the Moderator to use `/forcelock` if they are certain.
  2. If forced, System demotes the trusted user, logs the demotion to the crisis monitor, and writes a `CRISISDEMOTE` modlog entry before proceeding. (`server/chat-commands/moderation.ts:904-914`)
- **4b. The target is already locked and this is not a week- or month-lock:**
  1. System posts a private staff note that the user was already locked and takes no further action. (`server/chat-commands/moderation.ts:896-898`)
- **4c. The target's IP is a known shared IP:**
  1. System applies the lock to the account only, leaving alternate accounts on that IP untouched. (`server/chat-commands/moderation.ts:923`)

**Special Requirements:**
- `/weeklock` and `/monthlock` are aliases of the same operation with fixed durations of 7 and 30 days; a month-lock additionally requires the `rangeban` permission. (`server/chat-commands/moderation.ts:888,919`)
- Modlog entries are persisted to SQL and are never deleted by this operation.

**Implemented in:** `server/chat-commands/moderation.ts:866` (`lock`); `server/punishments.ts` (`Punishments.lock`, `Punishments.isSharedIp`); `server/modlog/index.ts:97` (`Modlog`), `:206` (`writeSQL`); `server/chat.ts:589` (`CommandContext`, providing `checkCan`, `globalModlog`, `addGlobalModAction`).

---
## Part 5: Use Case Diagram
<img width="611" height="380" alt="image" src="https://github.com/user-attachments/assets/42e1a2aa-8ac4-49b8-97a9-60f0110a9776" />



## Verification Notes (for the AI Use Log)

Every file path, line number, class name, and quoted message above was read directly from this repository before being written down. Specifically confirmed by reading the source:

| Claim | Verified at |
|---|---|
| `search` command exists and calls `searchBattle` | `server/chat-commands/core.ts:1480-1497` |
| `prepBattle` validates team and fetches rating in parallel | `server/ladders.ts:109-112` |
| Rating window widens over time, capped at 600 | `server/ladders.ts:355-364` |
| Concurrent-game and prep-rate caps with exact popup wording | `server/monitor.ts:231-248` |
| `choose` writes to the simulator stream; stale-rqid error text | `server/room-battle.ts:617-640` |
| Timer values (210s total, 150s turn, 5s tick, +10/turn) | `server/room-battle.ts:65-86` |
| `challenge` guard conditions and popup text | `server/chat-commands/core.ts:1516-1535` |
| `makeChallenge` / `acceptChallenge` | `server/ladders.ts:151,217` |
| `lock` flow, force-lock, crisis demote, shared IP | `server/chat-commands/moderation.ts:866-960` |
| Login server HTTP endpoint | `server/loginserver.ts:34,132` |
| PRNG determinism / input log replay | `sim/prng.ts:7-10` |
| Translations loaded from `translations/` at runtime | `server/chat.ts:1864-1910` |
| Node version, license, packaging, test pipeline | `package.json:31-33,43-47,67` |

No feature described in this document was assumed from general knowledge of Pokémon Showdown.
