The Industry tile provides the easiest method of generating more income,
at the cost of polluting the environment.
An Industry tile can be expanded from a [City](City) tile
at the cost of 3.
Its maximum size is 3 and its [vision radius](Map#vision) is 2.
Each building of an Industry tile has 3 hitpoints.
When destroyed, an Industry tile becomes a [Rubble](Rubble) tile
and emits 1 stack of [Gas](Gas).

At [night](Night),
each Industry tile generates three income per powered building it has.
An Industry tile will only gain power at night
if its [surroundings](Map) are sufficiently populated;
the total sum of power of surrounding [City](City) tiles
must be greater than its current power.
Unlike City tiles,
Industry tiles do not automatically gain a building
if they would have more power than their current size;
instead they must be manually [upgraded](Tile#upgrade).
An Industry tile that is [occupied](Tile#occupied) by an enemy unit
does not generate income and does not gain power.

During the Autumn growth phase, an Industry tile emits 5 [Chaos](Chaos),
significantly more than other populated tiles.
Additionally, the Industry tile also reduces the [humidity](Humidity)
of its own space and surrounding spaces by 1 each [Weather phase](Weather).

## Produce

The Industry tile can [produce](Tile#produce) a [Tank](Tank) unit
at the cost of 15.

## Expand

The Industry tile can [expand](Tile#expand) an [Airfield](Airfield) tile
at the cost of 5.

# Upgrade

The Industry tile can [upgrade](Tile#upgrade) itself
at the cost of 30.
