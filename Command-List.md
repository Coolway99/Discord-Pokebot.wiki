#This page is a work-in-progress

#### This page aims to document all commands in Pokébot, past and future. If a command is removed and there is a suitable replacement, then that should be mentioned.

## How to use
By default, Pokébot uses "==" as it's command prefix. Anything within <> is a mandatory argument, which means that you must include it. Anything within () is an option argument, which means it can be excluded from the command. There is a special scenario for (@mention), where if you exclude the mention it defaults to whoever sent the command. Some commands have more than one spelling, often abbreviation or alternate spellings of the same thing. The commands nor the arguments are case sensitive. Any commands that begin with "set" usually are not accessible inside of a battle.

All commands will be separated by purpose into separate categories, and then alphabetically sorted after that.

|Table of Contents|
|:-:|
|[Uncategorized Commands](#uncategorized-commands)|
|[Attacking and Moves](#attacking-and-moves)|

##Uncategorized Commands
|Command|Alternate Spellings|Arguments|Use|Since|Last Updated|
|:-----:|:-----------------:|:-------:|:-:|:---:|:----------:|
|help|||Creates a link to this page|0.8|0.8|
|listAllRoles|||**(BOT OWNER ONLY)** creates a list of every role in the room, except @everyone|0.8|0.8|
|PokemonGoSimulator|pgs, pokemongo||"Simulates" pokémon go, it's a joke command|0.8|0.8|
|saveAll|||**(BOT OWNER ONLY)** saves all the players currently loaded into memory, and removes what it can|0.8|0.8|
|spoof||<Command> <Command Augments...>|**(BOT OWNER ONLY)** makes the bot run a command like a normal user, exclude the command prefix|0.8|0.8|
|stop|||**(BOT OWNER ONLY)** forces the bot to shut down, nuking any battles and saving all player data|0.8|0.8|

##Attacking and Moves
|Command|Alternate Spellings|Arguments|Use|Since|Last Updated|
|:-----:|:-----------------:|:-------:|:-:|:---:|:----------:|
|attack||<slotnumber> <@target>|Attacks the target with the specified attack. Some moves are untargetable, and you may exclude the <@target> if this is the case|0.8|0.8|
|getMoveInfo|gmi|<move>|Lists information about the move regarding cost, PP, damage, etc.|0.8|0.8|
|getPP|gpp, gp|(@mention)|Lists the PP remaining for each move|0.8|0.8|
|listMoves|lm|(@mention)|Lists all the moves of the supplied user|0.8|0.8|
|listAllMoves|lam||Sends you a PM with all the moves currently known by Pokébot|0.8|0.8
|setMove|sm|<slotnumber> <move>|Sets the slot number to contain the specified move. If you have less than 4 moves already set, then it overrides the slot number to be the last one|0.8|0.8|



é
