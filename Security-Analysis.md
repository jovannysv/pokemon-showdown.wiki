# Part 1: Misuse Case Diagram
<img width="2817" height="821" alt="image" src="https://github.com/user-attachments/assets/c6fca95d-e130-455e-b4db-3aaa2ab7668a" />
- **Three attacker actors**, drawn outside the system boundary: a *Ladder Cheater*, a *Locked User* trying to evade punishment, and an *External Attacker* who has stolen or is trying to steal an account.
- **Four misuse cases** (black), each the inverse of a normal use case.
- **Four controls** (blue). Each is a security use case that already exists in the code, labelled with the function that implements it.
- Labelled relationships: `<<threatens>>` (misuse → use case), `<<mitigates>>` (control → misuse case), `<<include>>` (use case → the control it runs), and one `<<enables>>` (one misuse case is a stepping stone to another).

# Part 2: Two Fully-Dressed Misuse Cases
## MUC1: Manipulate Ladder Rating by Win-Trading with Alt Accounts

| Field | Detail |
|---|---|
| **Misuse case** | MUC1 Manipulate Ladder Rating |
| **Threatens** | UC1 Play a Ranked Ladder Battle |
| **Primary attacker** | **Ladder Cheater.** A registered player who wants a top-ladder rank (leaderboard visibility, bragging rights, standing for tournament or team selection) without winning real games. Medium skill: no exploit code needed, just two devices and a few free accounts. |
| **Attacker's goal** | Raise the Elo/GXE of a main account by feeding it wins from accounts the attacker controls. |
| **Scope / level** | Pokémon Showdown game server: ladder subsystem (`server/ladders.ts`, `server/room-battle.ts`, `server/ladders-remote.ts`). |

**Preconditions**

1. The attacker controls at least three registered accounts: main account **A** and alts **B** and **C**. Registration on the login server is free.
2. The attacker has two network connections with **different public IPs** that the host filter does not classify as proxies, for example home broadband and a phone hotspot. (VPN/datacenter IPs get `#hostfilter`-locked at `punishments.ts:1761`, so the attacker avoids them.)
3. The target format is rated (`format.rated !== false`) and has low queue traffic, so the attacker's accounts are likely to be paired with each other rather than with strangers.
4. `Config.noipchecks` is `false` (the default). If it is `true`, `matchmakingOK` skips the IP and repeat-opponent checks entirely (`ladders.ts:340`), and precondition 2 is not needed.

**Attack scenario**

1. The attacker logs in as **A** on device 1 (IP₁) and as **B** on device 2 (IP₂).
2. Both accounts select the same low-traffic rated format, submit any legal team, and click *Battle!* within a few seconds of each other. `Ladder.searchBattle()` (`ladders.ts:311`) validates each team and fetches each rating.
3. `Ladder.addSearch()` calls `matchmakingOK()` (`ladders.ts:332`). Every check passes: the users are different objects (`:338`), `latestIp` differs (`:347`), neither has a `lastMatch` (`:350`), and both new accounts are near 1000, so the gap is within `searchRange` (`:355–365`). A rated battle room is created.
4. On turn 0, **B** types `/forfeit`. `RoomBattle.forfeitPlayer()` (`room-battle.ts:1046`) ends the battle with A as the winner.
5. `RoomBattle.onEnd` sees `this.room.rated` and calls `updateLadder()` (`room-battle.ts:856`). Nothing checks how many turns were played. `Ladders.updateRating()` (`ladders-remote.ts:64`) sends `ladderupdate` to the login server, and A gains rating.
6. The attacker re-queues. `lastMatch` now blocks A vs B, so **C** (on IP₂) queues instead of B. Steps 3–5 repeat with C forfeiting.
7. With A's `lastMatch` now set to C, the A vs B pairing is allowed again. The attacker alternates B and C indefinitely.
8. As A climbs and the alts sink, the rating gap grows. The attacker lets the alt sit in queue longer: `searchRange` grows by +1 per 0.3 s and is capped at 600 (`ladders.ts:362–364`), so gaps of up to 600 points still match. When the gap exceeds 600, the attacker registers a fresh alt at 1000 (back to precondition 1).
9. A reaches the top of the ladder.

