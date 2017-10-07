Epicinium is
a game where two or more players fight for control of an area by building
troops at cities and factories, at the cost of the environment.

## Zones

The board consists of a certain number of cells that are placed together
in a grid. Cells are **adjacent** only if they are orthogonally adjacent.
Every cell contains a *tile*, up to one *ground unit* and up to one *air unit*,
as well as various kinds of *markers* and *counters*.
At any given time, a singular unit can occupy a third unit slot on some cell.
Each player can only see the contents of cells that are nearby their own tiles
and units; a cell is within a player's vision if the Euclidean distance between
it and any tile or unit owned by that player is less than or equal to that
token's *vision radius*.

Each player has an amount of *money* and a list of *orders*. These are hidden
from the other players.

## Tokens

**Units** have a type, an owner and between 1 and 5 *stacks*.
If a unit's stacks drops to 0, the unit is killed.
The unit types are:
1. Rifleman
1. Machinegunner
1. Sapper
1. Tank
1. Settler
1. Zeppelin

The unit's type determines its *movement speed*, whether it is an air unit,
its *vision radius* and *hitpoints*, whether it can attack, its *firerate* and
*damage*, what *abilities* it has, its *cost* and whether it is classified as
infantry, mechanical or civilian.

**Tiles** have a type, an owner, between 0 and 5 *stacks*, and *power*,
which indicates how many of its stacks are considered *powered*.
A tile without owner is considered neutral.
The tile types are:
1. Dirt
1. Desert
1. Stone
1. Grass
1. Forest
1. Water
1. Mountain
1. City
1. Settlement
1. Barracks
1. Industry
1. Airfield
1. Trenches

The tile's type determines whether it is *grassy*, *natural* and/or *powered*,
its starting and maximum stacks and power, its *vision* and *hitpoints*,
whether it provides income, whether it contributes to global warming,
whether it can be destroyed and what the result is of its destruction,
whether it is *accessible* by ground, what *abilities* it has, its *cost*,
and whether it can be built upon.

A cell can contain up to one **marker** of each type. The marker types are:
1. Snow
1. Frostbite
1. Firestorm
1. Bonedrought
1. Death

Each cell contains **counters** of the following types:
1. Gas
1. Temperature
1. Humidity
1. Chaos

## Rounds and phases

The game is played in **rounds**, with each round consisting of **phases**:
1. Growth phase
1. Planning phase
1. Action phase
1. Decay phase

Each round is set in a **daytime**, either *early* or *late*. Each early-late
pair forms a *day*. Conversely each late-early pair forms a **season**.
The four seasons (spring, summer, autumn, winter) form a *year*;
this means a year spans four days, but from noon to noon.
The game starts at noon in the beginning of spring. After a board is set up,
the first round takes place at late daytime and starts with the planning phase.

## Early growth phase

The growth phase belonging to the early daytime takes place, visually, in the
dark of night, and is therefore also called the *night phase*.
In this phase, non-neutral powered tiles are active.

Each such tile may gain one powered stack if the total *niceness* of its
surroundings is greater than the tile's current power.
For City and Settlement tiles,
every non-snowed grassy tile provides one point of niceness
and every other natural or snowed tile provides half a point of niceness.
The total is rounded down.
For Barracks and Industry tiles,
every City or Settlement tile owned by the same player
provides one point of niceness.
For Airfield tiles,
every Industry tile owned by the same player
provides one point of niceness.
If a tile would gain a powered stack but it already has reached its maximum
amount of stacks, an unpowered stack is replaced with a powered stacks.
If all its stacks are powered, a tile does not grow any further.

Then, certain tile produce income for each of their powered stacks.

## Late growth phase

The growth phase belonging to the late daytime takes place at noon, right after
a season change. First, the temperature changes based on the current season.
On top of that, a cell's temperature changes by an additional amount called
the **global warming factor** for each chaos counter on that cell.

