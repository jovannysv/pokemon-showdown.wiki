# Final Project: Code Complete

**Feature:** Swiss-system room tournaments for Pokémon Showdown (upstream issue [#2205](https://github.com/smogon/pokemon-showdown/issues/2205))
**Branch:** [`swiss-tournaments`](https://github.com/jovannysv/pokemon-showdown/tree/swiss-tournaments) (based on `upstream/master` @ `f1040ecb5`)
**Design note:** [`docs/DESIGN.md`](https://github.com/jovannysv/pokemon-showdown/blob/swiss-tournaments/docs/DESIGN.md) · **PR description:** [`docs/PR.md`](https://github.com/jovannysv/pokemon-showdown/blob/swiss-tournaments/docs/PR.md)

**How to read the diff:** the branch is based on current upstream, not on my fork's `master`. My fork's `master` is 215 commits behind upstream and holds my earlier assignments. So the review diff is:

```sh
git diff upstream/master...swiss-tournaments
```

`git diff master...swiss-tournaments` would also show the 215 upstream commits.

---

## Scope check (all five tests)

| Scope test | How this feature meets it |
|---|---|
| Touches files that already existed | `server/tournaments/index.ts`, `server/chat-plugins/smogtours.ts`, `server/chat-commands/info.ts`, `PROTOCOL.md`, and 13 translation catalogs |
| A design decision rejecting a real alternative | Rejected: Swiss as a mode of Round Robin, a new client bracket type, a rounds-as-columns table, OWP tie-breaks, and Dutch or blossom pairing (DESIGN.md §4) |
| Changes something public | A new value for the `/tour create` and `/tour settype` commands and their `<rounds>` argument, and a new `GENERATOR` value in the `|tournament|` protocol (PROTOCOL.md) |
| Tests at two levels | 17 unit tests for the generator, plus 5 system tests driven through `/tour` chat commands |
| Not reviewable in five minutes | A 257-line pairing engine (backtracking with a step budget, byes, tie-breaks), its interaction with `Tournament`'s readiness and disqualification flow, and the protocol and compatibility questions |

## Acceptance criteria

| # | Criterion | Test(s) | Met |
|---|---|---|---|
| AC1 | `/tour create <format>, swiss` and `/tour settype swiss` work, and `swiss` is listed among the valid types | system: *runs from /tour create…*, *accepts a number of rounds…*, *lists Swiss…* | ✅ |
| AC2 | Optional `<rounds>` must be a positive integer (otherwise an error), and is shown in the name (`5-Round Swiss`). The default is ⌈log₂ n⌉ | unit: *is named…*, *rejects…*, *plays enough rounds…*; system: *rejects…* | ✅ |
| AC3 | Round 1 is random. Later rounds pair the closest-ranked opponent not yet met, and allow a rematch only if unavoidable | unit: *pairs players with equal records…*, *never pairs the same players twice…* (150 seeded tours), *plays exactly the requested number of rounds…* | ✅ |
| AC4 | The next round is only paired after the current one finishes | unit: *does not pair the next round…*; system: *runs from /tour create…* | ✅ |
| AC5 | Odd player count: a bye goes to the lowest-ranked player without one, worth 1 point | unit: *gives the bye…* | ✅ |
| AC6 | Draws are accepted (½ point each) | unit: *accepts draws* | ✅ |
| AC7 | A disqualified player's match goes to their opponent; they are never paired again and are ranked last; the tour ends if fewer than 2 players remain | unit: *awards the match…*, *ends early…*; system: *tells a disqualified player…* | ✅ |
| AC8 | Results are ranked by points, then Buchholz, with exact ties grouped | unit: *ranks results…*; system: `|tournament|end|` payload | ✅ |
| AC9 | Works in the existing client: a player list during sign-ups, then a crosstable with in-progress links | unit: *shows a player list… crosstable…* | ✅ (the data format was checked against the client source; **browser check pending**, see the demo) |
| AC10 | Elimination and Round Robin unchanged; the full suite passes | `npm run full-test`: 2784 passing, 0 failing | ✅ |
| AC11 | Help, `/tournamenthelp`, the `/tour` list, and PROTOCOL.md mention Swiss | Manual reading of the diff | ✅ |

**Deliberately out of scope:** top cut, automatic Best-of-3 (it stays the `Best Of` rule), late join, manual pairings, OWP/OOWP tie-breakers, a client standings view, and round announcements.

---

## Project rules I had to follow

| Source | What it says (quoted) | How it constrained me |
|---|---|---|
| CONTRIBUTING.md | "For feature additions and large projects, please discuss with us at https://psim.us/development and/or https://psim.us/devdiscord first. We'd hate to have to reject a pull request that you spent a long time working on." | **No upstream PR has been opened.** It needs a discussion in Dev first, which is also a precondition for the extra credit. It is flagged at the top of `docs/PR.md`. |
| CONTRIBUTING.md | "Your submitted code should be MIT licensed. The GitHub ToS (and the fact that your fork also contains our LICENSE file) ensures this, so we won't ask when you submit a pull request" | **No CLA.** I also checked for a **DCO**: none of the last 200 upstream commits has a `Signed-off-by:`, so no sign-off line. |
| CONTRIBUTING.md, C1 | "Don't teach JavaScript … The first rule of comments is that they should not document obvious language features." | Comments only explain *why* (the step budget, why the float keys are exact, why tie order uses the seed). |
| CONTRIBUTING.md, C2 | "Document in names if possible" | Renamed `disqualifyUser(user)` to `disqualifyUser(player)` during self-review, and used names like `previousOpponents` and `playerIsP1`. |
| CONTRIBUTING.md, C3 | "Doc comments start with `/**` … If your information would be useful there, please put it in a doc comment." | `/** null = p1 has a bye this round */`, `/** 0 = choose automatically… */`, in the same style as `/** null = not accepting connections */` in their example. |
| CONTRIBUTING.md, D1 | "Less text is better" | The new `/tour help` line is a single sentence. |
| CONTRIBUTING.md | "Unit tests can be run with `npm test`. You can run specific unit tests with `npx mocha -g "text"`" | Used `npx mocha -g "Swiss"` for the test-first loop and `npm run full-test` (what CI runs) for the final check. |
| `.github/workflows/test.yml` | PRs run `npm run full-test-ci` = `oxlint --max-warnings 0 && mocha … && npm run test-npm` | **Zero lint warnings allowed.** This caught 3 problems in my code (a template-literal type error and two `.sort()` calls without a comparator), all fixed. |
| `oxlint.config.mts` (project lint config, replacing ESLint upstream) | Type-aware rules such as `restrict-template-expressions` and `require-array-sort-compare` | I used the project's linter configuration and turned no rules off. |
| `.editorconfig` | `indent_style = tab`, `end_of_line = lf`, `insert_final_newline = true` | Tabs and LF, checked with `git ls-files --eol`. |
| `translations/README.md` | "Translatable strings are marked in code with `` TL`text` ``" and "…which will be done when you call `./build translations --sync`" | The new `/tournamenthelp` line uses `this.TL`. I ran `./build translations`, reviewed the template, then ran `--sync` to add a `null` entry to every locale. The test `keeps checked-in calls, templates, and locale catalogs synchronized` enforces this. |
| Commit history (no written convention) | `Area: Imperative summary`, e.g. `Tournaments: Use readying instead of challenging (#12413)` | My commits: `Tournaments: Add Swiss generator`, `Tournaments: Support Swiss tournaments in /tour commands`, `Docs: …`. The `(#NNNN)` suffix is added by the maintainers' squash-merge. |
| Branch names (no written convention) | Upstream branches are short kebab-case: `bo3`, `custom-ladder`, `avatar-manager` | `swiss-tournaments`, not `main`/`master`. |
| `.github/` | **No pull request template** exists | `docs/PR.md` uses the assignment's structure instead. |
| Existing generators | Implicit interface: `name`, `isDrawingSupported`, `getPendingBracketData`, `getBracketData`, `freezeBracket`, `disqualifyUser`, `getAvailableMatches`, `setMatchResult`, `isTournamentEnded`, `getResults`; errors returned as strings such as `'BracketNotFrozen'` | Swiss follows it exactly, including the error strings, field-declaration style, and no `private` modifiers (none are used in `server/`). |
| Existing code style | Name-based generator checks in `renderLink` | I followed it (`generator.name.endsWith('Swiss')`) even though I would have chosen polymorphism (DESIGN.md §6, §12 R3). |

---

## Test output

**Before (clean `upstream/master`, `f1040ecb5`)**, command `npm run full-test`:

```
> pokemon-showdown@0.11.11 full-test
> oxlint --max-warnings 0 && mocha --timeout 8000 --forbid-only -g ".*" && npm run test-npm

  2762 passing (2m)
  76 pending

> pokemon-showdown@0.11.11 test-npm
> npx tsc --ignoreConfig sim/global-types.ts sim/index.ts --noEmit --target es2020 --strict --module commonjs --moduleResolution bundler --types node --lib es2020

exit=0
```

`npx tsc -p .`: no output, exit 0.

**After (`swiss-tournaments`)**, same command:

```
> pokemon-showdown@0.11.11 full-test
> oxlint --max-warnings 0 && mocha --timeout 8000 --forbid-only -g ".*" && npm run test-npm

  2784 passing (2m)
  76 pending

> pokemon-showdown@0.11.11 test-npm
> npx tsc --ignoreConfig sim/global-types.ts sim/index.ts --noEmit --target es2020 --strict --module commonjs --moduleResolution bundler --types node --lib es2020

exit=0
```

`npx tsc -p .`: no output, exit 0. The difference is exactly the 22 new tests, with no new failures or pending tests.

**New tests only** (`npx mocha -g "Swiss" --reporter spec`):

```
  Swiss tournament generator
    ✔ is named after the number of rounds when one is given
    ✔ rejects a number of rounds that is not a positive integer
    ✔ plays enough rounds to separate an undefeated winner by default
    ✔ plays exactly the requested number of rounds, even if that needs rematches
    ✔ pairs every player exactly once in the first round
    ✔ does not pair the next round until every match in the current round is finished
    ✔ pairs players with equal records against each other
    ✔ never pairs the same players twice when a fresh opponent is available
    ✔ gives the bye to the lowest-ranked player who has not had one, worth one point
    ✔ accepts draws
    ✔ awards the match of a disqualified player to their opponent and does not pair them again
    ✔ ends early when fewer than two players are left
    ✔ ranks results by points, then by the total points of opponents, keeping exact ties together
    ✔ only offers matches whose players are not busy
    ✔ reports errors the same way as the other generators
    ✔ shows a player list before the start and a crosstable in standings order after it
    ✔ pairs a large tournament with many rounds without an unbounded search (246ms)

  Swiss tournaments through /tour commands
    ✔ runs from /tour create to the final standings, one round at a time (207ms)
    ✔ accepts a number of rounds and can be chosen with /tour settype
    ✔ rejects a number of rounds that is not a positive integer
    ✔ lists Swiss among the valid tournament types
    ✔ tells a disqualified player that they have left the tournament

  22 passing (763ms)
```

### Test-first record (the Assignment 7 discipline)

- **Unit tests first:** written before `generator-swiss.ts` existed. Red: `Error: Cannot find module '../../../dist/server/tournaments/generator-swiss'` (`MODULE_NOT_FOUND`). Then green: 17 passing.
- **System test first:** written before `swiss` was registered. The first red run failed **for the wrong reasons**: my reply capture overrode `connection.send`, but `Connection.sendTo` bypasses it, and a `swisss` typo test would have matched the substring `swiss`. After fixing the test, all 5 failed for the right reason:
  ```
  AssertionError: |error|swiss is not a valid type.
  |error|Valid types: roundrobin, elimination
  ```
  Then green: 5 passing. *The integration test had to be debugged before it could be trusted to fail.*

### Do the tests catch real bugs? (mutation check)

Each mutation was applied to the TypeScript source, the Swiss tests were run, and the source was restored.

| Deliberate bug | Result |
|---|---|
| A: skip rematch avoidance | 16 passing, **1 failing** |
| B: give the bye to the *top* player | 16 passing, **1 failing** |
| C: ignore Buchholz in the standings | 16 passing, **1 failing** |
| D: pair the next round before the current one ends | 7 passing, **10 failing** |
| E: remove the pairing step budget | **Hung**, and was killed after 10 minutes. The synchronous search blocked the event loop, so mocha's own timeout could not fire. This shows the denial-of-service risk in DESIGN.md §7 is real. |
| F: revert my `Tournament.updateFor` change | **5 passing, so the mutant survived.** The change was unnecessary and was removed (DESIGN.md §12 R1). |

---

## Changes to existing code: why, and did they help or hurt the design?

| Change | Why | Effect on the design |
|---|---|---|
| `index.ts`: `import { Swiss }`, `swiss: Swiss` in `TournamentGenerators`, `\| Swiss` in the `Generator` union, `'swiss'` in the `getGenerator` cast | Registration through the existing factory | **Neutral.** It uses the extension point as intended. |
| `index.ts` and `smogtours.ts`: `generator.name.endsWith('Swiss') ? '<i class="fa fa-list-ol">'` | Without it, Swiss tours would show the double-elimination icon | **Slightly worse.** It adds one more name-based check, the coupling smell. I did it knowingly, to stay consistent and keep the two copies identical; the fix is the follow-up refactor (DESIGN.md §11). |
| `index.ts`: one `/tour help` line; `info.ts`: one `/tournamenthelp` line, plus translation catalogs | Documentation the project expects | **Neutral.** |
| `PROTOCOL.md`: the `GENERATOR` description | Bots and third-party clients parse this message | **Better.** The protocol stays documented. |
| *Planned but dropped:* `Tournament.updateFor` fallback | The design claimed it was needed; a mutation test proved it wasn't | Dropping it leaves `Tournament` completely unchanged. |

---

## Self review

I read `git diff upstream/master...swiss-tournaments` top to bottom, as if someone else had written it. A scan of the diff for `console.`, `debugger`, `.only(`, `TODO`/`FIXME`, and commented-out code found nothing. `git diff --check` reported no whitespace errors. All new files use LF line endings.

**Three things I changed as a result of reading it:**
1. **The two `renderLink` copies had drifted apart.** I had written `instanceof Swiss` in `index.ts` and a name check in `smogtours.ts`. Copies that differ are harder to merge later, so both now use the same line.
2. **`disqualifyUser(user)` became `disqualifyUser(player)`.** The parameter is a `TournamentPlayer`, not a `User`, and `user.game.setPlayerUser(user, …)` read like it handled the wrong type (CONTRIBUTING C2). I kept the old name at first only because `Elimination` uses it.
3. **A wrong comment.** "enough rounds for exactly one player to be able to win every match" became "the fewest rounds after which at most one player can have won every match". ⌈log₂ n⌉ guarantees *at most* one undefeated player, not exactly one.

(Also found while reviewing, but through testing rather than reading: the unnecessary `updateFor` change, and three lint findings.)

**The part a reviewer is most likely to object to:** the **pairing search with a fixed 10,000-step budget and a fallback that allows rematches**. A reviewer could reasonably say this is a heuristic with a magic number where an exact algorithm exists. I did it that way because:
- the pairing runs **synchronously on the main server process**. Mutation E showed that an unbounded search freezes the whole server.
- the exact alternative (Edmonds' blossom matching) is several hundred lines that a maintainer couldn't review in reasonable time.
- I measured it. Over 140 simulated tours of 8–512 players at the default round count, the budget was **never** reached, there were **zero** rematches, and pairing for a whole 512-player tour took at most 279 ms. The fallback only matters for pathological settings (for example, forcing 63 rounds on 64 players), and there a rematch is better than a frozen server.

I named this as the first item under "Please look closely at" in `docs/PR.md`. The runner-up objection is adding name-based icon checks instead of refactoring generator identity.

---

## Commit history

```
86cba7423 Docs: Add pull request description for Swiss tournaments
093e02cf1 Docs: Record design revisions for Swiss tournaments
dd40b5878 Tournaments: Support Swiss tournaments in /tour commands
db12cf4ec Tournaments: Add Swiss generator
cefda7a03 Docs: Add design note for Swiss tournaments      ← committed before any feature code
```

Thrashing was squashed: the self-review rename went into `db12cf4ec` via `git commit --fixup` and `git rebase --autosquash`. Each code commit passes its tests on its own: at `db12cf4ec`, `npx mocha -g "Swiss"` gives 17 passing.

---
