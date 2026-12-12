# FlorrDpsCal

A free DPS calculator for [florr.io](https://florr.io). Pick a mob and rarity, build your loadout, set your talents, and see your damage per second, kill time and loot time.

**Live site:** https://ekekeek.github.io/FlorrDpsCal/

**In-game overlay:** [FlorrDpsCal Live](https://chromewebstore.google.com/detail/ajajmegbbgacmclhhmolhbkbodhficml) on the Chrome Web Store shows your live DPS, damage share and loot status under the mob you're fighting, plus this calculator's DPS for the petals you have equipped. [Source](https://github.com/EKEKEEK/florr-live-overlay).

## What it covers

- Every petal, with stats from the Fandom and wiki.gg wikis
- Talents (Reload, Petal Health, Duplicator, Summoner and the rest)
- Lentil homing and distance, Yin Yang aiming, Glass's 1-second hit interval, Bur's armor cut
- Paste a build written like `5ulight 3mlentil ubur` (Huo_guo_tu31's format) or a FlorrDpsCal link
- Summon petals: Beetle Egg, Ant Egg and Mysterious Stick, including how many hits each summon survives
- Mob stats, drop rates at every mob rarity, and where each petal drops
- English, 中文, Español, Русский
- Works on phones

## How the math works

- **20 server ticks a second.** Since the October 2025 update the server can't tick faster than 0.05s (Fandom update log), so every reload and delay rounds up to whole ticks. The Accuracy panel also shows the number without tick rounding, which is what other calculators show.
- **Up to 10 hits per tick.** Each hit deals the petal's damage scaled by its health left, minus armor.
- **Bur can push armor below 0.** Below 0, every hit from every petal does that much extra damage (wiki.gg Bur, NamuWiki).
- **Poison doesn't stack.** All your poison together can't beat the strongest poison's rate.
- **Lentil and Yin Yang.** With Lentil, petals fly straight in, and you can set how far you stand from the mob. One Yin Yang line counts as aimed at the mob. Projectiles like Missile and Pearl aren't pulled by Lentil, so they still wait for their orbit spot.
- **Without Lentil**, a petal hits only while its orbit spot is inside the mob. Big mobs cover more of your orbit (about 138° for a Super mob).
- **Mana.** Mana Orbs and Magic Leaves make mana; Magic Stinger, Magic Missile, Blueberries and Magic Stick share it and slow down when it runs short; Magic Eye turns what's left into lightning.
- **Mimic** copies the petal to its left at the Mimic's own rarity (the first slot copies the last petal). **Bean** has a switch for playing with or without teammates nearby.
- **Pharaoh's Crown** counts its six undead Mythic Mummy Beetles; **Champion's Crown** counts as a Super Basic.
- **Ramming** (with Cutter, Sharp Edges and Body Toxicity) and **Clay's charge** are switches under Accuracy, since they depend on how you play.
- Petals that hit several mobs at once (Lightning chains, Uranium, Magic Eye, Broccoli missiles) count only the one mob you fight.
- **Flower mobs**: Mecha Flowers and Gamblers count as flowers, so Iris and Claw do 50% less to them and Uranium 75% less.
- **Flies** dodge 90% of petal hits (poison and lightning still land). **Jellyfish** and **Mecha Spider** shock through petal armor and Poker Chip dodges.
- **Mob health** follows the game's data cards on wiki.gg: one health curve for every mob, with Ultra at ×196,830 since the October 2025 Ultra buff.
- **Highest DPS for my level** in the Talents panel spends the TP your level gives on whatever raises DPS most against your target with your build.
- Petal and mob data were cross-checked against stormlet's calculator (florrdps) as well as Huo_guo_tu31's.
- **Damage and body types (Dec 2026 update):** every petal hits with its type (Normal, Blunt, Pierce, Soft, Lightning, Poison) and every mob has a body type (Normal, Armored, Tough, Soft), using the multipliers from florr.io/utils/damage. The Target Dummy's body type and damage type can be set like in game.
- **Also counted:** Dead Leaf health and reload, Golden Leaf, Clover luck on Dice, all four Card suits, all 28 Dominoes, Claw's bonus above 80% health, Laser's beam, Battery's 3 charges, summons.

Checked against [Huo_guo_tu31's calculator](https://github.com/huoguotu/florr-dps) petal by petal. Without tick rounding, FlorrDpsCal gives 599,771 for the Fandom wiki's Light Bur Lentil build (the wiki lists 599,840) and 219,611 for its Laser Yin Yang build (218,700 listed, without the Lights).

## Credits

Lentil travel time, the orbit arc idea, Coral's split timing and the Square, Dandelion and Talisman numbers come from Huo_guo_tu31's in-game tests and his MIT-licensed calculator. Petal stats come from the Fandom and wiki.gg wikis.

## Privacy: it can't grab your IP

The whole site is the single `index.html` file in this repository. You can read every line of it.

- No server, no database, no accounts, no ads, no analytics, no trackers.
- The page makes **no network requests** after it opens. Even the font is built into the file.
- Your loadout is saved only in your own browser (localStorage) so it's still there next time.

**Check it yourself:** open the site, press F12, open the **Network** tab and reload. The only request is the page itself. Use the calculator as much as you like and nothing else appears.

GitHub Pages hosts the file. Like any website host, GitHub keeps its own server logs. The owner of this repository can't see who visits or their IP address.

## Found a wrong number?

Open an issue with the petal, rarity, target and what you expected. A Target Dummy screenshot helps a lot.

Unofficial fan-made tool. Not affiliated with florr.io or M28.
