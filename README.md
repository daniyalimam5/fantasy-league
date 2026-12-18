# Fantasy League

Free fantasy cricket for local matches. Pick 11 players, choose a captain, and watch your points go up with every ball. No accounts and no money.

## How to play

1. **Create a match.** Add at least 11 players a side, with roles and credits. You can paste a list of names.
2. **Invite friends** with the link.
3. Everyone **picks 11 players** within these limits:
   - 100 credits
   - up to 7 players from one side
   - 1 to 8 players from each role
4. Choose a **captain** (2 times the points) and a **vice-captain** (1.5 times).
5. The host scores ball by ball. Picks close at the first ball, and everyone's points and ranks update live.

Already scoring elsewhere? The host can open **Players**, tap a name and type in their totals.

## Points

| Action | Points |
|---|---|
| Run | 1 |
| Four / six bonus | 1 / 2 |
| Score of 30 / 50 / 100 (highest only) | 4 / 8 / 16 |
| Out for a duck | -2 |
| Wicket | 25 |
| Bowled or lbw bonus | 8 |
| 3 / 4 / 5 or more wickets (highest only) | 4 / 8 / 16 |
| Maiden over | 12 |
| Catch | 8 |
| Stumping or run out | 12 |

To change them, edit the `parts` function in `index.html`.

## Put it online with GitHub Pages

1. Upload `index.html` and this README to a public repository.
2. Open **Settings > Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## How live updates work

The app is one HTML file with no server of its own. Live matches are sent through two free public MQTT relays (EMQX and HiveMQ), encrypted with a key that is only in the invite link.

- The relays are free test services with no uptime promise. For heavy use, move to your own backend.
- Anyone with the invite link has the key, so someone technical could tamper with a match. Play for fun, not prizes.
- Matches are saved in each browser. Clearing browser data on the host's phone loses control of the match.
