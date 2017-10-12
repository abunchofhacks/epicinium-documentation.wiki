A **tile** occupies a space on the [map](Map).
Some tiles consist of between 1 and 5 *figures*.
These figures can take damage and be killed during [indiscriminate damage steps](Damage#indiscriminate).
When a tile is involved in a damage step and has no figures at the end,
it is destroyed and becomes a different type of tile.

There are eight types of neutral tiles:
[Grass](Grass),
[Dirt](Dirt),
[Desert](Desert),
[Stone](Stone),
[Forest](Forest),
[Trenches](Trenches),
[Mountain](Mountain),
and [Water](Water).

There are five types of populated tiles:
[City](City),
[Settlement](Settlement),
[Barracks](Barracks),
[Industry](Industry),
and [Airfield](Airfield).

## Produce

Some populated tiles can produce [units](Unit).
The size of the unit is determined by the power of the tile;
the unit will consist of one figure for each powered building the tile has.

When producing a ground unit (or an air unit),
the tile must have at least one power and cannot already be occupied
by a ground unit (by an air unit, respectively).
The owner must also have sufficient funds to produce the unit.
If the tile fails to produce a unit for any of these three reasons,
the tile will try again in subsequent turns.

## Expand

Some populated tiles can expand, transforming adjacent tiles into new populated tiles.
Only [Grass](Grass), [Dirt](Dirt), [Desert](Desert), [Stone](Stone) and [Forest](Forest) tiles can be expanded upon.

The tile must have at least one power
and the target tile cannot be occupied by a ground unit.
The owner must also have sufficient funds to perform the expansion.
If the expansion fails for any of these three reasons,
the tile will try again in subsequent turns.

## Upgrade

Some populated tiles can upgrade to become other populated tiles.
The resulting tile will have one unpowered building,
regardless of the tile's current size or power.

The tile must have at least one power and cannot be occupied by a ground unit.
The owner must also have sufficient funds to perform the upgrade.
If the upgrade fails for any of these three reasons,
the tile will try again in subsequent turns.

## Stop

All tiles can be given a Stop order.
A tile given a stop order will not act on its own during its turn.

Stop orders may be useful if you wish to cancel a previously given order
without giving it a produce, expand or upgrade order.
