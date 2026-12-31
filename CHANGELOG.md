# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Type your guess on your turn. Right or wrong, the turn moves to the next player.
- Give Up button that shows who you were.
- Optional turn timer (1, 1.5, 2 or 3 minutes) set by the host.
- Host-only Skip Player button for players who disconnect on their turn.
- Low-poly, pixelated 3D campfire scene with players sitting around the fire.
- Name tags over each player's head.
- Game screen is the full campfire scene. Everyone wears a headband with their famous person's photo card (yours shows "?").
- Camera starts each turn zoomed out, then zooms in on the current player's face and card. The current player gets a first-person view of the others.
- Name bubble above the current player's card, shown only to the players answering, so you can answer even if you know the name but not the face.
- Other players' cards are pixelated into big blocks until that player guesses or gives up.
- Finished players get a ✅ (guessed) or 🏳️ (gave up) on their name tag.
- Campfire and night sounds (fire crackle, crickets, owl), generated in the browser, with a mute button.
- Avatar options in the lobby: 3 head shapes, 6 skin tones, 12 hairstyles and 8 hair colors.

### Changed

- Only the current player can act. The Next Turn (pass) button is gone.
- Buttons and labels use Title Case.
- The card grid is gone from the game screen; the fire scene replaces it.
- Renamed the project to Hangout Huddle. Who Am I? is now its first game.

## [0.1.0] - 2026-12-31

### Added

- Create a game with a 4-letter code and share link, or join with a code.
- 2+ player "Who Am I?" game: see everyone's famous person except your own.
- Turn order, "Next turn" and "I got it! / Reveal me" buttons, and "New round" for the host.
- Mixed, modern and historical decks with photos from Wikipedia.
- Rejoin with the same name after a refresh.
