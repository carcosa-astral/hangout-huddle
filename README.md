# Who Am I?

A party game for 2 or more players in the browser. Everyone gets a famous person "on their head".
You can see everyone else's person, but not your own. Take turns asking yes/no questions to work out who you are.

## How to play

1. One person opens the page, types a name and clicks **Create game**. They get a 4-letter code (and a share link).
2. Everyone else opens the page, types their name and the code, and clicks **Join game**.
3. The host picks a deck (mixed, modern or historical) and clicks **Start** (needs 2+ players).
4. On your turn, ask a yes/no question out loud (in the room or on a call). Click **Next turn** when done.
5. When you guess right (or give up), click **I got it! / Reveal me**.
6. The host clicks **New round** to deal new people.

If someone's page refreshes, they can rejoin with the same code and the same name and keep their card.

## How it works

- Single file: `index.html`. No build step, no server to run.
- Players connect with [PeerJS](https://peerjs.com/) (WebRTC). The host's browser runs the game.
- Photos come from the free Wikipedia API. Edit the `PEOPLE` list in `index.html` to add or remove names (use the exact Wikipedia article title).

## Hosting (free)

Push to GitHub, then in the repo go to **Settings > Pages**, set Source to your main branch, root folder. Your game will be at `https://<your-username>.github.io/<repo-name>/`.

## Known limits

- If the host closes their tab, the game ends for everyone.
- Uses the free public PeerJS server. A few strict networks (some work or school Wi-Fi) can block the connection.
