In this [phase](Time),
[unoccupied](Tile#occupied) populated [tiles](Tile)
are active.

Each [City](City), [Town](Town) and [Farm](Farm) tile
may gain one powered building if the total *niceness* of its
[surroundings](Map) is greater than the tile's current power.
For each such tile
every [Grass](Grass) and [Forest](Forest) tile
that is not covered by [snow](Snow)
provides one point of niceness
and every [Water](Water) tile, [Crops](Crops) tile and snowed tile
provides half a point of niceness.
The total is rounded down.
If a tile would gain a powered building but it already has reached its maximum
amount of buildings, one of the unpowered buildings becomes powered.
If all its buildings are powered, a tile does not grow any further.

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

Then,
every City, Town and Industry tile
generates income for each of its powered buildings
and every [Crops](Crops) tile is consumed for income.

Lastly,
spaces may gain or lose [weather effects](Weather#weather-effects)
such as [Frostbite](Frostbite)
due to tile changes that happened in the [Action phase](Action),
and randomized weather effects such as [Firestorm](Firestorm)
are redistributed.