Furthermore, in the autumn each industry tile causes the humidity of its own
cell and its surrounding cells to drop by 10 percent points.
This effect does not stack with itself; instead only the largest humidity drop
per cell actually takes place. This effect does not lower below 29 percent.
Each powered tile also causes a number of cells to gain a chaos counter;
Industry tiles cause a much larger number of cells to gain chaos counters.
If a tile would gain a chaos counter but one or more surrounding tile have
less chaos, a random such tile will gain the counter instead.
Forest tiles don't gain chaos counters directly but can gain them indirectly.

Additionally, if the temperature in a cell is 60 degrees or more,
the humidity drops by 10 percent point if it is above 30 percent,
and by 5 percent point otherwise.

Then, cells gain or lose markers depending on temperature and humidity.
Snow occurs if the humidity is 50 percent or more and the temperature is
0 degrees or less.
Frostbite occurs if the temperature is -20 degrees or less.
Firestorm occurs if the temperature is 70 degrees or more.
Bonedrought occurs if the humidity is 19 percent or less.
Death occurs if the humidity is 0 percent, if the temperature is 100
degrees or more, or if the temperature is -50 degrees or less.

After these seasonal changes, natural tiles can grow or transform.
Only one effect can take place in each cell.
In cells where the humidity is 39 percent or less, grass tiles become dirt.
If the humidity is 29 percent or less, dirt tiles become desert.
In spring, grass tiles in cells that have temperatures between 10 and 39
degrees (inclusive) and a humidity of 50 percent or more,
have a chance to transform into forest tiles with one unpowered stack,
and forest tiles in such cells have a chance to gain a stack.

## Planning phase

In the planning phase, players have time to think about the *orders* they will
give their players. At the end of the planning phase, players hand in up to 5
orders, which are added to their existing list of orders; if any token now has
two orders, the oldest order is discarded.

**Move** orders tell a unit to move to a specific cell.
It consist of a sequence of cell positions where each two
subsequent cells are adjacent and no other two cells are adjacent.

**Focus** orders tell a unit to attack an adjacent cell if it is occupied,
which also triggers friendly units in cells adjacent to the target cell
to attack that unit.

**Bombard** orders tell a unit to use its ability targeting a certain cell.

**Shell** orders tell a unit to use its ability targeting an adjacent cell.

**Bomb** orders tell a unit to use its ability targeting its own cell.

**Capture** orders tell a unit to capture a tile owned by another player.

**Shape** orders tell a unit to transform the tile it is standing in into a
new type of tile.

**Settle** orders tell a unit to transform itself and the tile it is standing
on into a new type of tile.

**Upgrade** orders tell a tile to transform itself into a new type of tile.

**Expand** orders tell a tile to transform a tile in an adjacent cell.

**Produce** orders tell a tile to create a new unit of a certain type.

**Halt** orders can be used to cancel a previous order.

## Action phase

At the start of the action phase, the players take turns executing the order
on top of their order list. Orders that cannot be fully executed are set aside
and will be continued in the next action phase.
At the end of the action phase, the players are informed of their current
list of orders and the current amount of money they have.

## Decay phase

In the decay phase, units and tiles in cells affected by firestorm or gas
take damage.
If the cell has a death marker, every unit in that cell dies and the tile
in that cell is destroyed if it is destructible.
If the cell has a firestorm marker, it deals 3 shots of 2 damage each.
If the cell's gas counter is at least 1, it deals 3 shots of 1 damage.
This damage is dealt in three distinct indiscriminate damage steps.

Then, a *gas transition* occurs that spreads gas or removes it.

## Executing move orders
Move orders are separated into move steps. The number of move steps that a unit
can perform in a single action phase is limited by its movement speed.
If the unit is in a cell with a Snow marker or on a Trenches tile,
its movement speed is retroactively reduced to a single step,
unless the moving unit is an air unit.

