Each [space](Map) can contain up to 2 stacks of Gas.

If Gas is present on a space,
it lowers the hitpoints of [tiles](Tile) and ground [units](Unit)
in that space by 1 (down to 1),
making them more vulnerable to [damage](Damage).

In the [Decay phase](Decay),
Gas deals 3 shots of 1 damage
to tiles and ground units
in an [indiscriminate damage step](Damage#indiscriminate).
After this damage is dealt, all spaces with Gas lose 1 stack of Gas.
Spaces that had 2 stacks of Gas cause surrounding spaces
to have at least 1 stack.
The humidity of spaces that still have Gas drops by 10 percent point,
but not below 39 percent.

Gas can be dropped by [Zeppelin](Zeppelin) units.
Gas is also leaked by Zeppelin units,
[Industry](Industry) tiles and [Airfield](Airfiled) tiles
when they are destroyed.