**Extensions (alternate paths)**

- 3a. A stranger searching at the same moment is paired instead. The attacker cancels or plays the game normally and retries in a quieter time slot.
- 4a. The attacker would rather avoid a visible turn-0 forfeit. The alt lets the turn timer run out instead (`room-battle.ts:462`, "lost due to inactivity"). The result is the same.

**Intervention points**

| Step | What could have stopped it | Control and where it belongs |
|---|---|---|
| 1 | Linking A, B and C as one person. | The game server already records every account's IPs. A check in `matchmakingOK` could reject pairs that have **ever** shared an IP in the session history, not only the current `latestIp`. Owned by `server/ladders.ts`. |
| 3 | The pairing check is too narrow: exact IP string and only the last opponent. | Keep a per-user history of the last *N* rated opponents (or a per-pair daily cap on rated games) and compare IPs at subnet level using `IPTools` (`/24` for IPv4, `/64` for IPv6). Belongs in `Ladder.matchmakingOK()`, because that is the only place both players are known before a rated room exists. |
| 5 | A turn-0 forfeit still counts as a rated result. | In `RoomBattle.onEnd`, skip `updateLadder()` (or score it as unrated) when `endType === 'forfeit'` and `battle.turn` is below a small threshold. Belongs in `server/room-battle.ts`, because that layer knows how the game ended. The ladder layer only receives a score. |
| 8 | The search range widening to 600 lets very lopsided pairs match. | A lower cap for repeat pairings, enforced in `matchmakingOK`. |
| after 9 | Spotting the pattern after the fact. | Offline detection over battle logs (`logBattle`): many short, forfeit-ended rated games between the same small set of accounts. This cannot prevent the attack, but it supports a rating reset and a punishment. |

**Consequence**

- **Attacker gains:** a top-ladder rank and the reputation that comes with it. The rank may be used for invitations, team selection, or selling a high-rated account.
- **System and users lose:** the integrity of the public ladder. Legitimate players are pushed down. Ratings stop meaning anything for matchmaking, so honest players near the inflated account get mismatched. Moderator time goes to manual investigations.

---

## MUC2: Escalate Privileges to the Server Console (`/eval`)

| Field | Detail |
|---|---|
| **Misuse case** | MUC2 Escalate Privileges to Server Console |
| **Threatens** | UC3 Lock a Rule-Breaking User (the staff authority model as a whole) and the host machine itself |
| **Primary attacker** | **External Attacker.** Has taken over the account of a server administrator (`~` rank, which holds the `console` permission), for example through credential stuffing against the login server or a phished password. High skill and high motivation. |
| **Attacker's goal** | Run arbitrary JavaScript inside the server process via `>>` / `/eval`, and from there shell commands via `/bash`. That means full control of the server, its data and its host. |
| **Scope / level** | Game server: connection layer (`server/sockets.ts`), user/permission layer (`server/users.ts`, `server/user-groups.ts`), chat command layer (`server/chat.ts`, `server/chat-commands/admin.ts`). |

**Preconditions**

1. The attacker can log in as an account whose group holds `console`, typically a global administrator. (This is MUC4 succeeding, or a credential stolen at the login server.)
2. The deployment sits behind a reverse proxy (nginx, Cloudflare, a load balancer) with `Config.proxyip` (`config/config-example.js:85`) set, and one of these misconfigurations is present:
   - (a) the proxy passes the client's `X-Forwarded-For` through **without appending** the real client IP, or
   - (b) `proxyip` is **too broad** (for example a whole cloud provider range) and the attacker connects from inside that range.
3. `Config.consoleips` (`config/config-example.js:414`) still contains an IP address, for example the default `'127.0.0.1'`, rather than only userids or `[]`.

**Attack scenario**

