|Table of Contents|
|:-:|
|[What are Stats?](#what-are-stats)
|[Base, IV and EV](#base-iv-and-ev)|
|[Points and you](#points-and-you)|
|[What do stats actually do?](#what-do-stats-actually-do)|
|[See Also](#see-also)|

##What are Stats?

Stats in pokémon are how each pokémon grow differently than one another. A pokémon with a high Special Attack stat will do more damage with attacks like Gust or Psychic, but unless they also have a high Attack stat they will do less damage with attacks like Mach Punch and Poison Tail.

The stats are broken into 6 categories: Health, Attack, Special_Attack, Defense, Special_Defense, and Speed. Each has 3 substats: Base, IV, and EV.

**Warning, Lots of math ahead**:

The equation for stats is quite complex, so we are going to break it down into smaller parts. The first part is where the Base, IV, and EV stats are thrown together. We're going to call this S, and it is equal like so:
```
    |   (2*Base+IV+EV)*Level  |
S = |   --------------------  |
    |--        100          --|
```
Note: Those outer brackets mean floor. A floor means that no matter what, it's rounded down to the nearest whole number. (ex: the floor of 5.9 equals 5)

"Level" is the Level of the pokemon, and information can be found [[here|Levels]].

Now then, you may be looking at the above equation and wondering "aren't IV and EV just the same then?". You would be right to think that. Those who know how EV's work in the real game will tell you that there should be a "EV/4", but in-code the number is already divided by 4. This means that EV and IV can be added together as-is.

###The Remaining Calculation

For the remaining calculation, we have to look at which stat we are calculating for, as well as [[Abilities]] or [[Natures]] that may affect our outcome.

If the stat we are calculating for is health, then the equation is:
```
Stat = S+Level+10
```

Otherwise, the stat is:
```
Stat = (S+5)*Nature
```
Where Nature is the effect the player's nature has on the stat. 0.9 if it's detrimental, and 1.1 if it's helpful. Otherwise, it's 1.

##Base, IV and EV

Looking at the above equations, one might question why can't IV's and EV's be the same number. The reason is the limit placed on each one and the code as a whole. IV's have a limitation of 31 maximum per stat. EV's have a limitation of 63 per stat BUT only 127 total across all stats. This means IV's can be maxed out, but EV's can only be maxed out on two stats, then have a single point boost on another. If you chose however, you can spread out EV's more evenly. Base stats work off the same limitation as EV's. You can only have 255 maximum base per stat, and a total of 780 across all stats.

##Points and you

The Base, IV, and EV totals are all added together into a Point value. How points work in-depth can be found [[here|Points]].

#What do stats actually do?
Stats are what determine how much damage you can take or receive, and how resilient you are to it. Each stat is described as follows:
* Health - Affects how much HP you have. If your HP reaches 0, you faint and are unable to attack or battle.
* Attack and Defense - Affects strong your physical attacks are, or how resilient you are to them.
* Special Attack and Special Defense - Like above, but this is for non-physical, aka Special, attacks.
* Speed - Outside of [[Battles|battle]], this does nothing. Inside of a battle, this determines who goes first, along with [[Moves#priority|move priority]].

##See Also
<http://bulbapedia.bulbagarden.net/wiki/Statistic>