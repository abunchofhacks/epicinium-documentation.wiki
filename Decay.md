In this [phase](Time),
units and tiles in [spaces](Map) with negative effects take damage.

If the space is affected by the [Death](Death) effect,
every [unit](Unit) in that space dies
and the [tile](Tile) in that space is destroyed if it is destructible.
If the space is affected by [Firestorm](Firestorm),
the Firestorm deals 3 shots of 2 damage each
to the tile and any ground and air units in that space
in an [indiscriminate damage step](Damage#indiscriminate).
If the space has at least 1 [Gas](Gas),
the Gas deals 3 shots of 1 damage
to any ground unit in that space
in a separate indiscriminate damage step.

Afterwards, all spaces that have Gas lose 1 Gas.
Spaces that had 2 Gas
cause surrounding spaces to gain up to 1 Gas.
The [humidity](Humidity) of spaces that still have Gas
drops by 1.
