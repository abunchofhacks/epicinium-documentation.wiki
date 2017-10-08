![Riflemen, Machinegunners, Sappers, Tanks, a Settler and a Zeppelin](https://i.imgur.com/LPXeozA.png "Riflemen, Machinegunners, Sappers, Tanks, a Settler and a Zeppelin")

A **unit** consists of between 1 and 5 *figures*.
When a unit attacks, each of its figures will fire;
units with more figures will therefore deal more damage.
Conversely, units with more figures are exponentially harder to kill;
when being attacked each figure is a separate target
and a figure is only killed when it takes an amount of damage
equal to its *hitpoints* in a single [damage step](Damage-step).
A unit can continue to perform orders until it loses all its figures.

### Move

All units can move.

Units that can attack will automatically do so when attempting to move
into a space that is occupied by an enemy ground unit.

### Focus

All units that can attack have the Focus ability.

## Rifleman

The Rifleman unit is the bread and butter of any army.
It can be produced at a City or Settlement tile for a cost of 3.
Its movement speed is 4, one more than most other units,
and it has a vision radius of 4.
Each figure in a Rifleman unit has 2 hitpoints
and fires 1 shot that deals 1 damage.

Besides being cheap and fast, its main strength lies in its size;
when produced at a City tile with 5 power, it will have 5 figures.

### Capture

The Rifleman unit is the only unit that can capture tiles,
which makes it a crucial part of any non-destructive strategy.
To successfully capture a tile, the rifleman unit must consist of at least one rifleman per powered building on the tile.

## Machinegunner

The Machinegunner unit is a strong defense-oriented unit.
It is produced at Barracks tiles for a cost of 6.
Its movement speed is only 2, making it less effective at rushing enemies.
Its vision radius is 4.
Each machinegunner has 2 hitpoints but fires 3 shots per attack, each dealing 1 damage.

The high damage potential of the Machinegunner makes it a very deadly unit,
but its greatest vulnerability is being attacked before it can fire a single shot.

### Trenches

In order to improve their survivability, the Machinegunner unit can dig trenches,
shaping any Grass, Dirt, Desert, Stone or Forest tile into a Trenches tile.
Non-mechanical ground units standing on a Trenches tile become entrenched.
If a unit is attacked while it is entrenched,
the Trenches tile provides 3 *miss chances*, absorbing up to three shots.
Note that being entrenched does not offer any protection
during [indiscriminate damage steps](Damage-step#Indiscriminate) such as those caused by bombardments or [gas](Gas).
The unit stops being entrenched when it moves out of the Trenches tile.

Like [snowed tiles](Weather#Snow), Trenches tiles slow the movement speed of ground units to 1.

## Sapper

The Sapper unit is a long-ranged siege unit.
It is produced at the Barracks tile for a cost of 8.
Its movement speed is 3 and it has a vision radius of 4.
Each sapper only has 1 hitpoint and fires 1 shot dealing 1 damage.

Sappers are very weak in direct combat, but they make up for this with their extremely powerful Bombard ability.

### Bombard

Bombard is a damage ability with minimum range 2 and maximum range 10.
Each sapper fires 1 shot dealing 3 damage.
Damage is dealt in an [indiscriminate damage step](Damage-step#Indiscriminate).

Note that the maximum range of Bombard extends beyond the vision radius of most units.
If a Sapper unit bombards a tile outside of its owner's vision,
its owner does not get to see the outcome of the bombardment.
Conversely, players that have vision of a tile being bombarded
do not see the Sapper unit that is bombarding,
unless they also happen to have vision of the Sapper unit itself.

## Tank

The Tank unit is an armored unit that can fulfil both offensive and defensive roles.
It is produced at Industry tiles for a cost of 10.
It has a standard movement speed of 3 and a vision radius of 4.
Each tank has 3 hitpoints and fires 1 shot dealing 1 damage.

The one extra hitpoint makes the Tank unit very resilient to attacks from smaller units.
Note that the Tank unit is mechanical and thus cannot benefit from Trenches tiles.

### Shell

Shell is a damage ability with a range of 1.
Like Bombard, each tank fires 1 shot dealing 3 damage in an indiscriminate damage step.

## Settler

The Settler unit is a civilian unit that can create new Settlements.
It is produced at a City tile for a cost of 1.
It has a movement speed of 1 and a vision radius of only 2.
The settler has only 1 hitpoint and cannot attack.

### Settle

For a cost of 4,
the Settler unit can settle on a Grass, Dirt, Desert, Stone or Forest tile,
replacing that tile and itself with a Settlement tile with 1 building.

## Zeppelin

The Zeppelin is the only air unit in the game.
It can be produced at an Airfield tile for a cost of 20.
It has a movement speed of 1, but a vision radius of 10.
The zeppelin has 3 hitpoints.

### Air units

As an air unit, the Zeppelin unit cannot attack or be attacked.
Zeppelins can only be harmed by indiscriminate damage abilities
such as Bombard or Shell, or by [firestorm](Weather#Firestorm).
However, if an air unit is ordered to move into a space occupied by
an enemy air unit, it will crash into it, killing both units instantly.

### Drop gas

The Zeppelin unit can drop 2 stacks of [gas](Gas) onto the space below it.
This ability does no immediate damage.

### Leak gas

In addition, the Zeppelin unit will emit 1 stack of gas when it is killed.
