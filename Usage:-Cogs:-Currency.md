# BombSquad bot currency cog usage
This cog contains commands used to interact with your game account in the BombSquad Bot, you can use this command to fight between players in pvp matches and/or use this command to personalize your profile and buy some power-ups for yourself for an advantage in the fights.

The following are the commands present in this cog with usage signature, arguments, etc. :
| S. No. | Command signature | Usage | Arguments | Result |
| ------ | ----------------- | ----- | --------- | ------ |
| 1 | `bs!profile [user]` | To see the profile of a user in BombSquad Bot | 1. The user to get profile of [optional] | Shows the profile of the given user or the command user |
| 2 | `bs!store [item] [amount]` | To buy an item or see all items in the store | 1. The power to buy [optional], 2. The amount of the powerup to buy | Purchases the item if given else shows available items with their costs |
| 3 | `bs!card_background` | To show or set custom backgrounds for the profile image | Sub-Commands | Nothing, requires sub-commands to work |
| 3.1 | `bs!card_background show [number]` | To show custom backgrounds for the profile image | 1. Number of the specific background image to show defaults to 1 | Shows a paginator session of all available background images with the selected image on the first page |
| 3.2 | `bs!card_background set <number>` | To set a custom background for your profile image | 1. Number of the specific background image to set | Sends confirmation |
| 4 | `bs!pvp <user>` | To fight with another user in a discord server | 1. Mention the user you want to fight with | Starts fight if the user accepts the fight. |
