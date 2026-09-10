# Build Notes

## Prerequisites
- Node.js v24.19.0 and npm 11.17.0 (project's `package.json` declares `"engines": {"node": ">=16.0.0"}`)

## Exact commands in order
```bash
cp config/config-example.js config/config.js
npm install
node build
node pokemon-showdown start
```
## Build time:
npm install: ~34 seconds (245 packages)
node build: ~5 seconds, silent on success

## What went wrong/how it was solved:
npm flagged 26 audit vulnerabilities and refused to run esbuild's postinstall script (npm warn allow-scripts ... esbuild@0.25.0), because it wasn't on npm's allow-scripts allowlist. This looked like it was going to block the build, but it didn't. Node build and the server both worked fine immediately afterward. I was able to confirm the build actually succeeded (dist/ populated, server started, responded 200 on localhost:8000) before worrying further.

The server produced almost no console output during actual use. After the startup banner (Worker 1 now listening on 0.0.0.0:8000), the terminal went completely silent even while I was battling in the browser but nothing indicated the server was doing anything. I assumed something was broken. Reading the source clarified this is intentional: most per-action logging calls in the server are commented out in the codebase (e.g. server/rooms.ts has // console.log('BATTLE START BETWEEN: ...') sitting dead in the code), and the general logger only prints when Config.loglevel is explicitly set, which the default config never does. Thus, a perfectly healthy local server is silent by design after startup.

I wanted to also confirm the server was genuinely mine and not a hosted/public instance, once I couldn't rely on terminal output as a signal. Thus, I verified it four independent ways: the browser's WebSocket connection (DevTools → Network → WS) pointed at ws://localhost:8000, not a public IP; the URL after redirect literally contained localhost (https://localhost.psim.us); only two rooms (lobby, staff) existed and I was the only user online, versus the real site's thousands, and killing the server process in my terminal instantly dropped the browser's connection, proving a direct causal link between my process and what was on screen.

## Documentation accuracy
Inconsistent Node.js version requirement. server/README.md says "Requires Node.js v16+" in one line and "v14.x or later" two paragraphs later; package.json's engines field settles on >=16.0.0. Three different numbers across two files for the same requirement.
The config/config-example.js → config/config.js copy step is not called out as mandatory anywhere prominent. It's mentioned once, in prose, partway down server/README.md — easy to miss, and skipping it isn't a soft failure, it's a hard crash on startup (details on why, below).
Nothing in the docs mentions that the console goes silent during normal operation. A newcomer has no way to know this is expected rather than broken.
The npm install script-approval warning for esbuild isn't mentioned anywhere, despite esbuild being a direct dependency every install will trigger it for.
One thing that was accurate: CONTRIBUTING.md's Windows-specific note that ./pokemon-showdown needs to become node pokemon-showdown on Windows.

# Analysis and Design
## Analysis
Analysis on Pokémon Showdown means investigating what the project will require outside of implementation. In a sense, I'm able to list what I need for my system to do, rather than HOW it will achieve that (in contrast to design). For example, something concrete to investigate during analysis could be that when two people disconnect mid-battle, what should count as a fair resolution: a forced loss, a pause-and-resume, and/or a draw? The results of this investigation could be applicable to all languages outside of what PS is already written in, hence why this would fall under implementation.

## Design
Design on Pokémon Showdown means deciding the concrete mechanism that satisfies whatever policy I investigate during my analysis. As mentioned in the Analysis section, this determines the HOW of my system will achieve something, specific to the implementation. Referring to my question above, the system already HAS decided what it would do during the design. In fact, it has multiple things that are applicable: 
1. There exists an opt-in timer button so that a move has to be made within a certain timespan, else the other user wins by default. This exists within ```timerRequesters``` and ```forcetimer``` (that can be found in index.ts in the server directory for PS).
2. The punishment isn't a tiered policy, but a boolean. ```timeoutAutoChoose``` simply directs how harsh a penalty is within a single on or off flag.
3. The timer isn't able to be altered, as it isn't a Config setting like ```forcetimer```. During design, the timeout's amount of time was already set by the designers.

# Initial Domain Model

```mermaid
classDiagram
    class Player {
        username
        joinDate
    }
    class Team {
        nickname
        generation
    }
    class Pokemon {
        nickname
        level
        ability
        heldItem
    }
    class Species {
        name
        types
        baseStats
    }
    class Move {
        name
        type
        category
    }
    class Format {
        name
        tier
        generation
    }
    class Battle {
        startTime
        endTime
        winner
    }
    class ChatRoom {
        name
        topic
    }
    class LadderRating {
        elo
        wins
        losses
    }

    Player "1" -- "0..*" Team : owns
    Team "1" -- "1..6" Pokemon : fields
    Pokemon "0..*" -- "1" Species : isA
    Pokemon "0..*" -- "1..4" Move : knows
    Battle "1" -- "2" Team : includes
    Battle "1" -- "1" Format : playedUnder
    Player "0..*" -- "0..*" ChatRoom : joins
    Player "1" -- "0..*" LadderRating : holds
    LadderRating "0..*" -- "1" Format : ratingFor
```

# Representational Gap

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
|Species|sim/dex-species.ts:96, ```class Species```, backed by the catalog in ```data/pokedex.ts```|Close: The class holds exactly the domain attributes (name, types, base stats) and there's one canonical place to look.|
|Battle|sim/battle.ts:109 ```class Battle``` (turn order, damage calc, weather — the simulation engine) and separately server/room-battle.ts:501 ```class RoomBattle``` (timers, spectators, chat log, reconnection)|Partial/split: A "battle" is deliberately implemented as two cooperating objects at two different layers (pure simulator vs. server-hosted room). Therefore, it means there is no single class you can point to and say "that's a Battle."|
|Player|Fragmented across server/users.ts:338 ```class User``` (identity/connection), server/room-battle.ts:58 ```class RoomBattlePlayer``` (per-battle role: slot, ```wantsTie```, ```eliminated```), and an external MySQL row touched only through server/ladders-remote.ts:64 (rating) — with owned teams stored client-side, outside this repository entirely|Poor: There is no unified "Player" object anywhere in the codebase. Identity, in-battle state, and competitive rating are three separate things that happen to refer to the same person, kept in sync by convention rather than a shared class. What this costs: this is a real, documented source of PS bugs. Disconnect/reconnect edge cases exist specifically because User and RoomBattlePlayer can drift out of sync with each other, and any new contributor asking "where do I add a field to a player" has to learn three unrelated subsystems instead of one.|

# Iteration in a Live Project

## Current Unified Process Phase: Construction
I argue that my project is currently in its construction phase. Much of PS's core architecture has already been laid out and locked in, with extremely minimal risk changes being added within the last 20 commits. Examples such as ability additions, bans, and tier shifts/meta changes display that these are well-understood functionality being added onto a pre-existing architecture.

## What an Iteration Looks Like
Within the current iteration cycle, many changes made to the project seem to focus primarily on changes to the meta, with a majority of the commits within the past two months primarily focusing on bans, balance patches, and tier shifts. This, however, makes sense given the game's competitive-content nature. There aren't very many significant changes that get made apart from "larger" meta updates, all of which are significantly reviewed and numbered. Within August, of 2026, there were at least 1-6 commits made a day.