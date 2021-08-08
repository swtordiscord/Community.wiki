## Group Organization 
The LFG, or Looking-for-group system enables you to create a clean and organized list of participants for content. Once created, your LFG will look something like this:  
![](https://cdn.discordapp.com/attachments/208738912045236236/778057838878392330/DiscordCanary_7om92Aq0LI.png)

### Usage
The command is as follows:
```
!lfg [party composition] [recruitment duration] [lfg details]
```

The **part composition** is a comma-separated parameter in the format of tanks,healers,DPS without spaces. For example, if you wanted a standard holy trinity party (1 tank, 1 healer, 1 DPS), it would look like: `1,1,1`

The **recruitment duration** details how long you'll be recruiting for up to one hour. You may provide time as [0-59]m, for example for half an hour: `30m`. You may also provide 1 hour as `1h` but may not provide any duration over an hour.

Lastly, the **lfg details** is the information about what you're running, such as the name of the flashpoint, operation, or other content information. Additionally, we recommend that you include the server you are on for reference.

### Composition Alternatives
Instead of using comma values you can use pre-defined compositions in place for standard composition sizes. For example, instead of typing `1,1,2` for 1 Tank, 1 Healer, and 2 DPS for standard comp, you can use `fp` in place. This would look like: `!lfg fp 30m ...`

**The shorthand compositions are available:**  
`fp`: 1 tank, 1 healer, 2 DPS  
`ops8`: 2 tanks, 2 healers, 4 DPS  
`ops8t`: 1 tank, 2 healers, 5 DPS  
`ops16`: 2 tanks, 4 healers, 10 DPS  

### Examples
Example of a 30 minute LFG with a 4-tank only comp run of Directive 7 on Star Forge: 
```
!lfg 4,0,0 30m Tank-Only Directive 7 on Star Forge
```
Example of a 30 minute LFG with a standard operation comp of Eternity Vault on Star Forge:
```
!lfg ops8 30m Eternity Vault on Star Forge
```
Finally, an example of a 15 DPS, 2 Healer and 3 Tank fight with the DK World Boss on Star Forge
```
!lfg 3,2,15 10m DK WB on SF
```

## Matchmaking 

Matchmaking was introduced in version 3.5.5 and enables quick-matching of players 1:1. 

The command is as follows:
```
!lfg match [server abbv.] [content type]
```

As an example, to enter the Star Forge matchmaking queue for heroics, you would use:
```
!lfg match sf heroics
```
The servers use the following abbreviations:   
sf - Star Forge  
ss - Satele Shan  
th - Tulak Hord  
dm - Darth Malgus  
lv - The Leviathan  

The following content types are available:  
heroics - heroics  
fps - flashpoints

**Please note that the matchmaking system is not intended for endgame content where party composition matters. For that, please use the default LFG system.**