# Architectural Style

I believe that Pokémon Showdown utilizes a hybrid of both pipe-filter and client-server architecture styles. The client-server architecture is fairly easy to discern, as the project itself is already split into three tiers: The client repository, the main game server (this repository), and an external login server. The best evidence for this can be found within the /server directory, where files like sockets.ts handle the relationship between the user's browser and the server. Files such as loginserver.ts handle the relationship between the main game server and the external login server.

Within the game's logic itself, however, is the pipe-filter style used. The /sim folder is the best example of this, as it uses pipe-filter boundaries in order to communicate with the rest of the server, as opposed to direct method calls. Folder /sim runs in its own worker processes, spawned and managed bylib/process-manager.ts, and communicates only through a linear, newline-delimited text protocol documented in sim/SIM-PROTOCOL.mdand implemented bysim/battle-stream.tsandserver/room-battle.ts's RoomBattleStream.

# Logical Architecture Diagram
```mermaid
flowchart TD
    subgraph Server["server/  —  Application Layer"]
        Rooms["rooms.ts"]
        RoomBattle["room-battle.ts"]
        ChatCommands["chat-commands/"]
        Sockets["sockets.ts"]
        Ladders["ladders.ts"]
        LoginServer["loginserver.ts"]
    end

    subgraph Sim["sim/  —  Simulation Engine"]
        Battle["battle.ts"]
        Dex["dex.ts"]
        TeamValidator["team-validator.ts"]
        BattleStream["battle-stream.ts"]
    end

    subgraph Data["data/  —  Game Content"]
        Abilities["abilities.ts"]
        Moves["moves.ts"]
        FormatsData["formats-data.ts"]
        Mods["mods/"]
    end

    subgraph Lib["lib/  —  Foundation Utilities"]
        Fs["fs.ts"]
        Streams["streams.ts"]
        Database["database.ts"]
        ProcessManager["process-manager.ts"]
        Crashlogger["crashlogger.ts"]
    end

    Config["config/\n(config.js, formats.ts)"]
    Databases["databases/\n(schemas/, migrations/)"]
    Translations["translations/"]

    Server --> Sim
    Server --> Lib
    Server --> Config
    Server --> Translations
    Sim --> Data
    Sim --> Lib
    Lib --> Databases
```
# Interactions Diagrams
I've elected to expand on SSDs two and three from the previous assignment.

```mermaid
sequenceDiagram
    actor Player
    participant CC as :CommandContext
    participant L as :Ladder
    participant TV as :TeamValidatorAsync
    participant CH as :Challenges

    Note over L: precondition: Player isn't already challenging someone
    Player->>CC: challenge(targetId, formatId)
    CC->>L: makeChallenge(connection, targetUser)
    L->>TV: validateTeam(team, options)
    TV-->>L: ready (BattleReady)
    L->>CH: search(user.id, targetUser.id)
    alt target already sent a matching reverse challenge
        CH-->>L: existingChall
        L->>L: match([existingChall.ready, ready])
    else no existing challenge
        CH-->>L: null
        L->>CH: add(new BattleChallenge(user.id, targetUser.id, ready))
        L->>CH: send(user.id, targetUser.id, message)
    end
    L-->>CC: true
    CC-->>Player: challengeSent
```

```mermaid
sequenceDiagram
    actor Moderator
    participant CC as :CommandContext
    participant P as :Punishments
    participant R as :ChatRoom
    participant ML as :Modlog

    Moderator->>CC: lock(targetUserId, reason)
    CC->>CC: checkCan('lock', userid)
    alt target is a trusted user and not forced
        CC-->>Moderator: refuse, suggest /forcelock
    else proceed
        CC->>P: lock(targetUser, duration, null, ignoreAlts, publicReason)
        P-->>CC: affected (Users locked, including alts)
        CC->>CC: globalModlog(action, targetUser, reason)
        CC->>R: modlog(entry)
        R->>ML: write('global', entry)
        CC->>CC: addGlobalModAction(message)
        CC->>R: hideText(affected ids)
        CC-->>Moderator: lockApplied(targetUserId)
        CC-->>Moderator: lockAnnounced
    end
```
# One Architectural Concern
Files involved: server/rooms.ts and server/room-battle.ts

Circular dependency concern: server/rooms.ts:37 imports RoomBattle alongside RoomBattlePlayer, RoomBattleTimer, and RoomBattleOptions directly from ./room-battle, and uses it at runtime: Rooms.createBattle() (server/rooms.ts:2191) does new RoomBattle(room, options) (server/rooms.ts:2272). In the other direction, server/room-battle.ts:20 has import type { RoomSettings } from './rooms';. The two files that define "what a room is" and "what a battle-room is" mutually reference each other's exports: room-battle.ts needs Room's settings shape to type its own options, and rooms.ts needs the RoomBattle class to construct one. The reverse import is type-only, so TypeScript erases it at compile time and there's no runtime require-cycle crash, but neither file sits below the other in the layering, creating a circular dependency.

Cost: Neither file can be fully understood, changed, or unit-tested in isolation, so a change to RoomSettings in rooms.ts can force a matching change to room-battle.ts's option types, and a change to RoomBattle's constructor signature ripples back into rooms.ts's createBattle(). It also leaves the intended layering ambiguous to a new contributor: nothing in the file structure signals whether Room is the more fundamental abstraction that RoomBattle extends, or whether the two are peers that happen to need each other. This only becomes visible by reading both files' imports side by side, which is exactly how this was found.

# GRASP in This Project

