In this [phase](Time), non-neutral populated [tiles](Tile) are active.

Each [City](City) and [Settlement](Settlement) tile
may gain one powered stack if the total *niceness* of its
[surroundings](Map) is greater than the tile's current power.
For each such tile
every [Grass](Grass) and [Forest](Forest) tile
that is not covered by [snow](Snow)
provides one point of niceness
and every other natural or snowed tile provides half a point of niceness.
The total is rounded down.
If a tile would gain a powered stack but it already has reached its maximum
amount of stacks, an unpowered stack is replaced with a powered stacks.
If all its stacks are powered, a tile does not grow any further.

After all City and Settlement tiles are done growing,
[Barracks](Barracks) and [Industry](Industry) tiles can grow.
For each such tile
every City or Settlement tile owned by the same player
provides one point of niceness.

After all Barracks and Industry tiles are down growing,
[Airfield](Airfield) tiles can grow.
For each such tile
every Industry tile owned by the same player
provides one point of niceness.

Lastly,
every City or Industry tile
produces income for each of its powered stacks.
