# Architectural Style

I believe that Pokémon Showdown utilizes a hybrid of both pipe-filter and client-server architecture styles. The client-server architecture is fairly easy to discern, as the project itself is already split into three tiers: The client repository, the main game server (this repository), and an external login server. The best evidence for this can be found within the /server directory, where files like sockets.ts handle the relationship between the user's browser and the server. Files such as loginserver.ts handle the relationship between the main game server and the external login server.

Within the game's logic itself, however, is the pipe-filter style used. The /sim folder is the best example of this, as it uses pipe-filter boundaries in order to communicate with the rest of the server, as opposed to direct method calls. Folder /sim runs in its own worker processes, spawned and managed bylib/process-manager.ts, and communicates only through a linear, newline-delimited text protocol documented in sim/SIM-PROTOCOL.mdand implemented bysim/battle-stream.tsandserver/room-battle.ts's RoomBattleStream.

# Logical Architecture Diagram

@startuml Pokemon-Showdown-Logical-Architecture
package "server/\nApplication Layer" as Server {
    [rooms.ts]
    [room-battle.ts]
    [chat-commands/]
    [sockets.ts]
    [ladders.ts]
    [loginserver.ts]
}

package "sim/\nSimulation Engine" as Sim {
    [battle.ts]
    [dex.ts]
    [team-validator.ts]
    [battle-stream.ts]
}

package "data/\nGame Content" as Data {
    [abilities.ts]
    [moves.ts]
    [formats-data.ts]
    [mods/]
}

package "lib/\nFoundation Utilities" as Lib {
    [fs.ts]
    [streams.ts]
    [database.ts]
    [process-manager.ts]
    [crashlogger.ts]
}

package "config/" as Config {
    [config.js]
    [formats.ts]
}

package "databases/" as Databases {
    [schemas/]
    [migrations/]
}

package "translations/" as Translations

Server --> Sim
Server --> Lib
Server --> Config
Server --> Translations
Sim --> Data
Sim --> Lib
Lib --> Databases
@enduml