No two ground units can occupy the same cell except if one of them is moving.
The same holds for air units.
If a ground unit wants to move to a cell that
is already occupied by an enemy ground unit, it will stop moving and initiate
an **active attack**.
If an air unit wants to move to a space that is occupied by an enemy air unit,
it will *crash* into it, killing both units instantly.
In the case of an active attack, a *damage step* is started with the initiating
unit as an attacker and the enemy ground unit as the target. If the target
of the active attack is still alive after that damage step, it retaliates in
a **reactive attack**. A second damage step is started with the retaliating
unit as the attacker and the original initiator as the target.

If a ground or air unit wants to move to a cell that is occupied by a friendly
ground (resp. air) unit, it can **bypass** that unit on the condition that it
will not stop moving before it reaches an unoccupied cell. As long as its
movement speed is high enough, a unit can bypass multiple friendly units.
If a unit has enough movement speed to bypass a unit and reach the next cell,
but this cell is occupied by an enemy unit, it can perform a **bypass attack**;
in this case it bypasses the friendly unit, performs an active attack which
triggers a reactive attack, and then moves back to the cell it came from.
Units can only bypass a single unit when performing a bypass attack.

If there are any hostile ground units in adjacent cells as the unit starts
to move, the moving unit will be subject to an **attack of opportunity**.
Only enemy units that have an attack are considered hostile in this case.
Before the move is completed, a damage step is started with each of the
adjacent enemy ground units as attackers and the moving unit as the target.
If the moving unit is dead at the end of this damage step, it fails to move.
Units that are *bypassing* another unit are not subject to
attacks of opportunity.

## Executing focus orders
A unit with a focus order will attack any enemy ground units in the cell
it is ordered to guard, performing a **focussed attack**.
Any friendly units in cells that are adjacent to the enemy unit will join
the focussed attack, dealing their damage in a single damage step.
Only the unit with the focus order is subject to a reactive attack.
The focussing unit does not move.
Focus orders are continuous and will last until a new order is given.

## Executing bombard orders
A unit with the Bombard ability can bombard any cell within its range.
This starts an indiscriminate damage step that deals damage to any units
and tiles in the cell, regardless of ownership.
If a player's unit bombards a cell that is not within vision of the player,
the player will not be informed of the results. Conversely, if a cell
within vision of a player is bombarded by a unit that is not within vision,
the player sees the effects of the bombardment but not which unit caused it.

## Executing shell orders
A unit with the Shell ability can shell an adjacent cell.
This starts an indiscriminate damage step, similar to that of a bombardment.

## Executing bomb orders
A unit with the Bomb ability can bomb its own cell.
The Bomb ability of the Zeppelin unit causes the cell's gas counter
to increase to 2.

## Executing capture orders
A unit with the Capture ability can capture a structure tile if it has at least
as many stacks as the tile has powered stacks. Ownership of a captured tile
is transfered to the owner of the unit that captured it, without changing
the number of powered and unpowered stacks the tile had.

If the unit fails to capture the tile because it does not have enough stacks,
the order is postponed.

## Executing shape orders
Machine Gunner units can shape Trenches tiles.
Only Grass, Dirt, Desert, Stone and Forest tiles can be shaped.
Shaping a tile may also require the player to spend a certain amount of money.

If the tile to be transformed is not of a suitable type, the shape order is
discarded. If the player has insufficient funds, the order is postponed.

## Executing settle orders
Settler units can build City tiles; this removes the Settler unit.
Only Grass, Dirt, Desert, Stone and Forest tiles can be settled upon.
Settling on a tile also requires the player to spend a certain amount of money.

If the tile to be transformed is not of a suitable type, the settle order is
discarded. If the player has insufficient funds, the order is postponed.

## Executing upgrade orders
Settlements can upgrade to become City tiles.

If the player has insufficient funds, the order is postponed.
A tile is required to have at least one power to upgrade; the order is
postponed if the tile does not have any powered stacks.
If the cell is occupied by a ground unit, the order is postponed.

