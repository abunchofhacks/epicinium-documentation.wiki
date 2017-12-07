In this [phase](Time),
units and tiles in [spaces](Map) with negative effects take damage.

If the space has a [Death](Death) marker,
every [unit](Unit) in that space dies
and the [tile](Tile) in that space is destroyed if it is destructible.
If the space has a [Firestorm](Firestorm) marker,
the Firestorm deals 3 shots of 2 damage each
to the tile and any ground and air units in that space
in an [indiscriminate damage step](Damage#indiscriminate).
If the space has at least 1 stack of [Gas](Gas),
the Gas deals 3 shots of 1 damage
to any ground unit in that space
in a separate indiscriminate damage step.

Afterwards, all spaces that have Gas lose one stack.
Spaces that had 2 stacks of Gas
cause surrounding spaces to have at least 1 stack of Gas.
The humidity of spaces that still have Gas drops by 10 percent point,
but not below 40 percent.
