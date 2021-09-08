Each [space](Map) has
between 0 and 4
Humidity.
Whether a space has at least 1 Humidity
affects the changes in weather on that space
during the [Weather phase](Weather).

Spaces with at least 1 Humidity
and without [Snow](Snow)
support the growth of [Crops](Crops) from [Soil](Soil)
and of [Forests](Forest) from [Grass](Grass).

Grass tiles in spaces without humidity
become Dirt.
Crops tiles in spaces without humidity
become Soil.
Dirt and Soil tiles in spaces without humidity
become [Desert](Desert)
if at least 20% of the map is covered with [Chaos](Chaos).
Desert tiles without humidity
suffer from [Bonedrought](Bonedrought)
if at least 40% of the map is covered with Chaos.

For every 20% of the map that is covered with Chaos,
a random selection of 3% of the map
suffers from [Aridification](Weather#aridification),
preferring [Grass](Grass), [Dirt](Dirt), [Desert](Desert),
[Rubble](Rubble), [Soil](Soil) and [Crops](Crops)
and avoiding other tiles if possible.
This causes each of those spaces
and all surrounding spaces
to lose humidity.

In Autumn,
[Industry](Industry) tiles cause surrounding spaces to lose humidity.