## Executing expand orders
City tiles can build Industry and Barracks tiles in adjacent cells.
Industry tiles can build Airfield tiles.
Tiles can only be build on Grass, Dirt, Desert, Forest and Stone tiles.

If the tile to be transformed is not of a suitable type, the build order is
discarded. If the player has insufficient funds, the order is postponed.
A tile is required to spend one power to build a tile; the order is
postponed if the tile does not have any powered stacks.
If the cell that the tile wants to build on is occupied by a ground unit,
the order is postponed.

## Executing produce orders
City tiles can produce Rifleman and Settler units.
Settlement tiles can produce Rifleman units.
Barracks tiles can produce Machine gunner and Sapper units.
Industry tiles can produce Tank units.
Airfield tiles can produce Zeppelin units.

A unit is created with the same amount of stacks as the power of the tile that
produces it, except in the case of a Settler, which always has 1 stack.
A tile is required to spend one power to produce a unit,
and the cell cannot already contain a ground or air unit respectively.
Producing a unit also requires the player to spend a certain amount of money.
If the unit could not be produced for any of these three reasons,
the order is postponed.

## Damage step
Damage steps can be started either because of a **targeted attack** such as an
*active attack*, a *reactive attack* or an *attack of opportunity*,
or because of an **indiscriminate damage effect** such as firestorm damage.

In case of a targeted attack, each attacker supplies a number of shots equal
to the number of stacks it has multiplied by its firerate. Each shot has a
damage rating associated with it based on the unit type of the attacker.

Each target supplies a number of bodies equal to the number of stacks it has.
Each body has a hitpoint value based on the unit or tile type of the target.

Additionally, the tile can provides an environmental body. If the target is a
ground unit and the tile that belongs to the same cell has stacks,
the hitpoint value of that body is based on the type of the tile.
If the target is a non-mechanical ground unit and the tile is a Trenches tile,
the tile provides 3 stacks, each with a hitpoint chance of 1.
If the target is *bypassing* another unit, the bypassed unit supplies a single
body whose hitpoint value is based on its type.

In the case of an indiscriminate damage effect, the effect determines
the number of shots and the damage that each shot deals.

If the damage effect only targets ground, the tile and the ground unit both
provide bodies based on their types. If the tile has no stacks, it provides a
single environmental body with 1 hitpoint instead.
If the damage effect targets both ground and air, the tile, the ground unit
and the air unit all provide bodies.

A body's hitpoints can be modified based on the cell it is in.
If the cell has a Frostbite marker or a Bonedrought marker,
or if its gas counter is at least 1 and the token is not an air unit,
the body's hitpoints are reduced by 1, but not below 1.

Once the shots and the bodies are known, damage is distributed.
The shots are processed sequentially. Each shot deals its
damage to a random body that has not yet taken **lethal damage** -- that is,
whose total sum of damage taken is still less than its hitpoint value.
If all bodies have taken lethal damage, any remaining shots are distributed
arbitrarily.

Units lose one stack for every body that takes lethal damage.
In case of a targeted attack, tiles that have powered stacks lose one power
if the environmental body took lethal damage.
In case of an indiscriminate damage effect, tiles lose one stack for every body
that took lethal damage; whether they also lose a power depends on the index
number of the corresponding body.

If a damage step causes a unit to be left with no stacks, the unit is killed.
If a tile loses all its stacks, it is *destroyed*; Forest tiles become Grass
tiles, Grass tiles become Dirt tiles, and City tiles and other powered
tiles become Stone tiles.
When units are killed or when tiles are destroyed, they may release gas,
increase the gas counter of the cell they are in to 1.

## Gas transition
Each cell with a gas level of at least 2 spreads 1 to all surrounding cells
and decreases to 1. Each cell with a gas level of 1 decreases to 0.
When a cell is given multiple gas levels, it takes the highest level.
