The Settler unit is a civilian [unit](Unit) that can create new [Settlements](Settlement).
It is produced at a [City](City) tile for a cost of 1.
It has a movement speed of 1 and a vision radius of only 2.
The settler has only 1 hitpoint and cannot attack.

## Move

The Settler unit can [as usual](Unit#Move) but cannot attack.
If it would move into an enemy ground unit, it will simply stop moving instead.
Other units will attack the Settler unit as normal.
Note that because the Settler only has 1 figure with 1 hitpoint,
it is extremely susceptible to [attacks of opportunity](Unit#Attack-Of-Opportunity).

## Settle

For a cost of 4,
the Settler unit can settle on a [Grass](Tile#Grass), [Dirt](Tile#Dirt), [Desert](Tile#Desert), [Stone](Tile#Stone) or [Forest](Tile#Forest) tile,
replacing that tile and itself with a Settlement tile with 1 building.
