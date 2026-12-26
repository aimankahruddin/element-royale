# Element Royale

An educational card battle game in the browser. All 118 elements are cards: build a deck of 8, drop them on the arena, take down the enemy towers, and learn chemistry along the way.

**Play:** https://aimankahruddin.github.io/element-royale/

## Learn while you play

- **Learn tab:** 9 short lessons with quizzes, in English and Bahasa Melayu: the atom, electron arrangement, groups and periods, Groups 1, 17 and 18, Period 3, transition elements, ions and bonding.
- **Brain boost:** in a solo battle, answer a question to win 3 elixir. The battle waits.
- **Chests and battle reviews:** right answers pay extra gold.
- **Every card teaches:** electron arrangement, ions, and why the card plays the way it does.
- **Mistakes come back** until they are fixed, and the learning report can be copied for a teacher.

The Malay chemistry terms have not been checked by a teacher yet.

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
