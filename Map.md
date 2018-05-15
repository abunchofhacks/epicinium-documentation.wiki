Every map consists of a certain number of spaces
that are placed together in a grid.
Spaces are **adjacent** when they are horizontally or vertically adjacent.
A space's **surroundings** are the eight spaces that surround it horizontally,
vertically or diagonally.
Every space contains a [tile](Tile), up to one ground [unit](Unit)
and up to one air unit.
At any given time during the [action phase](Action),
one unit can be the active unit;
this unit can occupy a third unit slot on some space.
Every space has a number of [humidity](Humidity) counters
and possibly also
[Chaos](Chaos) counters,
stacks of [Gas](Gas),
a [Snow](Snow) marker,
a [Frostbite](Frostbite) marker,
a [Firestorm](Firestorm) marker,
a [Bonedrought](Bonedrought) marker
and a [Death](Death) marker.

### Vision

Each player can only see the contents of spaces that are
close to their own tiles and units;
a space is within a player's *vision* if
the [squared Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance#Squared_Euclidean_distance)
between it and any tile or unit owned by that player is less than or equal to
the *vision radius* of that tile or unit.

### Ranges

Note that all ability ranges and vision radii are expressed in
[squared Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance#Squared_Euclidean_distance),
not in Euclidean distance.

### Movement Speed

Because units only move
[orthogonally](https://en.wikipedia.org/wiki/Orthogonality#Gaming),
movement speeds are expressed in
[Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry).
