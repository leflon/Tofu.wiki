# OC Bot wiki
## oc!giveaway
### Organize a giveaway in your server!
 - Module: `Server`
 - Required permissions: `Manage Server`
 - Alias: `ga`

#### Subcommands
 - create
```
oc!giveaway create [channel: Channel] [winners: Number] [duration: Duration] [name: String]
```
Use this command to create a new giveaway in your server. You can use it with any arguments you want. Missing ones will be asked later.
**Arguments**:
 - `channel`: The channel where the giveaway will be hosted. The bot needs `Send messages` and `Embed links` in the specified channel.
 - `winners`: The number of winners of the giveaway. Must be an integer greather than 0.
 - `duration`: The time between the giveaway creation and the winners pick. Must follow the pattern. Duration formatting explained in the end.
 - `name`: The name of the giveaway.

- cancel
```
oc!giveaway cancel <id: Number>
```
Use this command to cancel a giveaway. You can't cancel an alreay finished giveaway.
**Arguments**:
`id`: The ID of the giveaway. It is a positive integer. You can find it in the footer of the embed sent to confirm a giveaway creation (example below) or using the `list` command.

![Example giveaway creation embed](https://i.imgur.com/jIM1s2i.jpg)

- list
```
oc!giveaway list
```
Use this command to list the last 10 giveaways hosted in your server. Both finished and going-on giveaways are listed.



**== New giveaway features are coming soon! ==**