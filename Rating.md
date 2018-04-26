At the end of every game, players who are not [defeated](Defeat) are awarded a score equal to the total number of
[Grass](Grass) and [Forest](Forest) tiles on the map.
The total number of Grass and Forest tiles at the start of every game is 100.

This score affects a player's **rating points**.
Players start without any rating points and can never have less than 0 rating points.
After every game, a player loses 10 percent of their rating points, rounded down to the nearest 0.1, but at least 0.1.
Then they gain 10 percent of the score they obtained during that game.
Put differently, given a player's current rating `R` and their obtained score `S`, their new rating `R'` is roughly
```
R' = 0.9 * R + 0.1 * S
```
when not accounting for rounding. Note that if `R = S` then `R' = R`.
As such a player's rating points reflect their estimated average score; if they score higher or lower than their estimated average they gain or lose points accordingly.
