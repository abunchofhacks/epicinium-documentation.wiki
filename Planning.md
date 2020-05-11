In this [phase](Time), players have time to think about the *orders*
they will give their [tiles](Tile) and [units](Unit).
At the end of the planning phase, players hand in up to 5 orders,
which are added to their existing list of orders;
if any tile or unit now has two orders, the oldest order is discarded.

Tiles can be given
[Produce](Tile#produce),
[Expand](Tile#expand),
[Upgrade](Tile#upgrade)
[Cultivate](Tile#cultivate)
and [Stop](Tile#stop) orders.
Units can be given
[Move](Unit#move),
[Focus](Unit#focus),
[Bombard](Sapper#bombard),
[Shell](Tank#shell),
[Bomb](Zeppelin#drop-gas),
[Shape](Rifleman#trenches),
[Settle](Settler#settle)
and [Stop](Unit#stop) orders.

These orders are executed in the [Action phase](Action).

## Empty orders

A player can also insert an empty order between two other orders,
causing execution to skip them and continue with the next player.
This can be useful to artificially delay the execution of a combat ability.
