# Shardlands

A 3D third-person open-world action-adventure browser game (inspired by the feel of BotW/TotK, but every name, item and character is original — keep it that way: no Nintendo names or IP).

## Layout
- Everything lives in **one file: `index.html`** (~740 KB, ~4,900 long lines). Styles in `<style>` blocks in the head, all game code in the last `<script>`.
- Three.js **r128** is loaded from cdnjs (`three.min.js`). Fonts: Google Fonts Cinzel + Rajdhani.
- No build step. Open `index.html` in a browser, or serve the folder: `python3 -m http.server` → http://localhost:8000
- Saves go to `localStorage` (key starts with `shardlands`); controls in `shardlands_controls_v1`.

## How the code is organised
The script is split into sections with banner comments, e.g.
`/* ================= fishing ================= */`. Search for the banner to find a system.
Later sections are "modules" that extend earlier code by **wrapping function declarations**:
```js
{const _old=openChest;openChest=function(ch){ /* new behaviour */ return _old.apply(this,arguments)}}
```
So a function's real behaviour may be spread over several wrappers — grep for `name=function` as well as `function name(`.
The last section, `/* ================= loop ================= */`, holds the main loop; per-frame hooks are called from the line containing `heroShield();tutTick(rdt);renewTick(rdt);fishTick(rdt);buffTick(rdt);`.

## Key globals and names
- `PL` player state (hp in quarter-hearts, `hearts`, `stam`/`stamMax`, `mana`, `temp` = bonus hearts, `buff`), `HERO` = player rig.
- `G` is the gravity constant (26) — the icon function is `GI(name,col,size)`, not `G`.
- `time` = in-game days (`DAYLEN=720` s per day). `WL` = water level. `terrainH(x,z)` ground height, `regionAt(x,z)` → index into `REG`.
- World objects: `towers`, `shrines`, `camps`, `chests`, `villages`, `islands`, `enemies`, `drops`, `shots`, `interact`.
- Data tables: `WP` weapons, `BOWS`, `SHIELDS`, `ARMSETS`, `IT` items, `LOOT`, `EDEF` enemies, `CAMPT` camp types, `FISHES`, `MEALS` cooking recipes (note: `RECIPES` is the blueprint table, not cooking), `FX` food buffs.
- `flags` = persistent world/progress state (saved). Recent systems keep their state there: `flags.renew` (Crimson Moon), `flags.recipes`, `flags.fishLog`, `flags.tut` (tutorial step or `'done'`), `flags.eq` (worn armour).
- Collisions: `gAdd(o)` adds a collider; helpers `circCol(x,z,y,r,h,opts)` and `boxCol(x,z,y,w,d,h,rotY,opts)`; `groundAt(x,z,y)` finds what you stand on. Visual geometry must match its collider (players have reported clipping before).

## Systems added recently (newest last)
Hero model + action animations + vehicle HUD, bow models, 12 shields with durability (parry = no wear), spawn tutorial with training dummy, Crimson Moon (every 6–12 days all defeated monsters return and chests refill), fishing, cooking v2 (23 recipes, timed buffs, elixirs), 9 monster camp types with locked camp chests, armour resist fixes, tower balcony/floor colliders, accounts + cloud saves (Firebase).

## Accounts and cloud saves (Firebase)
- Config: `window.SHARDLANDS_FIREBASE` in the small `<script>` before Three.js. Empty `apiKey` = local saves only, and the Account screen says cloud saves are not set up.
- A `<script type="module">` loads the Firebase v10 SDK from gstatic and exposes `window.SLCloud` (`enabled`, `status`, `user`, `on(cb)`, `google()`, `emailIn/emailUp(email,pw)`, `reset(email)`, `signOut()`, `pull()`, `push(data,ts)`). Module scripts run after the game script, so the game listens for the `slcloud` event.
- Game side: section `cloud accounts: sign-in screen and Firestore save sync`. It wraps `save` (stamps `KEY+'-ts'`, queues an upload), `setPause` and `startGame`, and adds the `#acct` screen plus Account buttons on the title and pause menus.
- Firestore: one doc per player, `saves/{uid}` = `{data: <the localStorage save string>, ts, v, updated}`. Rules in `firestore.rules`; `firebase.json` deploys them.

## Versions and releases
- The release name is `VERSION` in the game script, right after `KEY` (currently `'Alpha 1.0.1'`). Players see it on the title and pause screens.
- `main` is the released game, and GitHub Pages serves it. Do not commit work straight to `main`.
- Everyday work goes on the `dev` branch. Every change also adds a line under `## Unreleased` in `CHANGELOG.md`, written for players (New / Changed / Fixed).
- Release only when the owner asks. Then, on `dev`: bump `VERSION` to the name the owner gives (e.g. Alpha 1 → Alpha 1.0.1 → Alpha 2), rename `## Unreleased` to `## Alpha N (date)` and add a fresh empty `## Unreleased` above it. Merge `dev` into `main` and push `main`. The owner then publishes the release on GitHub (Releases > Draft a new release, new tag `alpha-N` on `main`, notes = that changelog section); Claude sessions cannot create tags or releases.
- Never change `KEY` (the save key) in a release: every player's save would vanish. If the save format changes, migrate old saves in `applySave`.

## Working on it
- After editing, syntax-check the game script:
  `python3 -c "import re;s=open('index.html').read();open('/tmp/a.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])" && node --check /tmp/a.js`
- Then test in a real browser (WebGL needed). Use the browser console for errors.
- Keep the game a single self-contained file unless the owner asks to split it.
- UI style: "ancient-futuristic" relic theme — dark teal panels, bronze borders `#c9a25a`, jade glow `#5ff5d8`/`#7dffc8`, Cinzel headings. No emoji: use `GI('name')` glyphs.
