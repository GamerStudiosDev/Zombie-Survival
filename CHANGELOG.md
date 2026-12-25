# Changelog



## v2.2.6 (2026-12-25)

- Upgraded embedded "Cataclysm" Alien Overlord boss track from 36 kbps to 112 kbps VBR stereo Opus (re-encoded from original 128 kbps AAC).

## v2.2.5 (2026-12-25)



- Added early-reload sound (click/clack/rattle when pressing R with rounds left in the magazine).



## v2.2.4 (2026-12-22)



- Added the Alien Overlord Rift Shield. While the shield is up the boss takes no damage; stand on all 3 rift crystals to break it for 10 seconds, and each break lets you deal up to 1/3 of the boss's max HP.

- Blocked hits now show a "SHIELDED" floating label, barrier sparks, and a shield-ring flash, without fake damage numbers or damageDealt.



## v2.2.3 (2026-12-21)



- Fixed the defense elemental infusion stacking exploit: the +15% max HP bonus is now granted only once per defense (later throwables only swap the element).

- Removed the fire-during-reload / infinite-ammo exploit: a reload can now only start with an empty magazine and firing is blocked while a reload is active. Shotgun, Bazooka, Rocket Launcher, Railgun, and Flamethrower reload times were cut in half to compensate.

- Fixed the post-victory save/resume exploit: a finished run is flagged in saves and resumes continue into Endless+ instead of re-spawning the final boss and re-awarding its rewards.



## v2.2.2 (2026-12-20)



- Reworked the original "REDLINE" boss theme into a heavier 108 BPM industrial doom arrangement in C Phrygian/tritone.

- Added waveshaped distortion for the bass and lead, colossal stomping kicks, deep sub-drops, heavy snare and anvil/metallic percussion, dark bell/organ tones, and low brass power-chord riffs.

- Rebuilt the boss music as a crushing 16-bar loop with new section slams, dread risers, and tempo-synced scheduling at 108 BPM.



## v2.2.1 (2026-12-18)



- Removed AZALI's music and replaced it with the original 174 BPM Web Audio synth boss theme "REDLINE". AZALI said that a lot of their work is actually commissions for the projects of others or for personal projects of their own; as games will require rights for song use, keeping it would likely cause issues.

- Added Alien Overlord performance optimizations and a Cannon-adaptive prism shield.

- Fixed the flamethrower loop crossfade, stale flame audio cleanup, 250ms ignition retrigger guard, and duplicate game-over sting.



## v2.2.0



- Added persistent breakable, upgradable, and targetable turrets and traps with glow tiers.

- Added throwable-defense elemental infusion.

- Added the Alien Overlord boss and storm weather.

- Added Move Speed/Stamina and Engineering perks.

- Added the Dodge dash and chargeable melee.

- Added the mobile twin-stick HUD.

