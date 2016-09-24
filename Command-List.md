#This page is a work-in-progress
## How to use
By default, Pokébot uses "==" as it's command prefix. Anything within &lt;&gt; is a mandatory argument, which means that you must include it. Anything within () is an optional argument, which means it can be excluded from the command. There is a special scenario for (@mention), where if you exclude the mention it defaults to whoever sent the command. Some commands have more than one spelling, often abbreviation or alternate spellings of the same thing. The commands nor the arguments are case sensitive. Any commands that begin with "set" are usually not accessible inside of a battle.

All commands will be separated by purpose into separate categories, and then alphabetically sorted after that. It should be noted that the bot does not respond to commands that mention everyone.

|Table of Contents|
|:-:|
|[Uncategorized Commands](#uncategorized-commands)|
|[Attacking and Moves](#attacking-and-moves)|
|[Stats](#stats)|
|[Battles](#battles)|
|[Points](#points)|
|[Levels and Typing](#levels-and-typing)|
|[Player Commands](#player-commands)|

##Uncategorized Commands
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#guilds" name"guilds">guilds</a>|||**(BOT OWNER ONLY)** displays how many guilds this bot is in|
|<a href="#help" name="help">help</a>|||Gives a link to this page|
|<a href="#info" name="info">info</a>|||Displays information about the bot, like the creator and it's license|
|<a href="#listAllRoles" name="listAllRoles">listAllRoles</a>|||**(BOT OWNER ONLY)** creates a list of every role in the room, except @everyone|
|<a href="#saveAll "name="saveAll">saveAll</a>|||**(BOT OWNER ONLY)** saves all the players currently loaded into memory, and removes what it can|
|<a href="#spoof" name="spoof">spoof</a>||&lt;Command&gt; &lt;Command Augments...&gt;|**(BOT OWNER ONLY)** makes the bot run a command like a normal user, exclude the command prefix|
|<a href="#stop" name="stop">stop</a>|||**(BOT OWNER ONLY)** forces the bot to shut down, nuking any battles and saving all player data|
|<a href="#webInterface" name="webInterface">webInterface</a>|wi||Gives a link to the web interface for the bot|
|<a href="#version" name="version">version</a>|||Displays the current version of the bot|


##Attacking and Moves
###Main Article: [[Moves]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#attack" name="attack">attack</a>||&lt;slotnumber&gt; &lt;@target&gt;|Attacks the target with the specified attack. Some moves are untargetable, and you may exclude the &lt;@target&gt; if this is the case|
|<a href="#getMoveInfo" name="getMoveInfo">getMoveInfo</a>|gmi|&lt;move&gt;|Lists information about the move regarding cost, PP, damage, etc.
|<a href="#heal" name="heal">heal</a>|revive|(@mention)|Fully heals the user, removing them of all status effects. Cannot be used inside a [[battle|Battles]].
|<a href="#listMoves" name=listMoves">listMoves</a>|lm|(@mention)|Lists all the moves of the supplied user, slot number, and the remaining PP for each one
|<a href="#listAllMoves" name="listAllMoves">listAllMoves</a>|lam||Sends you a PM with all the moves currently known by Pokébot
|<a href="#setMove" name="setMove">setMove</a>|sm|&lt;slotnumber&gt; &lt;move&gt;|Sets the slot number to contain the specified move. If you have less than 4 moves already set, then it overrides the slot number to be the last one
|<a href="#clearMove" name="clearMove">clearMove</a>|removeMove, deleteMove, cm, rm, dm|&lt;slotnumber&gt;|Removes the move in the given slot, shifting all other moves up.


##Stats
###Main Article: [[Stats]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#clearStats" name="clearStats">clearStats</a>|cs|||Clears your stats, the command will spit out more info|
|<a href="#getStats" name="getStats">getStats</a>|gs, stats|(@mention)|Prints out the total end result calculation of stats for each stat. It also displays how much HP is left out of their maximum total as well as their nature. [[More information can be found on the page for Stats|Stats]].|
|<a href="#setStats" name="setStats">setStats</a>|setStat, ss|&lt;statname&gt; &lt;amount&gt; (IV or EV)|Sets the user's stats. If IV or EV is specified, it sets those instead, otherwise it adjusts the base stats. [[More information can be found here|Stats]].|
|<a href="#printStats" name="printStats">printStats</a>|printInfo, ps, pi||Sends you a PM with a heavy breakdown of every factor that goes into your stats. It also includes things like [[Nature|Natures]] and [[Ability|Abilities]] as well as the total [[point|Points]] breakdown of all 3 categories|

##Abilities and Nature
###Main Articles: [[Abilities]] and [[Natures]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#getAbility" name="getAbility">getAbility</a>|gn|(@mention)|Lists the user's [[ability|Abilities]]|
|<a href="#getNature" name="getNature">getNature</a>|gn|(@mention)|Lists the user's [[nature|Natures]], and any effects it has on their stats|
|<a href="#listAllAbilities" name="listAllAbilities">listAllAbilities</a>|laa||Sends you a PM with every [[ability|Abilities]] the bot knows of and their cost|
|<a href="#listAllNatures" name="listAllNatures">listAllNatures</a>|lan||Sends you a PM with every [[nature|Natures]] the bot knows of|
|<a href="#setAbility" name="setAbility">setAbility</a>|sa|&lt;ability&gt;|Sets your [[ability|Abilities]]|
|<a href="#setNature" name="setNature">setNature</a>|sn|&lt;nature&gt;|Sets your [[nature|Natures]]|

##Battles
###Main article: [[Battles]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#battle" name="battle">battle</a>||&lt;turnTime&gt; &lt;@opponent, @opponent...&gt;|Starts a battle, notifying those who were invited to it. It's not limited to those who where invited. Currently battles are free-for-all, but may have other options in the future.|
|<a href="#joinBattle" name="joinBattle">joinBattle</a>|jb|&lt;@mention&gt;|Joins a battle previously queued by the @mention. This is unneeded if you're the one that created the battle|
|<a href="#leaveBattle" name="leaveBattle">leaveBattle</a>|lb||Can only be used inside of a battle, makes you forfeit and leave it immediately|
|<a href="#startBattle" name="startBattle">startBattle</a>|sb||Starts a battle you previously queued with `battle`|
|<a href="#cancelBattle" name="cancelBattle">cancelBattle</a>|cb||Cancels a battle you previously queued with `battle`|

##Points
###Main article: [[Points]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#getUsedPoints" name="getUsedPoints">getUsedPoints</a>|gup|(@mention)|Gives the total amount of points used by the user|

##Levels and Typing
###Main articles: [[Levels]] and [[Types]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#getLevel" name="getLevel">getLevel</a>|gl|(@mention)|Returns the level of the user|
|<a href="#getType" name="getType">getType</a>|types, type|(@mention)|Returns the typing of the user|
|<a href="#setLevel" name="setLevel">setLevel</a>|sl|&lt;level&gt;|Sets your level to the new level|
|<a href="#setType" name="setType">setType</a>|st|&lt;type&gt; (type)|Sets your type(s)|

##Player Commands
###Main article: [[Player]]
|Command|Alternate Spellings|Arguments|Use|
|:-----:|:-----------------:|:-------:|:-:|
|<a href="#getSlot" name="getSlot">getSlot</a>|||Returns the current slot you're using|
|<a href="#switchSlot" name="switchSlot">switchSlot</a>||&lt;slot&gt;|Changes your slot to the one specified, not usable inside a battle|


&lt;&gt;
é
