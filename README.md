# Element Royale

A real-time card battle game in the browser. All 118 elements are cards: build a deck of 8, drop them on the arena and take down the enemy towers.

**Play:** https://aimankahruddin.github.io/element-royale/

## Play with a friend

1. Open **Friends** and press **Share room link**.
2. Your friend opens the link on any phone or computer. No account needed.
3. They show up under **Online now**. Press **Challenge**.

## How it works

- `index.html` is the whole game.
- The site is served from the `gh-pages` branch, so changes go to both `main` and `gh-pages`.
- Friend battles connect the players' browsers directly (WebRTC). The free public PeerJS server only introduces them.
- Progress is saved in each player's browser. Profile > Save code moves it to another device.
- `database.rules.json` is for a possible later version with Google login on Firebase. The current site does not use it.

PeerJS is included under the MIT License.
