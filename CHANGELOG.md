# Changelog

Player-facing notes for each Shardlands release. Work in progress is listed under **Unreleased** and ships together in the next update.

## Unreleased

### Fixed
- Google sign-in no longer fails with a bare "Error (auth/internal-error)". When an ad blocker, privacy setting or network filter blocks Google's sign-in script, the Account screen now says so and points you to email sign-in, which still works. Opening the game straight from a file now explains that it needs to be served over http(s).

## Alpha 1.0.1 (2026-12-14)

### New
- The tutorial now continues into the **Shrine of Binding**: enter it, learn the Tether, lift something with it, and clear the shrine. Journeys that already finished the tutorial are not affected.

### Fixed
- **Monster camps no longer have invisible walls.** Every camp carried the hidden colliders of the original Bramblin camp (a ring of stakes and a tent roof), even camps that look nothing like it. They are gone.
- Camp structures now block you where they look solid and nowhere else: tents are shaped like tents, the shipwreck's collision is no longer turned sideways, the igloo is dome-shaped, the hawk spires taper, and ice spikes, snow mounds and the cauldron are solid.
- Monsters no longer spawn inside camp tents, huts or walls.
- The campfire cooking spot and updraft are on the fire itself, and the Construct Outpost (which has no fire) no longer offers a cooking spot.
- **Using things is more accurate.** The E prompt prefers what you are facing over something slightly closer beside or behind you, and pressing E acts on what is in front of you at that moment rather than what was there a split second earlier.
- Melee swings that clip the side of a large enemy now land, instead of only counting when its centre is in front of you.
- **The Tether no longer goes through walls.** Objects you hold are stopped by the ground, rocks, trees, buildings, camp structures and shrine walls, sliding along them instead of passing through. You can only grab what you can see, and if a wall comes between you and what you are holding, the Tether lets go.
- **Held objects move like real objects.** They have real momentum, so a release throws them as fast as you were actually moving them, and pushing a held object into other loose objects shoves them aside instead of overlapping them.
- **Creatures collide properly with solid things.** Monsters and animals now keep their whole body out of rocks, walls and camp structures (they used to sink in by a quarter of their width), can no longer be knocked through thin walls or shrine walls, and bump into crates, carts and your machines instead of walking through them, nudging light ones aside.

### Changed
- **Armour looks like armour.** Each set now has its own pieces on your hero instead of only recolouring the tunic: the Soldier's set has a breastplate, gold-rimmed pauldrons, tassets, vambraces and greaves; Flamebreaker has dark spiked plates with glowing ember seams; Snowquill a quilted coat, fur mantle, cuffs and boots; Shadowstep crossed straps, a half-cape and wrappings; Skywarden white plate with a jade gem and feathered shoulders; Climber's a leather vest, rope coil, knee pads and spiked boots; and the Tidecaller, Coralguard, Abyssal, Hero's and Scuba sets each have their own too. Inventory and shop icons show the real pieces.
- Camp designs: the Skull Fort has a solid log wall with rails, Bog Stilt-Huts have porches you can climb up to by ladder and walk under, tents and the igloo have doorways, and Wrecker's Cove has a proper beached hull.
- Daytime is less glaring: the midday sun and sky light are softer and the horizon haze is less white. Dawn, dusk and night are unchanged.
- You start knowing only the **Basic Car** blueprint. The Glider Plane, Helicopter and Sailboat are now found in the open chests beside monster camps (the Sailboat also in the sunken coral chest). Existing journeys lose these three free starter blueprints; blueprints you earned are kept.
- Blueprints can only be learned once you have **Autobuild**. A blueprint found before then is salvaged into an Energy Charge, and the trader's blueprints wait until you have it. Camp chests refill with each Crimson Moon, so nothing is lost for good.
- **Faster rendering.** Scenery hidden in the distance haze is no longer drawn, rocks and wild plants are drawn only for nearby parts of the map, and far-off trees use simpler shapes. Around towns and forests this cuts the work per frame by roughly three quarters (about 5,000 draw calls down to about 1,000, and about half the triangles).

## Alpha 1 (2026-12-14)

The first numbered build of Shardlands.

### New
- **Accounts and cloud saves.** Sign in with Google or with email and password from **Account** on the title screen or pause menu. Your journey is saved to the cloud as well as your browser, so you can continue it on another device.
- The version name is shown on the title and pause screens.

### Fixed
- The game no longer crashes when a spin attack breaks your weapon. The weapon now breaks properly and you switch to your strongest remaining one.

### Already in the game
Open world with climbing and gliding, sky islands and the Hollow Citadel, shrines, the Tether, Fuse and other abilities, contraptions and blueprints, bows and rune arrows, 12 shields, armour sets, villages, fishing, cooking (23 recipes), 9 kinds of monster camp, the Crimson Moon, the four Sages, and the Dawnfield tutorial.
