Tornadoes occur randomly with a chance of 1:50.000. They always spawn at most 16 blocks in every direction away from a player. As they chase
players and can yeet entities you should avoid making contact with them or you might be blown away.

### Lifetime

Tornadoes spawn with a duration between 1-2 minutes. After this time has passed, they disappear into thin air. Using a [[TornadoCleaner]]
reduces the lifetime.

### Picking up Blocks

Tornadoes can pick up a block if it has no block entity and a blast resistance <= 30. The block then gets converted into a
FallingBlockEntity and rides 100 ticks on the tornado. It is then dropped. On disappearing, any picked up blocks are dropped.

This behaviour can be disabled using `/gamerule mobGriefing false`.