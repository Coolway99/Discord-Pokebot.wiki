#This page is a work-in-progress
## How to use
By default, Pokébot uses "==" as it's command prefix. Anything within &lt;&gt; is a mandatory argument, which means that you must include it. Anything within () is an option argument, which means it can be excluded from the command. There is a special scenario for (@mention), where if you exclude the mention it defaults to whoever sent the command. Some commands have more than one spelling, often abbreviation or alternate spellings of the same thing. The commands nor the arguments are case sensitive. Any commands that begin with "set" usually are not accessible inside of a battle.

All commands will be separated by purpose into separate categories, and then alphabetically sorted after that. It should be noted that the bot does not respond to commands that mention everyone.

|Table of Contents|
|:-:|
|[Uncategorized Commands](#uncategorized-commands)|
|[Attacking and Moves](#attacking-and-moves)|
|[Stats](#stats)|

##Uncategorized Commands
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|help|||Gives a link to this page|
|listAllRoles|||**(BOT OWNER ONLY)** creates a list of every role in the room, except @everyone|
|saveAll|||**(BOT OWNER ONLY)** saves all the players currently loaded into memory, and removes what it can|
|spoof||&lt;Command&gt; &lt;Command Augments...&gt;|**(BOT OWNER ONLY)** makes the bot run a command like a normal user, exclude the command prefix|
|stop|||**(BOT OWNER ONLY)** forces the bot to shut down, nuking any battles and saving all player data|

##Attacking and Moves
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|attack||&lt;slotnumber&gt; &lt;@target&gt;|Attacks the target with the specified attack. Some moves are untargetable, and you may exclude the &lt;@target&gt; if this is the case
|getMoveInfo|gmi|&lt;move&gt;|Lists information about the move regarding cost, PP, damage, etc.
|listMoves|lm|(@mention)|Lists all the moves of the supplied user, slot number, and the remaining PP for each one
|listAllMoves|lam||Sends you a PM with all the moves currently known by Pokébot
|setMove|sm|&lt;slotnumber&gt; &lt;move&gt;|Sets the slot number to contain the specified move. If you have less than 4 moves already set, then it overrides the slot number to be the last one

##Stats
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|getStats|gs, stats|(@mention)|Prints out the total end result calculation of stats for each stat. It also displays how much HP is left out of their maximum total as well as their nature. [[More information can be found on the page for Stats|Stats]].|
|setStat|setStats, ss|&lt;statname&gt; &lt;amount&gt; (IV or EV)|Sets the user's stats. If IV or EV is specified, it sets those instead, otherwise it adjusts the base stats. [[More information can be found here|Stats]].|
|printStats|printInfo, ps, pi||Sends you a PM with a heavy breakdown of every factor that goes into your stats. It also includes things like [[Nature|Natures]] and [[Ability|Abilities]] as well as the total [[point|Points]] breakdown of all 3 categories|

##Abilities and Nature
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|getAbility|gn|(@mention)|Lists the user's [[ability|Abilities]]|
|getNature|gn|(@mention)|Lists the user's [[nature|Natures]], and any effects it has on their stats|
|listAllAbilities|laa||Sends you a PM with every [[ability|Abilities]] the bot knows of and their cost|
|listAllNatures|lan||Sends you a PM with every [[nature|Natures]] the bot knows of|
|setAbility|sa|&lt;ability&gt;|Sets your [[ability|Abilities]]|
|setNature|sn|&lt;nature&gt;|Sets your [[nature|Natures]]|

##Battles
###Main article: [[Battles]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|battle||&lt;turnTime&gt; &lt;@opponent, @opponent...&gt;|Starts a battle, notifying those who were invited to it. It's not limited to those who where invited. Currently battles are free-for-all, but may have other options in the future.|
|joinBattle|jb|&lt;@mention&gt;|Joins a battle previously queued by the @mention. This is unneeded if you're the one that created the battle|
|leaveBattle|lb||Can only be used inside of a battle, makes you forfeit and leave it immediately|
|startBattle|sb||Starts a battle you previously queued with `battle`|

##Points
###Main article: [[Points]]
###WIP
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|getUsedPoints|gup|(@mention)|Gives the total amount of points used by the user|

|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|

&lt;&gt;
é
