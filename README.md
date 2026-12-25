# Element Royale

A real-time card battle game in the browser. All 118 elements are cards: build a deck of 8, drop them on the arena and take down the enemy towers.

**Play:** https://aimankahruddin.github.io/element-royale/

## Files

- `index.html` is the whole game.
- `database.rules.json` holds the security rules for online play.

## Turn on Google login and friend battles

All of this happens at https://console.firebase.google.com on the free Spark plan.

1. Create a project.
2. **Authentication** > Sign-in method > **Google** > Enable. Then Settings > Authorized domains > add `aimankahruddin.github.io`.
3. **Realtime Database** > Create database, in **locked mode**. Open its **Rules** tab, replace everything with the contents of `database.rules.json`, and publish.
4. **Project settings** > Your apps > **Web** (`</>`). Register the app and copy the `firebaseConfig` it shows.
5. In `index.html`, find `const FIREBASE_CONFIG=null;` and replace `null` with that config. It must include `databaseURL`.

The config is safe to publish. Never publish a service account key.
