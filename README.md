# Card Scorebook

A score keeper for card games. Pick a game, tap in each round on the keypad, and it keeps the totals, the history by day and the all-time standings.

- **Games:** gin rummy, aces, golf and hearts are built in. Add your own or change the rules in Setup.
- **Sessions:** a session is one stretch of time together, such as a week. Pick who's there when it starts, and add people or mark them away at any point. Each session has its own standings, alongside all-time ones. It runs until you start a new one.
- **Players:** as many as you like. Someone who leaves keeps their past games, and adding the same name again continues their record.
- **Fixing mistakes:** tap any round on the scoreboard to change or delete it.
- **Scores stay on the device** (localStorage). There are no accounts and no server, so two phones do not share scores automatically.
- **Share scores** (offered when a game is finished, and on Standings or in a game any time) makes a link with that session packed inside it. Whoever opens it sees a view-only scoreboard as of that moment, and their own scorebook doesn't change. The link can also be pasted on the Play screen, which is how to open it in the Home Screen app; the last one opened is remembered there. Send a new link to show newer scores.
- **Backup:** Setup → Save a backup writes a file you can restore on another phone. Restoring replaces what is on that device.
- **Install it** from Safari or Chrome with "Add to Home Screen". It works offline.

On iPhone, the Home Screen app keeps its own storage, separate from Safari. Install it first, then start keeping score.

## Files

| File | |
|---|---|
| `index.html` | The whole app: styles and script |
| `sw.js` | Offline cache (network first). Raise the `CACHE` version when shipped files change |
| `manifest.webmanifest`, `icon*` | Home-screen install |
| `fonts/` | Barlow, under the SIL Open Font License |
| `.github/workflows/deploy.yml` | Deploys to GitHub Pages on every push to `main` |

Built-in games are the `PRE` list near the top of the script. Keep their ids the same so saved games stay attached.

Settings → Pages → Source must be **GitHub Actions**.
