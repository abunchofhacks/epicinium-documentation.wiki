In this [phase](Time), non-neutral populated [tiles](Tile) are active.

Each [City](City), [Town](Town) and [Farm](Farm) tile
may gain one powered stack if the total *niceness* of its
[surroundings](Map) is greater than the tile's current power.
For each such tile
every [Grass](Grass) and [Forest](Forest) tile
that is not covered by [snow](Snow)
provides one point of niceness
and every Water tile, [Crops](Crops) tile and snowed tile
provides half a point of niceness.
The total is rounded down.
If a tile would gain a powered stack but it already has reached its maximum
amount of stacks, one of the unpowered stacks becomes powered.
If all its stacks are powered, a tile does not grow any further.

After all City, Town and Farm tiles are done growing,
[Barracks](Barracks) and [Industry](Industry) tiles can grow.
For each such tile
every City tile owned by the same player
provides one point of niceness.

After all Barracks and Industry tiles are down growing,
[Airfield](Airfield) tiles can grow.
For each such tile
every Industry tile owned by the same player
provides one point of niceness.

Lastly,
every Town or Industry tile
generates income for each of its powered stacks
and every [Crops](Crops) tile is consumed for income.
