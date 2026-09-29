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