Each [space](Map) has
between 0 and 4
humidity counters.
Whether a space has at least 1 humidity counter
affects the changes in weather on that space
during the [Weather phase](Weather).

Spaces with at least 1 humidity counter
and without [snow](Snow)
support the growth of [Crops](Crops) from [Soil](Soil)
and of [Forests](Forest) from [Grass](Grass).

Grass tiles in spaces without humidity
become Dirt.
Crops tiles in spaces without humidity
become Soil.
Dirt and Soil tiles in spaces without humidity
become [Desert](Desert)
if at least 20 percent of the map is covered with [Chaos](Chaos).
Desert tiles without humidity
suffer from [Bonedrought](Bonedrought)
if at least 40 percent of the map is covered with Chaos.

For every 20 percent of the map that is covered with Chaos,
8 percent of the map
suffers from [aridification](Weather#aridification),
which causes the humidity to drop.

In Autumn,
[Industry](Industry) tiles cause surrounding spaces to lose humidity.
