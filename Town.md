The Town tile generates income when surrounded by nature.
The Town tile can be built by a [Settler](Settler) unit
at the cost of 10.
Its default maximum size is 3,
but this can be increased to 5 by [upgrading](Tile#upgrade) it twice.
Its [vision radius](Map#vision) is 2.
Each building of a Town tile has 2 hitpoints.
When destroyed, a Town tile becomes a [Rubble](Rubble) tile.

Town tiles generate income at [night](Night).
Like [City](City) tiles,
a Town tile will only gain power at night
if its [surroundings](Map) are sufficiently natural;
the number of [Grass](Grass) tiles
that are not covered by [Snow](Snow),
plus the number of [Forest](Forest) tiles,
plus half the number of [Water](Water) and [Crops](Crops) tiles (rounded down),
must be greater than its current power.
A Town tile that is [occupied](Tile#occupied) by an enemy unit
does not generate income and does not gain power.

During the Autumn weather phase, a Town tile emits 1 [Chaos](Chaos).

## Produce

The Town tile can [produce](Tile#produce) a [Settler](Settler) unit
at the cost of 5.
The produced Settler unit will always have 1 figure,
regardless of the current power of the Town tile.

## Upgrade

The Town tile can [upgrade](Tile#upgrade) itself
at the cost of 10.

The Town tile can upgrade to a [City](City) tile
at the cost of 40.
