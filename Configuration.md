# PvP Restore; Permissions, Configuration, and Commands
## PvP Restore; Permissions, Configuration, and Commands
A Minecraft/Bukkit plugin made by triarry

[triarry's GitHub](https://github.com/triarry/PvPRestore)

## Permissions:

* pvprestore.info: Allows players to type /pvprestore
* pvprestore.keep: Allows players to gain full access to the mod and keep their xp and inventory on death
* pvprestore.keep.xp: Allows a player to only keep their XP
* pvprestore.keep.inventory: Allows a player to only keep their inventory

## Configuration

The following is the configuration of my plugin, in-depth.


`// Whether or not to display death messages when the player dies`
 
`death-message: true`

`// Whether or not a player can keep their inventory when they die`

`keep-inventory: true`

`// Whether a not a player can keep (some) of their xp when they die.`

`keep-xp: true`

`// Whether or not you would like MyPet enabled`

`my-pet-enabled: true`

`// Percentage of XP to remove. Must be between 0 and 99. 0 by default, to remove 0% of XP.`

`xp-to-remove: 0`


`// Below is the configuration for Vault, on economy servers. `


`vault:`

`// Enable this if you have Vault running on your server and you'd like to use the money steal portion`

`enabled: true`

`// Percentage of money to steal from a player on kill. Must be between 0 and 100. 2 by default.`

`money-to-steal: 2`

## Commands

Currently, there is only one command:

* /pvprestore - Show information about the plugin. Requires the permission pvprestore.info