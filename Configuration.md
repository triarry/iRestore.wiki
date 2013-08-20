## iRestore; Permissions, Configuration, and Commands
A Minecraft/Bukkit plugin made by triarry

[triarry's GitHub](https://github.com/triarry/irestore)

## Permissions:

### To simplify the permissions process, give your players access to irestore.keep, irestore.money.steal, and irestore.events.* 

* **irestore.participate: Required for players to actively participate in features of the plugin.**
* irestore.update: Tells the player if an update is available.
* irestore.keep: Allows players to gain full access to the mod and keep their xp and inventory on death
* irestore.keep.xp: Allows a player to only keep their XP
* irestore.keep.inventory: Allows a player to only keep their inventory.
* irestore.money.steal: Allows a player to steal another players money
* irestore.money.exempt: Overrides another player's ability to steal your money

Events:

* irestore.events.tnt: Allows a player's inventory to be saved by a TNT death
* irestore.events.fire: Allows a player's inventory to be saved by a fire death
* irestore.events.void: Allows a player's inventory to be saved by a void death
* irestore.events.lava: Allows a player's inventory to be saved by a lava death
* irestore.events.cactus: Allows a player's inventory to be saved by a cactus death
* irestore.events.drowning: Allows a player's inventory to be saved by drowning
* irestore.events.starvation: Allows a player's inventory to be saved by starving
* irestore.events.suffocation: Allows a player's inventory to be saved by suffocating
* irestore.events.falling: Allows a player's inventory to be saved by falling damage

## Configuration

The following is the configuration of my plugin, in-depth.

<pre><code>// Whether or not to display death messages when the player dies
death-message: true
// Whether or not a player can keep their inventory when they die
keep-inventory: true
// Whether a not a player can keep (some) of their xp when they die.
keep-xp: true
// Whether or not you would like MyPet enabled
my-pet-enabled: false
// Whether or not you would like your server to check for updates
check-for-updates: true
// Other events that can be triggered as a "PvP" event.
other-events:
    tnt: false
    fire: false
    void: false
    lava: false
    cactus: false
    drowning: false
    starvation: false
    suffocation: false
    falling: false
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

* /irestore - Show information about the plugin.