1. The attacker logs in as the compromised admin account. `User.validateToken()` (`users.ts:638`) accepts the genuine assertion the login server signs, and `handleRename()` assigns the account its `~` group.
2. The attacker types `>> 1+1`. `CommandContext.canUseConsole()` (`chat.ts:1115`) calls `User.hasConsoleAccess()` (`users.ts:619`). `this.can('console')` passes (`:621`), but `connection.ip` is the attacker's real IP, which is not in `consoleips` (`:625`). The command is refused. The attacker now knows the IP whitelist is the only thing in the way.
3. The attacker opens a new WebSocket connection to the server through the misconfigured proxy, adding the header `X-Forwarded-For: 127.0.0.1`.
4. In `ServerStream` (`sockets.ts:466–476`), `socket.remoteAddress` is the proxy, so `isTrustedProxyIp()` returns true. The code reverses the `X-Forwarded-For` list and takes the first (rightmost) entry it does *not* trust as the client IP. Under 2(a) the header is just `127.0.0.1`, so that entry is selected. Under 2(b) the header is `127.0.0.1, <attacker IP>`: the attacker IP is skipped as a "trusted proxy" and `127.0.0.1` is selected next. Either way, `connection.ip` becomes `127.0.0.1`.
5. The attacker logs in to the admin account on this new connection and sends `>> 1+1` again. `hasConsoleAccess()` now finds `'127.0.0.1'` in the whitelist and returns true.
6. `/eval` (`chat-commands/admin.ts:1524`) runs `eval(target)` (`:1545`) inside the server process. The attacker reads `Config` (login server key, database credentials), dumps `Users`, and edits `Punishments`.
7. The attacker runs `/bash` (same file) to get a shell on the host. From there they can plant persistence, for example by editing `config/config.js`, which is hot-reloaded because `Config.watchconfig` defaults to `true` (`config-example.js:422`).
8. To hide what they did, the attacker uses `>>` to clear or rewrite modlog and room log entries. The input is logged to the `upperstaff` room (`admin.ts:1527`), but that log lives in the same process the attacker now controls.

**Extensions**

- 2a. `consoleips` contains the admin's **userid** rather than an IP. Step 2 succeeds immediately and steps 3–5 are not needed. Account takeover alone is then full RCE.
- 1a. The compromised account has the `isSysop` flag (login server userType `'3'`, `users.ts:825`) and `Config.backdoor` is `true` (the default, `config-example.js:400`). `hasSysopAccess()` short-circuits the whole check (`users.ts:620`), so no IP spoofing is needed. This path relies entirely on trusting the login server's signature.

**Intervention points**

| Step | What could have stopped it | Control and where it belongs |
|---|---|---|
| 1 | Stolen credentials work. | Two-factor authentication or a re-authentication challenge for staff accounts. Belongs on the **login server**, which owns credentials. The game server only checks signatures and cannot tell a stolen password from a real one. |
| 2 | (Working as intended.) The IP whitelist blocked the first attempt. | `User.hasConsoleAccess()`. This failure should also raise an alert (`Monitor.warn`), because an admin hitting the console check from an unexpected IP is a strong signal. |
| 4 | **Main intervention point.** A client-supplied header is believed. | In `sockets.ts`, a connection whose resolved IP is loopback or private but which arrived through a proxy (`remoteAddress !== socketip`) should never be treated as loopback. Separately, the config loader (`server/config-loader.ts`) should refuse a `proxyip` wider than a sane prefix. That validation belongs in the config loader because it is the one place every deployment's config passes through at startup. |
| 5 | Loopback is used as proof of identity. | `hasConsoleAccess()` should compare against the **socket's real `remoteAddress`**, not the `X-Forwarded-For`-derived `connection.ip`. Console access is a privilege decision, so it must not depend on data the client can influence. |
| 6–7 | Unrestricted `eval` and shell access. | Disable `/eval` and `/bash` in production (`consoleips = []`) and do maintenance over SSH, which has its own authentication. This is an operator decision in `config/config.js`. |
| 8 | Logs live inside the compromised process. | Ship modlog and console-command logs to an append-only store outside the server process. |

**Consequence**

- **Attacker gains:** arbitrary code execution as the OS user that runs the server, and possibly the host. They can read the login server public key setup, database credentials, every connected user's IP (`Users`), and all private messages and logs. They can grant or remove any rank and lock or unlock anyone.
- **System and users lose:** confidentiality (IPs, PMs, punishment records), integrity (ladders, punishments, auth groups, replays can all be rewritten), availability (the attacker can stop the server), and accountability (logs can be wiped). UC3 becomes meaningless, because the attacker can undo any lock and lock the real staff.