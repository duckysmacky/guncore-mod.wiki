# Player Profiles

Every player has a persistent profile. Open it from the player head in the main menu, or with `/guncore stats [player]`.

It shows:

- **Stats:** games, wins, losses, win rate, kills, deaths, K/D
- **Records:** most kills in a round, best kill streak, times MVP, time played, average kills per round
- **Favorites:** top 5 game modes, kits, weapons, attachments, equipment and armor

The gold block on the profile page opens the server leaderboards: the top 10 players for each stat and the 10 most picked items. Win rate, K/D and average kills only rank players with at least 5 games.

## When stats are saved

- Only when a round **ends** (`/guncore game end` or a win condition), never on `/guncore game reset`.
- Favorites count what a player had selected when the round **started**.
- In team modes the whole winning team gets a win. Everyone else gets a loss.

## Storage

Profiles are in `config/guncore/stats.db` (SQLite, bundled with the mod).

> [!WARNING]
> Deleting `stats.db` resets **all** stats for everyone.

> [!NOTE]
> Favorites are stored by the entry's `name`. Renaming a catalog entry starts a new count.
