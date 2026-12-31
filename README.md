# Hangout Huddle

Party games in the browser, played by little low-poly avatars sitting around a campfire.

## Who Am I?

The first game. For 2 or more players. Everyone gets a famous person "on their head".
You can see everyone else's person, but not your own. Take turns asking yes/no questions to work out who you are.

## How to play

1. One person opens the page, types a name and clicks **Create Game**. They get a 4-letter code (and a share link).
2. Everyone else opens the page, types their name and the code, and clicks **Join Game**.
3. In the lobby, change your look (head, skin, hair, hair color) with the arrow buttons. Everyone sees it around the fire.
4. The host picks a deck (Mixed, Modern or Historical), an optional turn timer (1 to 3 minutes), and clicks **Start** (needs 2+ players).
5. The game is played around the fire. Everyone wears a headband with a famous person's photo on it.
   Each turn starts zoomed out, then the camera zooms in on the current player's face and card, with a name bubble above it.
   The current player sees the others from their own seat instead (they never see their own card).
6. One player goes at a time. On your turn, ask yes/no questions out loud (in the room or on a call).
7. When you think you know, type your guess. Right or wrong, the turn moves to the next player. No passing.
8. Stuck? Click **Give Up** to see who you were. If the timer runs out, the turn moves on.
9. The host clicks **New Round** to deal new people.

Guesses ignore capitals and accents. A last name alone also counts (for example "Einstein").

If someone's page refreshes, they can rejoin with the same code and the same name and keep their card.
If a player drops out on their turn, the host can click **Skip Player**.

## How it works

- Single file: `index.html`. No build step, no server to run.
- The campfire scene uses [Three.js](https://threejs.org/), drawn at 1/4 resolution for the chunky pixel look.
- Fire crackles, crickets and an owl are generated in the browser (no sound files). Tap the speaker icon to mute.
- Players connect with [PeerJS](https://peerjs.com/) (WebRTC). The host's browser runs the game.
- Photos come from the free Wikipedia API. Edit the `PEOPLE` list in `index.html` to add or remove names (use the exact Wikipedia article title).

## Hosting (free)

Push to GitHub, then in the repo go to **Settings > Pages**, set Source to your main branch, root folder. Your game will be at `https://<your-username>.github.io/<repo-name>/`.

## Known limits

- If the host closes their tab, the game ends for everyone.
- Uses the free public PeerJS server. A few strict networks (some work or school Wi-Fi) can block the connection.
