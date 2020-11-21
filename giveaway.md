# Tofu wiki
## tofu giveaway
### Organize a giveaway in your server!
 - Module: `Server`
 - Required permissions: `Manage Server`
 - Alias: `ga`

#### Subcommands
 - create
```
tofu giveaway create [channel: Channel] [winners: Number] [duration: Duration] [name: String]
```
Use this command to create a new giveaway in your server. You can use it with any arguments. Missing parameters will be asked later.

**Arguments**:
 - `channel`: The channel where the giveaway will be hosted. The bot needs `Send messages` and `Embed links` in the specified channel.
 - `winners`: The number of winners of the giveaway. Must be an integer greather than 0.
 - `duration`: The time between the giveaway creation and the winners pick. Duration pattern is explained [here](https://github.com/Hickacou/Tofu/wiki/giveaway/#duration-pattern).
 - `name`: The name of the giveaway.

**If the Giveaway message or channel (example below) is deleted, the giveaway is automatically deleted from database.**

**In the same way, if bot is removed from the server, all unfinished giveaways are automatically deleted from database.**

![Example 1](https://i.imgur.com/YJ2RLqF.png)
 - **1**: Giveaway channel
 - **2**: Giveaway message

Removing someone's reaction from the Giveaway message will remove their participation. However, if they want to participate back, they can re-add the reaction whenever they want. If you want to host a private giveaway, consider doing it in a private channel. 

**Neither bots or giveaway host can win a giveaway.**

- cancel
```
tofu giveaway cancel <id: Number>
```
Use this command to cancel a giveaway. You can't cancel an alreay finished giveaway.

**Arguments**:
`id`: The ID of the giveaway. It is a positive integer. You can find it in the footer of the embed sent to confirm a giveaway creation (example below) or using the `list` command.

![Example 2](https://i.imgur.com/jIM1s2i.jpg)

- list
```
tofu giveaway list
```
Use this command to list the last 10 giveaways hosted in your server. Both finished and going-on giveaways are listed.

**New giveaway features are coming soon!**

## Duration pattern
A duration is written in the following pattern : `XdYhZm`
This way, the duration is equal to **X** days, **Y** hours and **Z** minutes. You can't set the amount of seconds.

You can omit up to 2 values. For example : `XdZm`, `Zm`, `XdYh` and `YhZm` are all correct duration formats.
### Examples : 
 - `7d10h45m` : 7 days, 10 hours, 45 minutes
 - `1m`: *(0 day, 0 hour,)* 1 minute
 - `7d30m`: 7 days, *(0 hour,)* 30 minutes