The Tank unit is an armored [unit](Unit) that can fulfil both offensive and defensive roles.
It is produced at [Industry](Industry) tiles
for a cost of 15.
It has a standard [movement speed](map#movement-speed) of 3
and a [vision radius](Map#vision) of 4.
Each tank has 3 hitpoints and fires 1 shot dealing 1 damage.

The one extra hitpoint makes the Tank unit very resilient to attacks from smaller units.
The Tank unit is mechanical and cannot benefit from [Trenches](Trenches) tiles.

## Move

The Tank unit moves and attacks [as usual](Unit#move).

After a Tank unit has moved, it deals trample damage to the tile it has moved to.
Each tank fires 1 shot dealing 1 damage.
This damage is dealt in an [indiscriminate damage step](Damage#indiscriminate)
involving only the tile.

## Focus

The Tank unit has the [Focus](Unit#focus) ability.

## Shell

Shell is a damage ability with a range of 1.
Each tank fires 1 shot dealing 3 damage.
This damage is dealt in an [indiscriminate damage step](Damage#indiscriminate),
which means it can also hit friendly units or buildings.
After the first volley, each tank fires 1 more shot dealing 3 damage
in a second indiscriminate damage step.
