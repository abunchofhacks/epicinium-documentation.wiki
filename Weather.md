This [phase](Time) takes place right after a season change.

### Seasonal changes

First, the [temperature](Temperature) of each [space](Map)
changes based on the current season.
At the start of summer the temperature rises by 15 degrees;
at the start of autumn it falls by 15 degrees;
at the start of winter it falls by 10 degrees;
and at the start of spring it rises by 10 degrees.

On top of that, a space's temperature changes by an additional amount
for each [Chaos](Chaos) counter on that space.
At the start of summer it rises by an additional 10 degrees per counter;
at the start of autumn it falls by an additional 20 degrees per counter;
at the start of winter it falls by an additional 10 degrees per counter;
and at the start of spring it rises by an additional 20 degrees per counter.

### Aridification

Simultaneously each space
where the original temperature is 50 degrees or more
loses [humidity](Humidity);
the humidity drops by 10 percent point if it is above 30 percent,
and by 5 percent point otherwise.

If the season is now autumn,
each [Industry](Industry) tile also causes the humidity
of its own space and its surrounding spaces
to drop by 10 percent points.
This effect does not lower humidity below 29 percent.

Aridification does not stack;
instead only the largest humidity drop per space actually takes place.

### Global warming

Furthermore, at the start of autumn global warming is increased.
Each [populated](Tile#populated) tile causes
a number of spaces to gain a Chaos counter;
every [City](City) tile generates 5 counters, every Industry tile 25 counters,
and all other tiles 2 counters.
If a space would gain a Chaos counter but one or more surrounding space have
less Chaos, a random such tile will gain the counter instead.
[Forest](Forest) tiles don't gain Chaos counters directly;
these Chaos counters are discarded.
However Forest tiles can gain Chaos counters indirectly
from surrounding spaces that have more Chaos.

### Weather markers

Then, spaces gain or lose markers depending on temperature and humidity.
[Snow](Snow) occurs if the humidity is 50 percent or more
and the temperature is 0 degrees or less.
[Frostbite](Frostbite) occurs if the temperature is -20 degrees or less.
[Firestorm](Firestorm) occurs if the temperature is 70 degrees or more.
[Bonedrought](Bonedrought) occurs if the humidity is 19 percent or less.
[Death](Death) occurs if the humidity is 0 percent, if the temperature is 100
degrees or more, or if the temperature is -50 degrees or less.

### Tile transformations

After these seasonal changes, natural tiles can grow or transform.
Only one effect can take place in each space.
In spaces where the humidity is 39 percent or less,
[Grass](Grass) tiles become [Dirt](Dirt) and
[Crops](Crops) tiles become [Soil](Soil).
If the humidity is 29 percent or less,
Dirt tiles become [Desert](Desert).
Soil tiles in spaces that have temperatures between 10 and 39
degrees (inclusive) and a humidity of 50 percent or more,
transform into Crops tiles.
In spring,
Grass tiles in spaces that have temperatures between 10 and 39
degrees (inclusive) and a humidity of 50 percent or more,
have a 50% chance
to transform into Forest tiles with one stack;
Forest tiles in such spaces have a 50% chance to gain a stack.
