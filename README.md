# Gen2WorldBuffSync (ASE)

Genesis 2 missions give the whole server a timed **world buff** (XP, taming speed, harvesting, crop growth, egg hatching, baby maturing, mating interval, wild dino damage down, tamed dino damage up, stamina, health regen, food/water, hexagons) in **Gamma / Beta / Alpha** strengths.

This plugin shares those buffs with **every server in the cluster**:

- The server where a mission earns a buff saves it to MySQL and logs what it does, its stacks and how long it lasts.
- Every other server adds the same buff, same strength and stacks, and it **ends at the same moment** everywhere.
- Buffs are added with ARK's own world-buff function, so the game's rules apply on every map: a stronger buff replaces a weaker one, a weaker one can't replace a stronger one, repeats stack up to the limit.
- Uses **Genesis 2's world buff scaling** (WorldBuffScalingEfficacy) on every server, so a buff works exactly as it does on Genesis 2.
- Gen2-only buffs (mutagen, asteroids, canoe skins) stay on Genesis 2.

## Install
1. Unzip into `ShooterGame\Binaries\Win64\ArkApi\Plugins\` (creates the `Gen2WorldBuffSync` folder) on **every** server.
2. Create one MySQL database for all servers and fill in `MySQL` in `config.json`. Tables are created automatically.
3. Each server is identified by its session name automatically.

## Notifications (chat)
- 13 seconds after joining a map, each player gets one line: "Use /buffs to see which Gen2 Cluster Buffs are active."
- No message is sent when a mission is completed, so nobody is told a mission was done - players check `/buffs`.

## Commands
- `gen2worldbuffsync.rates` (console/admin): current XP, taming, harvest, crop, breeding, damage, drain and loot rates on this map.
- `/buffs` (players): every active Gen2 Cluster Buff - the mission, its hardness (Gamma easy / Beta medium / Alpha hard), the effect and what it does, and time left.
- `gen2worldbuffsync.list` (console): writes every world buff, its strength, duration and effects to the log.

See `config-commented.jsonc` for all settings.
