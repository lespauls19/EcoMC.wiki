Welcome to the official EcoMC wiki! EcoMC is here to offer a unique engaging one-of-a-kind modern economy Towny/Survival experience with plugins and features you will find nowhere else alongside a friendly community and professional staff team.

**Server IP:** play.ecomc.us

**Discord:** http://disc.ecomc.us/

# Worlds

_NOTE: All worlds have a 6,000x6,000 world border._

**Wild** world is the primary free resource gathering world where PvP and Griefing are allowed (but not encouraged xD). Ores are generated at a reduced rate in Wild world. Wild world resets every 1-2 months so it's not advisable for anything more then temporary building. `/warp wild`

**Premium Wild** world is a more difficult expensive variation of Wild world. Premium Wild is pay-to-access with a cost of 25k for a 1 hour access pass and 2k cost per random teleport. Ores are generated at a significantly increased rate in Premium Wild. Difficultly is set to hard. Use of `/sethome` and `/fly` are disabled. `/warp premiumwild`

**Towny** world is the world where grief protected building is facilitated through the Towny plugin. Towny divides the world into 24x24 plots which start out as wilderness where building is disabled and PvP is enabled, however, wilderness plots can be claimed by Towns. Town plots can be configured by town staff and sold to town residents. Travel to Towny world using `/warp towny`. A comprehensive list of commands of Towny commands can be located on the Towny wiki [here](https://github.com/TownyAdvanced/Towny/wiki/Towny-Commands).

Town costs are as follows:

`Town Creation Cost: $25,000`

`Nation Creation Cost: $200,000`

`Reclaim Ruined Town Cost: $30,000`

`Town Daily Upkeep: ($150*plots in town)*town upkeep modifier per day` _(upkeep modifier is either +5%, +10%, or +15% based on your town level)_

`Nation Daily Upkeep: ($125 * (plots in nation + towns in nation)*nation upkeep modifier) per day` _(upkeep modifier is either +5%, +10%, or +15% based on your Nation level)_

`Town Merge Base Cost: $10,000`

`Town Merge Cost Per Plot: $5,000`

`Town Plot Claim Cost: $2,000 base cost + 5% per plot already claimed (capped at $10,000 max cost per plot).`

`Outpost Plot Claim Cost: $50,000`

**The Nether** world is like Wild World with configuration and accessibility being the same as Vanilla with the exception of `/fly` being disabled.

**The End** world is like Wild World with configuration and accessibility being the same as Vanilla with the exception of `/fly` being disabled.

# Economy

The foundation of our inflation-combatting economy revolves around several complimentary economic features. The centerpiece of these features is our Dynamic Shop plugin which integrates dynamic supply/demand based pricing and limited stock into the basic material server shops. Dynamic Shop's material backing of the in-game currency is complimented by the trading options and material exchange rates made possible with our server villager Shopkeepers at `/warp bazaar`. On top of these baseline economic options, interactable NPCs scattered throughout the spawn world can be interacted with and will sometimes offer lucrative contracts to eligible profession-employed players with contract rewards like in-game currency and EcoCredits. 

### Dynamic Shop

The Dynamic Shop server shops at `/warp shop` is the foundation of our inflation-combatting economy and are limited to basic ores/valuables to establish a dynamic baseline value of the most valuable basic materials (iron, copper, gold, coal, redstone, xp bottle, emerald, diamond) against the server currency. Each shop has a limited reserve quantity available for sale and uses dynamic pricing based on supply and demand.
The Dynamic Shop also has artificial volatility which cause price/stock to change semi-randomly every 2 hours.

**Dynamic Shop Analytics Tool**

Dynamic Shop has an external analytics tool which can be downloaded [here](https://discord.com/channels/821161606305546241/1448121352463716412).

*Note* Must have [Java Runtime Environment/Java Developer Kit](https://www.oracle.com/java/technologies/downloads/#jdk26-windows) installed to run the application.

The process of exporting data from the server to the tool application is quite simple:

1. Use the in-game command `/historydata <data period in (1-21) days>` to copy the data to clipboard.
2. Open the DynamicShopAnalyticsTool Jar application which will open the analytics tool command prompt.
3. Click the Paste button and select Price or Stock from the dropdown bar.
4. Click Enter Button.

### Bazaar

To complement and diversify the economic effects of Dynamic Shop, we use custom villagers at our Bazaar `/warp bazaar` with custom trades that serve 2 main purposes, easier access to some items via expensive emerald trades, and more importantly, creating locked ratios between several different basic material values and adding new options for converting abnormal resources into emeralds. Bazaar vendors have limited stock which is semi-randomly restocked every 30 minutes.

### EcoRP: Professions, Contracts, and NPCs

EcoRP is our proprietary evolution of the old Jobs and daily Quests model. EcoRP introduces a class-based Professions RP system. Having a Profession give access to different dialogue options from different NPC Contract givers who will interact and offer you Contracts dynamically based on your Profession, Level, and other factors. NPC Contract issuers are scattered throughout the spawn world. If you leave a Profession and decide you want to rejoin it, you will retain half of the total XP you had from the Profession before you previously left it.

**EcoRP Commands**

`/ecorp - View all subcommand usage.`

`/cont - View Contract subcommand usage.`

`/cont list - View list of all active Contracts.`

`/cont purge - Purge expired Contracts from list.`

`/prof - View Profession subcommand usage.`

`/prof join <profession> - View Profession subcommand usage.`

`/prof leave - View Profession subcommand usage.`

`/prof stats {username} - View your own or a specified user's Profession stats.`

`/prof listall - View all available Professions.`


### Chest Shops and Player Warps

To fuel the player-to-player economy we use Chest Shops in conjunction with Player Warps to give players the ability to create their own shops in towns and make them publicly accessible. Player Warp commands can be viewed [here](https://github.com/lespauls19/EcoMC/wiki#player-warps)

To make a chest shop, simply place a sign above or on the chest you wish to use as a shop and use the following format:
![image](https://github.com/lespauls19/EcoMC/blob/main/Chestshop.png?raw=true)

Use the `/iteminfo` command to view/generate custom IDs for selling custom items in chest shops.

### Chest Shop Profit Sharing

Chest Shop owners can distribute profit shares to target players based on 3 different setting flags: `_global_,_item_,_shop_`
* Settings applied to the `_global_` setting flag enforce profit sharing settings to all the owner's shops.
* Settings applied to the `_item_` setting flag enforce profit sharing settings to all the owner's shops of the specified ItemID `/iteminfo`,
* Settings applied to the `_shop_` setting flag enforce profit sharing settings to only an individual shop at the specified location
* The priority of the settings is as follows: `_shop_` settings override `_item_` settings which override `_global_` settings.

Command Usage: 
* `/ps info [_global_|_item_|_shop_|all|myshares]  -  View profit sharing info for the specified setting flag, view all flag settings, or view your shares from other players`
* `/ps set _global_ <target-shareholder> <share-percentage>  -  Set global profit sharing settings or settings for the specific shop you're looking at`
* `/ps set _item_ <target-shareholder> <ItemID> <share-percentage>  -  Set profit sharing settings for the specified ItemID`
* `/ps set _shop_ <target-shareholder> <share-percentage>  -  Set profit sharing settings for the specific shop you're looking at`

_NOTE: Buy$ is the price you wish to sell the item for. Sell$ is the price you will buy the item for. Shops can be buy only, sell only, or buy and sell._

# Vanilla Villagers

On EcoMC, vanilla villager restock cooldown times are increased from default vanilla settings. For Mending, Silk touch, Infinity, Fortune, and Looting enchantment trades, there is a 12 hour (real time) restock cooldown and reduced stock. For all other trades, there is a 1 hour restock cooldown.

# XP Bottling

On EcoMC, one of the foundational anchors to the economy is XP bottles. This is made possible with our XP Bottling plugin which allows players to bottle their XP from their XP bar into bottles. Players can bottle standard XP bottles which contain 10 XP points as well as custom XP bottles that store any amount of XP in them. Glass bottles are a required ingredient to bottling XP.

**Bottling Commands:**

`/bottle stats` - Displays your XP.

`/bottle get [X|max]` - Bottles X number of standard XP bottles or the maximum number of bottles you can bottle.

`/bottle store [xp-amount|max] [bottle-amount|max]` - Bottles 1 custom XP bottle with the specified XP point amount, the specified amount of levels, or the maximum number amount of XP you can store.


# McMMo

McMMo is an extensive skills and leveling RP plugin that mechanically enhances the quality of and diversifies gameplay. We use McMMo's classic leveling system which means all skills are capped at level 1,000. use `/<skill name>` to view info about a specific skill. For more info about different skills check out the McMMo [Wiki](https://wiki.mcmmo.org/). 

_NOTE: Skills and leveling progressions may not be configured the same as default McMMo_

# Rules

The full list of EcoMC rules can be found [here](https://github.com/lespauls19/EcoMC/wiki/Rules).

# Cases and Keys (Crates)

On EcoMC one of the primary methods of acquiring rare or OP items is from the implementation of Cases and Keys. There are several different Case Collections which have 4 tiers of prizes: Common, Uncommon, Rare, and Mythic tier. Each Case Collection can only be opened by its respective Key. There are several different ways to acquire Keys including:
* Random Key drops from activities such as breaking blocks, killing mobs, fishing, and shearing.
* Player-to-player commerce.
* Purchasing keys in limited amounts for $50,000/key at `/warp cases`.
* Buying keys with EcoCredits at `/warp ECStore`.

Open or preview cases at `/warp cases`. You can also `/cr preview <case collection>` to preview cases.

Spectate other player's opening crates using `/cr spec <name>`

Modify animation speed settings using `/cr speed <1-10>`. Default speed is 5. Higher number = fastest animation.

# Key Drop

On EcoMC, Case Keys can randomly drop while engaging in many different activities such as breaking blocks, killing mobs, fishing, and shearing mooshrooms. Key Drop chances can also be increased with in-game attainable perks. Mining, Digging, and Attacking McMMO activated abilities also increase drop chances for block breaks and mob kills respectively. Fortune, Looting, and Luck of the sea enchantments on tools also increase drop chances for block breaks, mob kills, and fishing respectively.

# EcoCredits/Donor System

On EcoMC, we have a unique, non-P2W donor reward system that focuses on giving non-donors the means to access any perks that someone could access from donating. This system is centered around EcoCredits, our in-game donor credit currency. EcoCredits have a 1:1 ratio to USD. EcoCredits can be acquired via donation to the server on our official [webstore](https://ecomc.craftingstore.net/category/430640). EcoCredits can also be acquired in several different ways without server donation such as:
* Daily voting rewards.
* EcoRP Contracts.
* Player-to-player commerce.
* Monthly top voter event.
* Monthly top donor event.
* The Looter Case.
* `/warp freecredit`
* With in-game currency at `/warp EcoCredits`.

EcoCredits can be spent to buy donor ranks or special perks at `/warp ecstore`, or paid/gifted/traded between other players like normal in-game currency.

**EcoCredit Commands:**

`/ecocredits get` - Displays your EcoCredit balance.

`/ecocredits get <player>` - Displays another player's EcoCredit balance.

`/ecocredits give <player> <amount>` - Gives another player EcoCredits.  

# EcoFAQ

EcoFAQ is our easy-to-use information utility plugin that functions like a chat wiki bot. To use EcoFAQ simply type `??` in global chat to view a list of all the topics in the EcoFAQ database, and type `?<subject>` (example: `?detectors`) in global chat to view or show another player information on the specified subject. EcoFAQ subject info messages are broadcast to all players.

# EcoTech

If you're a fan of the Tekkit mod, then you'll love our spigot-based plugin variation of Tekkit called EcoTech. EcoTech adds new and exciting machines and gadgets to the game such as [Detectors](https://github.com/lespauls19/EcoMC/wiki/EcoTech#detectors), [Extractors](https://github.com/lespauls19/EcoMC/wiki/EcoTech#extractors), [Projectors](https://github.com/lespauls19/EcoMC/wiki/EcoTech#holographic-projectors), [Molecular Forges](https://github.com/lespauls19/EcoMC/wiki/EcoTech#molecular-forges), [Monster Disruptors](https://github.com/lespauls19/EcoMC/wiki/EcoTech#monster-disruptors), [Signal Boosters](https://github.com/lespauls19/EcoMC/wiki/EcoTech#signal-boosters), [Remote Redstone Switches](https://github.com/lespauls19/EcoMC/wiki/EcoTech#remote-redstone-switches), [Auto Turrets](https://github.com/lespauls19/EcoMC/wiki/EcoTech#auto-turrets), [Equipment Monitors](https://github.com/lespauls19/EcoMC/wiki/EcoTech#equipment-monitors), And much more to come as well as a unique [Blueprinting](https://github.com/lespauls19/EcoMC/wiki/EcoTech#blueprints) system for tech crafting, and [Scrapping](https://github.com/lespauls19/EcoMC/wiki/EcoTech#scrapping-stations) system.

For details on Ecotech machines and gadgets go to the [EcoTech Page](https://github.com/lespauls19/EcoMC/wiki/EcoTech).

# Scrolls

Scrolls is our extension of vanilla Minecraft enchanting which implements a new type of enchanting system that revolves around the creation of Scrolls. Scrolls are one-time-use Enchanted Books that have different effects on use. There 20 different scroll types with varying effects and rarities. Enchanting Scrolls is done in a crafting table and requires 1 book and 1 block of lapis as well as an XP cost of 150 XP points from your XP bar. 

The full list of Scroll types can be found [here](https://github.com/lespauls19/EcoMC/wiki/Scrolls#scroll-types-list).

# Template Crafting

On EcoMC, crafting templates has an XP cost of 500 xp.

# Pickup Filter

Ever wish you could be more selective about which types of ground items you pickup? Well Pickup Filter brings that wish to life! Pickup Filter allows you blacklist or whitelist the picking up of different material types. You can only use whitelist mode or blacklist mode at one time. Using blacklist mode will block the pickup of all ground items on your material blacklist. Using whitelist mode will block the pickup of all ground items NOT on your material whitelist. 

`/pf blacklist` - Enables blacklist mode.

`/pf whitelist` - Enables whitelist mode.

`/pf [whitelist|blacklist] [add|remove] <material>` - Adds or removes the specified material from your whitelist or blacklist.

`/pf list [whitelist|blacklist]` - Lists materials on your whitelist or blacklist

The `all:` variable can be used to mass select material types based on the specified character sequence. For example: `/pf whitelist add all:Ore` would add all materials containing the text "Ore" to the whitelist.

# Player Warps

On EcoMC, you can create your own Player Warps for easier public access to shops, grinders, or whatever your capitalistic jam is. Player Warps cost $100,000 to create and have a daily upkeep of $3,000.

`/pwarp <name>` - Teleports to the specified pwarp.

`/pwarp create <name>` - Creates a pwarp with the specified name.

`/pwarp delete <name>` - Deletes the specified pwarp.

`/pwarp move <name>` - Moves the specified pwarp to your location.

`/pwarp rename <oldname> <newname>` - Renames the specified pwarp.

`/pwarp give <name> <player>` - Gives the specified pwarp to another player.

`/pwarp list` - Lists the pwarps you own.

`/pwarp all <page>` - Lists all pwarps on the server in a GUI.

`/pwarp icon <name> <material>` - Change the pwarp icon material type in the GUI display.

`/pwarp desc <name> <description>` - Change the pwarp description in the GUI display. 

`/pwarp vault` - View your upkeep vault balance.

`/pwarp vault <add/remove> <amount>` - Deposit and withdraw to and from your upkeep vault balance. 

# EcoTreasure

EcoTreasure is a plugin that randomly spawns loot chests in Wild world and broadcasts the approximate location to the server. Treasure Chests can contain many different types of loot such as rare materials, templates, gapples, enchanted gear, spawners, and more.

# EcoMath

EcoMath is a simple math utility plugin that removes the need tab away from minecraft when calculating nerd math. EcoMath can calculate basic mathematical expressions and use basic operators `+ - / * ^` as well as basic mathematical functions such as sin, avg, or log.

`/math <expression>` - Performs the requested calculation.

# EcoEffects

On EcoMC, several different permanent potion effects are available for purchase at `/warp perk-shop`. The plugin that you can use to manage these effects is called EcoEffects. EcoEffects is togglable and strength customizable.

**EcoEffects Commands:**

`/ee on <effect> {level}` - Enables the specified effect.

`/ee off <effect>` - Disables the specified effect.

`/ee <effect>` - Toggles the specified effect.

`/ee list-aliases` - Lists all effect aliases.

# Basic Commands

{} - Optional

<> - Required

[|] - Multiple Options

**Basic General Commands**

**Basic Economy Commands**

`/bal` - Displays your in-game balance.

`/baltop` - Displays the top balance leaderboard.

`/pay <player> <X>` - Pays another player $X in-game currency.

**Basic Teleportation Commands**

`/sethome {name}` - Sets a home location you can return to using `/home` or `/home <name>` if you have multiple homes.

`/delhome {name}` - Deletes the specified home.

`/home {name}` - Teleports you to your home.

`/homes` - Lists your home(s).

`/warps` - Lists all server Warps.

`/warp <name>` - Teleports you to the specified warp.

`/warps` - Lists all server Warps.

`/tpa <player>` - Requests to teleport to another player.

`/tpahere <player>` - Requests another player to teleport to you.

`/t spawn {town name}` - Teleport to your town or another town.

`/n spawn {nation name}` - Teleport to your nation spawn or another nation spawn.