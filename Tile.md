A **tile** occupies a space on the [map](Map).
A tile can have some number of buildings, trees or mountains on it,
that can be lost when they take damage in a [damage step](Damage).
When a tile loses all of its buildings or trees,
it is destroyed and becomes a different type of tile.

Populated tiles have a certain amount of *power*,
which is the number of buildings on the tile
that have lights on.
Power is spent when executing an order such as producing a unit.
A tile may gain power at [night](Night) based on its surroundings.

There are nine types of neutral tiles:
[Grass](Grass),
[Dirt](Dirt),
[Desert](Desert),
[Rubble](Rubble),
[Forest](Forest),
[Trenches](Trenches),
[Ridge](Ridge),
[Mountain](Mountain),
and [Water](Water).

There are six types of populated tiles:
[City](City),
[Town](Town),
[Farm](Farm),
[Barracks](Barracks),
[Industry](Industry),
and [Airfield](Airfield).

There are two types of unpopulated ownable tiles:
[Soil](Soil)
and [Crops](Crops).

## Produce

Some populated tiles can produce [units](Unit).
The size of the unit is determined by the power of the tile;
the unit will consist of one figure for each powered building the tile has.
Producing a unit lowers the power of the tile by the number of figures created.

The tile must have at least one power.
When producing a ground unit (or an air unit),
either the tile itself or the target tile must not be occupied
by a ground unit (by an air unit, respectively).
The owner must also have sufficient funds to produce the unit.
If the tile fails to produce a unit for any of these reasons,
the tile will try again in subsequent turns.

When producing a unit on an adjacent tile,
the produced unit will be created on the producing tile itself
and then [move](Unit#move) to the target tile if possible,
[bypassing](Unit#bypass-move) any friendly units on the producing tile.
The produced unit cannot attack when moving this way,
but unless it is bypassing a friendly unit
it may be subject to an [attack of opportunity](Unit#attack-of-opportunity).

## Expand

Some populated tiles can expand, transforming adjacent tiles into new populated tiles.
Only [Grass](Grass), [Dirt](Dirt), [Forest](Forest), [Soil](Soil) and [Crops](Crops) tiles can be expanded upon.

The tile must have at least one power
and the target tile cannot be occupied by a ground unit.
The owner must also have sufficient funds to perform the expansion.
If the expansion fails for any of these three reasons,
the tile will try again in subsequent turns.

When a tile is built this way, any [Frostbite](Frostbite) or [Firestorm](Firestorm) present on that tile is removed.

## Upgrade

Some populated tiles can upgrade to become other populated tiles.
The resulting tile will have one unpowered building,
regardless of the tile's current size or power.
Other tiles can upgrade themselves to increase their size;
this depletes all of the tile's current power.

The tile must have at least one power and cannot be occupied by a ground unit.
The owner must also have sufficient funds to perform the upgrade.
If the upgrade fails for any of these three reasons,
the tile will try again in subsequent turns.

When the tile is upgraded this way, any [Frostbite](Frostbite) or [Firestorm](Firestorm) present on that tile is removed.

## Cultivate

Some populated tiles can cultivate, transforming all surrounding tiles.
Only [Grass](Grass), [Dirt](Dirt), [Forest](Forest), [Soil](Soil) and
[Crops](Crops) tiles can be cultivated upon.

Tiles that are occupied by a ground unit or that are owned by the player
that gave the order are not transformed.

The cultivating tile must have at least one power;
if it does not have enough power,
the tile will try again in subsequent turns.
Some tiles will automatically cultivate when they are built.

## Stop

All tiles can be given a Stop order.
A tile given a stop order will not act on its own during its turn.

Stop orders may be useful if you wish to cancel a previously given order
without giving it a new produce, expand, upgrade or cultivate order.

## Occupied

Populated tiles that are occupied by enemy [units](Unit)
cannot execute any orders
except Stop orders
and do not gain power or generate income at [night](Night).
