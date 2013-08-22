## iRestore; Permissions, Configuration, and Commands
A Minecraft/Bukkit plugin made by triarry

[triarry's GitHub](https://github.com/triarry/irestore)

## Permissions:

### To simplify the permissions process, give your players access to irestore.keep, irestore.money.steal, and irestore.events.*

#### Last updated for iRestore v1.5

Main Permissions:
* **irestore.participate: Required for players to actively participate in features of the plugin.**
* irestore.update: Tells the player if an update is available.
* irestore.keep: Allows players to gain full access to the mod and keep their xp and inventory on death
* irestore.keep.xp: Allows a player to only keep their XP
* irestore.keep.inventory: Allows a player to only keep their inventory.
* irestore.money.steal: Allows a player to steal another players money
* irestore.money.exempt: Overrides another player's ability to steal your money

Events:

* irestore.events.other.all: Allows a player's inventory to be saved after being killed by any of the following:
* irestore.events.other.anvil: Allows a player's inventory to be saved after being killed by an anvil
* irestore.events.other.cactus: Allows a player's inventory to be saved after being killed by a cactus
* irestore.events.other.drowning: Allows a player's inventory to be saved after being killed via drowning
* irestore.events.other.enderpearl: Allows a player's inventory to be saved after being killed by enderpearl falling damage
* irestore.events.other.falling: Allows a player's inventory to be saved after being killed by falling damage
* irestore.events.other.fire: Allows a player's inventory to be saved after being killed by fire
* irestore.events.other.lava: Allows a player's inventory to be saved after being killed by lava
* irestore.events.other.lightning: Allows a player's inventory to be saved after being killed by lightning
* irestore.events.other.magic: Allows a player's inventory to be saved after being killed by "magic" (potion effects)
* irestore.events.other.starvation: Allows a player's inventory to be saved after being killed by starving
* irestore.events.other.suffocation: Allows a player's inventory to be saved after being killed by suffocating
* irestore.events.other.suicide: Allows a player's inventory to be saved after suiciding
* irestore.events.other.tnt: Allows a player's inventory to be saved after being killed by TNT (non-player related)
* irestore.events.other.void: Allows a player's inventory to be saved after being killed by the void
---
* irestore.events.other.anvil: Allows a player's inventory to be saved after being killed by an anvil
* irestore.events.other.cactus: Allows a player's inventory to be saved after being killed by a cactus
* irestore.events.other.drowning: Allows a player's inventory to be saved after being killed via drowning
* irestore.events.other.enderpearl: Allows a player's inventory to be saved after being killed by enderpearl falling damage
* irestore.events.other.falling: Allows a player's inventory to be saved after being killed by falling damage
* irestore.events.other.fire: Allows a player's inventory to be saved after being killed by fire
* irestore.events.other.lava: Allows a player's inventory to be saved after being killed by lava
* irestore.events.other.lightning: Allows a player's inventory to be saved after being killed by lightning
* irestore.events.other.magic: Allows a player's inventory to be saved after being killed by "magic" (potion effects)
* irestore.events.other.starvation: Allows a player's inventory to be saved after being killed by starving
* irestore.events.other.suffocation: Allows a player's inventory to be saved after being killed by suffocating
* irestore.events.other.suicide: Allows a player's inventory to be saved after suiciding
* irestore.events.other.tnt: Allows a player's inventory to be saved after being killed by TNT (non-player related)
* irestore.events.other.void: Allows a player's inventory to be saved after being killed by the void


## Configuration

The following is the configuration of my plugin, in-depth.

<pre><code>// Whether or not to display death messages when the player dies
death-message: true
// Whether or not a player can keep their inventory when they die
keep-inventory: true
// Whether a not a player can keep (some) of their xp when they die.
keep-xp: true
// Percentage of XP to remove. Must be between 0 and 99. 0 by default, to remove 0% of XP.
xp-to-remove: 0
// Whether or not you would like MyPet enabled
my-pet-enabled: false
// Whether or not you would like your server to check for updates
check-for-updates: true
// All the events that iRestore can take care of. PvP events are enabled by default.
events:
    other:
        all: false
        anvil: false
        cactus: false
        drowning: false
        enderpearl: false
        falling: false
        fire: false
        lava: false
        lightning: false
        starvation: false
        suffocation: false
        suicide: false
        tnt: false
        void: false
    mobs:
        all: false
        angry_wolf: false
        baby_zombie: false
        blaze: false
        cave_spider: false
        creeper: false
        enderdragon: false
        enderman: false
        ghast: false
        giant: false
        iron_golem: false
        magma_cube: false
        silverfish: false
        skeleton: false
        slime: false
        spider: false
        witch: false
        wither: false
        wither_skeleton: false
        zombie: false
        zombie_pigman: false
        zombie_villager: false
    pvp:
        all: true
        bows: false
        melee: false
        potions: false
        tamed_wolf: false
        thorns: false
        tnt: false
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
percentage-drop:
    enabled: false
    // The percentage of the player's items to be dropped when iRestore is activated. Only works if
    // enabled.
    percentage: 50
</code></pre>

## Commands

Currently, there is only one command:

* /irestore - Show information about the plugin.