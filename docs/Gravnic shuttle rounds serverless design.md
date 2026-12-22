# Gravnic shuttle rounds: serverless design

Dec 14, 2026 · @Alex

## Concept

The Gravnic online mode runs as Wordament-style shuttle rounds with no game servers of my own. Every player worldwide plays the same set of 5 puzzles in the same timed round, and a new round starts on a fixed schedule. Players hop on at the next round boundary, race, see the results, and leave or stay for the next bus.

Three pieces replace a server:

- **The clock** decides the round and generates its puzzles on every machine.
- **One Steam leaderboard** stores every round's scores.
- **Steam lobbies** give the live "people on the bus" feeling.

This also suits a small player base at launch: even 5 players online share one round and one leaderboard, rather than waiting in separate empty lobbies.

## Round schedule and puzzles

Every client derives the current round and its puzzles from the time, so nothing needs to hand out boards.

```cpp
const u64 ROUND_SECONDS = 180;               // 2.5 min play + 30 s results
u64 round_id = utc_now_seconds() / ROUND_SECONDS;
u64 seed     = hash64(round_id ^ GAME_SALT);
GeneratePuzzles(seed, puzzles, 5);           // same 5 boards on every machine
```

- Joining the bus means waiting for the next round boundary.
- Take the time from Steam (`ISteamUtils::GetServerRealTime()`), not the player's PC clock.
- The solver-backed generator must reliably produce solvable puzzles of the right difficulty from any seed. This is the core piece of the design.
- Generation must be fully deterministic across machines and builds.

## Scores in one Steam leaderboard

All rounds share a single leaderboard, with the round number encoded in the high part of the score.

```cpp
i32 score = (i32)((round_id - EPOCH_ROUND) * 1000 + round_points);
// upload with k_ELeaderboardUploadScoreMethodForceUpdate, sorted descending
```

- Current-round entries always sort above older ones, because the round number dominates the score.
- "Top 100 this round" = read from the top and stop when the round number changes. "My rank this round" works the same way.
- Solve times or the move list go in the entry's extra integers (up to 64 per entry).
- Keep `round_points` under 1000 and start `EPOCH_ROUND` at launch. An `i32` then holds about 2.1 million rounds, roughly 12 years at 3-minute rounds. A ×10000 multiplier would overflow in about 15 months.

## Live presence with Steam lobbies

Steam lobbies run on Steam's backend and give the round a live race feel without any server of my own.

1. When a player joins, search for a public lobby tagged with the upcoming `round_id`. Join it, or create one if none exist or all are full.
2. During the round, players post progress as lobby messages or member data ("solved 3/5", "finished in 1:42").
3. When the round ends, everyone leaves and the next bus fills up.

No one in the lobby is authoritative. It is only a place to share progress, so when the host leaves and ownership moves to another member, nothing breaks.

## Cheating

Without a server, scores come from clients, so a determined cheater can upload a fake score. For a casual puzzle game this is acceptable at launch, with cheap protections:

- **Move list in the entry:** store the moves (or a hash of them) in the leaderboard details, so any suspicious score can be checked by replaying it.
- **Client-side checks:** each client replays the moves of the visible top entries and hides the ones that don't hold up. Each player verifies what they see, with no server needed.
- **Later, only if needed:** a small verification service. The simulation is deterministic and tiny, so checking a score costs microseconds.

## Gotchas and open questions

**Gotchas**

- **Generator versioning:** a patch that changes the generator gives players on different versions different boards. Put the generator version in `GAME_SALT` and in the leaderboard name.
- **Move list size:** the leaderboard details hold at most 64 integers. Gravity moves fit in 2 bits each, so 64 × 32 bits is about 1000 moves, minus whatever space times and other data take.
- **Steam only:** lobbies and leaderboards here are Steam services. Other stores need the same features through the engine's online-platform interface (e.g. an EOS backend).

**Open questions**

- [ ] Round length and the split between play time and results time
- [ ] Scoring formula: puzzles solved, total time, move count, or a mix (must stay under 1000 per round)
- [ ] What a player sees when joining mid-round: a countdown, spectating, or a practice board
- [ ] Lobby size per bus, and how players spread across several lobbies in the same round
- [ ] Difficulty curve across the 5 puzzles of a round
