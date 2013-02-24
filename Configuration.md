# PvP Restore; Permissions, Configuration, and Commands
## PvP Restore; Permissions, Configuration, and Commands
A Minecraft/Bukkit plugin made by triarry

[triarry's GitHub](https://github.com/triarry/PvPRestore)

## Permissions:

* **pvprestore.participate: Required for players to actively participate in features of the plugin.**
* pvprestore.update: Tells the player if an update is available.
* pvprestore.info: Allows players to type /pvprestore
* pvprestore.keep: Allows players to gain full access to the mod and keep their xp and inventory on death
* pvprestore.keep.xp: Allows a player to only keep their XP
* pvprestore.keep.inventory: Allows a player to only keep their inventory.
* pvprestore.blacklist.drop: Forces a player to drop the items described in the items section of the config
* pvprestore.whitelist.drop: Forces a player to keep the items described in the items section of the config
* pvprestore.money.steal: Allows a player to steal another players money
* pvprestore.money.exempt: Overrides another player's ability to steal your money
* pvprestore.events.tnt: Allows a player's inventory to be saved by a TNT death
* pvprestore.events.fire: Allows a player's inventory to be saved by a fire death
* pvprestore.events.void: Allows a player's inventory to be saved by a void death
* pvprestore.events.lava: Allows a player's inventory to be saved by a lava death
* pvprestore.events.cactus: Allows a player's inventory to be saved by a cactus death
* pvprestore.events.drowning: Allows a player's inventory to be saved by drowning
* pvprestore.events.starvation: Allows a player's inventory to be saved by starving
* pvprestore.events.suffocation: Allows a player's inventory to be saved by suffocating

## Configuration

The following is the configuration of my plugin, in-depth.

<pre><code>// Whether or not to display death messages when the player dies
death-message: true
// Whether or not a player can keep their inventory when they die
keep-inventory: true
// Whether a not a player can keep (some) of their xp when they die.
keep-xp: true
// Whether or not you would like MyPet enabled
my-pet-enabled: true
// Whether or not you would like your server to check for updates
check-for-updates: true
// Other events that can be triggered as a "PvP" event.
other-events:
    tnt: true
    fire: true
    void: true
    lava: true
    cactus: true
    drowning: true
    starvation: true
    suffocation: true
// Percentage of XP to remove. Must be between 0 and 99. 0 by default, to remove 0% of XP.
xp-to-remove: 0
vault:
    // Enable this if you have Vault running on your server and you'd like to use the money steal portion
    enabled: true
    // Percentage of money to steal from a player on kill. Must be between 0 and 100. 2 by default.
    money-to-steal: 2
// DO NOT HAVE THESE BOTH ENABLED AT THE SAME TIME. ERRORS *WILL* OCCUR.
blacklist:
    enabled: true
    // The items you'd like the players to drop on PvP death.
    items:
    - 266
    - 298
whitelist:
    enabled: false
    // The items you'd like the players to keep on PvP death.
    items:
    - 299
    - 300
</code></pre>

## Commands

Currently, there is only one command:

* /pvprestore - Show information about the plugin. Requires the permission pvprestore.info