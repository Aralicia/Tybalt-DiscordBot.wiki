##How to use Red's Commands
Red is now modular and uses commands + subcommands~

If you are confused, type in `[p]help <command>` and if help command lists subcommands do `[p]help <command]> <subcommand>`


`[p]` being short for your prefix, such as `!`, `.`, `^`

<br><br><br>
**NOTE:** Do not write your commands in `[]` or `<>`. 

_Wrong Example_: [p]play <http://youtube.com.....>

_Right Example_:  [p]play http://youtube.com.....

###Audio Help
|  Commands |  Description |
|---|---|
| [p]shuffle  |  Shuffles the playlist (no subcommands) | 
| [p]resume  |  Resumes currently paused song (no subcommands) | 
| [p]skip | Skips song  | 
| [p]list | Lists playlist (has subcommands)  |  
| [p]list playlist   |   | 
| [p]list local   |   | 
| [p]list queue   |   | 
| [p]local <local folder name> | Plays local playlist  | 
| [p]mix | Plays saved playlist (shuffled)  | 
| [p]audioset | Changes audio module settings  (has subcommands)  | 
| [p]audioset volume <volume number> | Sets the volume (0-1)  | 
| [p]audioset queue  | Enables/disables forced queue  | 
| [p]audioset status  | Enables/disables songs' titles as status  | 
| [p]audioset maxlength <time in seconds>  | Maximum track length (seconds) for requested links | 
| [p]loop | Loops single song  | 
| [p]playlist <playlist name> | Plays saved playlist  | 
| [p]queue <link> | Add link to queue  |
| [p]pause | Pauses the current song  |
| [p]prev | Previous song  |
| [p]addplaylist <playlist name> <playlist link> | Adds tracks from youtube playlist link. |
|  | Do not use spaces in playlist name |
|  | Replace them with hyphens or underscores instead |
| [p]song or [p]title | Shows the current song title  |
| [p]stop | Stops audio activities  |
| [p]sing | Make Red sing!  |
| [p]play | Plays link  |


###Custom Commands
|  Commands |  Description |
|---|---|
| [p]delcom  | Deletes a custom command  | 
| [p]addcom  | Adds a custom command  | 
| [p]customcommands  |   | 
| [p]editcom  | Edits a custom command  | 

###Economy
|  Commands |  Description |
|---|---|
| [p]payday  | Get some free credits | 
| [p]slot  | Play the slot machine | 
| [p]economyset  | Changes economy module settings  | 
| [p]economyset paydaycredits <credits> | Credits earned each payday | 
| [p]economyset slotmax <bid> | Maximum slot machine bid | 
| [p]economyset paydaytime <seconds>  | Seconds between each payday | 
| [p]economyset slotmin <bid> | Minimum slot machine bid | 
| [p]bank  | Bank operations | 
| [p]bank balance [user]  | Shows balance of user. | 
| [p]bank transfer <user> <sum>  | Transfer credits to other users | 
| [p]bank register  | Registers an account at the Twentysix bank | 
| [p]payouts  | Shows slot machine payouts | 
