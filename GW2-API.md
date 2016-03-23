# Tybalt - GW2 API
Tybalt is able to query the GW2 API to show skills, items and other entities' data directly in chat.
#####Options#####
Every commands for the GW2API accept Unix-style options to alter their behavior. They can be entered in two ways:
- Single-character options. Single-character options are prefixed with a single dash _(-)_. Every alphanumeric character after it are single options. For example, `-v -i -w` are three single-character options, and can be reduced to `-viw`.
- Multi-character options. Multi-character options are prefixes with a double dash _(--)_. All of the following parameter is an options. For example, `--verbose` is a multi-character option.

___

###!skill and !trait###
#####Usage#####
```
!skill <options> <name|chatlink|id>
!trait <options> <name|chatlink|id>
```
#####Description#####
The !skill and !traits commands show skills and traits matching the given parameters.
If an id is given, the commands will attempt to show the skill or trait with that id.
If a chatlink is given, it will be decoded, and the corresponding skill or trait show, if it exists.
If a name (or partial name) is given, the commands will attempt to match the name to the requested skill or traits. If the command find 3 matches or less, it will display them. If it finds up to 10 matches, it will list their names and ids. If the command find more that 10 matching traits/skills, it will not return anything.
For convenience, both commands will match and show both skills and traits.
#####Options#####
These commands accept the following options :

Option|Description  
---|---
-v<br>--verbose|**Verbose Mode**<br>The command will show additional data about the skill or trait, including alterations available from traits.<br>If the command find more that 10 matching entries, and the verbose mode is active, it will list the name and id of every matching skill or trait.

___

###Under development###
The following commands may be added to the API in the future

Command|Description  
---|---
`!convert <options> <chatlink>`|Decode a chatlink, and display the corresponding entities
`!item <options> <name|chatlink|id>`|Find and display an item.
`!recipe <options> <name|chatlink|id>`|Find and display an recipe.
`!skin <options> <name|chatlink|id>`|Find and display a skin/outfit.
`!spec <options> <name|chatlink|id>`|Find and display a specialization.