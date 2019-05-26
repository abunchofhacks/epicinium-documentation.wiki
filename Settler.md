The Settler unit is a civilian [unit](Unit) that can create new [City](City), [Town](Town), [Farm](Farm) and [Outpost](Outpost) tiles.
It is produced at a City, Town, Farm or Outpost tile
for the cost of 5.
It has a [movement speed](map#movement-speed) of 3
and a [vision radius](Map#vision) of only 2.
The settler has only 1 hitpoint and cannot attack.

## Move

The Settler unit can move [as usual](Unit#move) but cannot attack.
If it would move into an enemy ground unit, it will simply stop moving instead.
Other units will attack the Settler unit as normal.
Note that because the Settler only has 1 figure with 1 hitpoint,
it is extremely susceptible to [attacks of opportunity](Unit#attack-of-opportunity).

## Settle

The Settler unit can settle on a [Grass](Grass), [Dirt](Dirt), [Forest](Forest), [Soil](Soil) or [Crops](Crops) tile,
replacing that tile and itself with a new tile with 1 building.
This also removes any [Frostbite](Frostbite) or [Firestorm](Firestorm) present on the tile.

At no cost,
the Settler unit can settle an Outpost.

For a cost of 5,
the Settler unit can settle a Farm.

For a cost of 10,
the Settler unit can settle a Town.

For a cost of 20,
the Settler unit can settle a City.
