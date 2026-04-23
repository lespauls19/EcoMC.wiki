# Schematics Tables
Schematics Tables are the foundation of the EcoTech blueprinting and crafting system. Right-clicking a Schematics Table block will open a crafting menu where the blueprint recipe (4 Lapis blocks & 1 paper) is the only recipe you can craft. Crafting the blueprint recipe has an XP cost of 1,000 and will yield a random blueprint. 

***Schematics Table recipe:***

<img width="274" height="141" alt="image" src="https://github.com/user-attachments/assets/1de24013-53ab-4997-8d4b-3ff370d0c9da" />

# Scrapping Stations
Scrapping Stations are an EcoTech utility item which allows the scrapping of EcoTech Machines and Gadgets which will yield a semi-random amount of the Tech recipe's ingredients (except the blueprint). Right-Clicking a Scrapping Station will open an anvil inventory where clicking any of the anvil slots with a single Machine/Gadget in your cursor will scrap the item. Scrapping a Machine/Gadget gives a chance to refund some of the recipe ingredients for the Machine/Gadget's recipe. Blueprints can be scrapped for a small amount of refunded xp.
Scrapping material salvage chances are increased by 1% for every 25 levels of McMMO Salvage skill.
Microchip scrapping is unlocked at level 500 Salvage skill.

***Scrapping Station recipe:***

<img width="298" height="138" alt="image" src="https://github.com/user-attachments/assets/3af63231-ee18-4bc3-bb05-0ea25a63025e" />

# Microchips
Microchips are one of the primary ingredients found in all EcoTech Machine/Gadget recipes. 

***Microchip recipe:***

<img width="571" height="159" alt="image" src="https://github.com/user-attachments/assets/75d2fe48-d0ae-4519-a2e6-a8940acd07b8" />

# Blueprints
Blueprints are the other primary ingredient required in all EcoTech Machine/Gadget recipes. Crafting the blueprint recipe must be done in a Schematics Table crafting menu. Each blueprint has it's own Machine/Gadget type and respective subtypes which are semi randomly generated when each blueprint is crafted. The blueprint recipe has an additional crafting cost of 1,000 XP.

***Blueprinting recipe:***

<img width="410" height="142" alt="image" src="https://github.com/user-attachments/assets/32caff50-bd28-428c-8d5b-d21324362e87" />

# Tech Recipes
Each type of Machine/Gadget has it's own recipe, the respective subtypes (if there are any) of the blueprint in the recipe corresponds to the subtypes of the resulting Machine/Gadget (Example: A detector recipe with a redstone detector blueprint will yield a redstone detector).

The Machine/Gadget recipes are as follows:

***Extractor Recipe:***

<img width="536" height="155" alt="image" src="https://github.com/user-attachments/assets/d22c2023-516d-451f-8b2e-e15fa11c5752" />

***Detector Recipe:***

<img width="496" height="172" alt="image" src="https://github.com/user-attachments/assets/11ddcfaa-cb46-4f69-88f3-2561809b92a0" />

***Forge Recipe:***

<img width="493" height="117" alt="image" src="https://github.com/user-attachments/assets/9119b13b-9b59-48ae-bb27-d5cd7640697b" />

***Signal Booster Recipe:***

<img width="471" height="151" alt="image" src="https://github.com/user-attachments/assets/fe25a7be-4528-4939-81ea-f2a2a3bdb134" />

***Remote Switch Recipe:***

<img width="536" height="160" alt="image" src="https://github.com/user-attachments/assets/7bc2f22b-22b4-4771-9d81-e9cf9acd4417" />

***Monster Disruptor Recipe:***

<img width="458" height="158" alt="image" src="https://github.com/user-attachments/assets/bad3ae53-1e62-4cd1-9c94-ed91784214aa" />

***Turret Recipe:***

<img width="295" height="140" alt="image" src="https://github.com/user-attachments/assets/3c97396a-1713-4284-8660-179a56e83fe7" />

***Equipment Monitor Recipe:***

<img width="264" height="147" alt="image" src="https://github.com/user-attachments/assets/4e38cea4-0bb5-4272-9d7e-12980da01814" />


# Detectors
Detectors are small, hand-held devices that allow the user to find ores or chests nearby. The range of the detector can vary, but is typically 25 blocks. Using a detector will decrease its charge level by 2%. A detector can be recharged by holding the detector with an Energy Cell in your inventory, then using the command `/tech recharge`.

The following detectors can be obtained from an EcoTech case:
 - Redstone Ore Detector [25 Block Range] (1/6.6 odds)
 - Iron Ore Detector [25 Block Range] (1/6.6 odds)
 - Gold Ore Detector [25 Block Range] (1/6.6 odds)
 - Lapis Ore Detector [25 Block Range] (1/33 odds)
 - Emerald Ore Detector [25 Block Range] (1/200 odds)
 - Diamond Ore Detector [25 Block Range] (1/200 odds)
 - Chest Detector [75 Block Range] (1/200 odds)
 - Spawner Detector [75 Block Range] (1/2002 odds)

The following detectors can be purchased in the lower level of `/warp shop`:
 - Gold Ore Detector ($40,000)
 - Lapis Ore Detector ($60,000)

# Energy Cell
Energy Cells are custom items used to recharge some handheld tech items.

***Energy Cell Recipe:***

![image](https://github.com/lespauls19/EcoMC/assets/1322056/4c014fbc-b728-4914-9689-5c7de283ecfe)

This recipe is shapeless.

# Extractors
Extractors are placeable machines that use Fuel Rods to convert one material to another. The first material in the name is the material that is used, and the second material in the name is the product. For example, a "Dirt/Experience Extractor" consumes Dirt to create Experience. To interact with the machine, right-click it to "select" it. Once it is selected, you can use the following commands:
 - `/tech extractor info`: Displays important information about the selected extractor, such as extractor type and inventory.
 - `/tech extractor add fuel #`: Takes `#` fuel rods from your inventory and adds them to the extractor.
 - `/tech extractor add material #`: Takes `#` of the base material from your inventory and adds it to the extractor.
 - `/tech extractor remove fuel #`: Takes `#` fuel rods from the extractor and adds them to your inventory.
 - `/tech extractor remove material #`: Takes `#` of the base material from the extractor and adds it to your inventory.
 - `/tech extractor remove product #`: Takes `#` of the product material from the extractor and adds it to your inventory.

The following extractors can be obtained from an EcoTech case:
 - Dirt/Experience Extractor (1/6.6 odds)
   - Converts 1 Fuel Rod and 22 Dirt into 5 Bottle o' Enchanting every 120 seconds.
   - Consumes 30 Fuel Rods per hour
   - Consumes 660 (10 stacks + 20) Dirt per hour
   - Produces 150 (2 stacks + 22) Bottle o' Enchanting per hour
 - Cobble/Coal Extractor (1/6.6 odds)
   - Converts 1 Fuel Rod and 10 Cobblestone into 7 Coal every 40 seconds.
   - Consumes 90 (1 stack + 26) Fuel Rods per hour
   - Consumes 900 (14 stacks + 4) Cobblestone per hour
   - Produces  630 (9 stacks + 54) Coal per hour
 - Cobble/Redstone Extractor (1/6.6 odds)
   - Converts 1 Fuel Rod and 24 Cobblestone into 10 Redstone Dust every 200 seconds.
   - Consumes 18 Fuel Rods per hour
   - Consumes 432 (6 stacks + 48) Cobblestone per hour
   - Produces 180 (2 stacks + 52) Redstone Dust per hour
 - Netherrack/Quartz Extractor (1/50 odds)
   - Converts 1 Fuel Rod and 6 Netherrack into 6 Nether Quartz every 40 seconds.
   - Consumes 90 (1 stack + 26) Fuel Rods per hour
   - Consumes 540 (8 stacks + 28) Netherrack per hour
   - Produces 540 (8 stacks + 28) Nether Quartz per hour
 - Cobble/Iron Extractor (1/67 odds)
   - Converts 1 Fuel Rod and 8 Cobblestone into 6 Iron Ingots every 60 seconds.
   - Consumes 60 Fuel Rods per hour
   - Consumes 480 (7 stacks + 32) Cobblestone per hour
   - Produces 360 (5 stacks + 40) Iron Ingots per hour
 - Cobble/Gold Extractor (1/67 odds)
   - Converts 1 Fuel Rod and 10 Cobblestone into 3 Gold Ingots every 140 seconds.
   - Consumes ~25.71 Fuel Rods per hour
   - Consumes ~257.14 (4 stacks + 1.14) Cobblestone per hour
   - Produces ~77.14 (1 stack + 10.14) Gold Ingots per hour
 - Cobble/Emerald Extractor (1/200 odds)
   - Converts 1 Fuel Rod and 40 Cobblestone into 2 Emeralds every 320 seconds.
   - Consumes 11.25 Fuel Rods per hour
   - Consumes 450 (7 stacks + 2) Cobblestone per hour
   - Produces 22.5 Emeralds per hour
 - Cobble/Diamond Extractor (1/2002 odds)
   - Converts 1 Fuel Rod and 64 Cobblestone into 1 Diamond every 440 seconds.
   - Consumes ~8.18 Fuel Rods per hour
   - Consumes ~523.64 (8 stacks + 11) Cobblestone per hour
   - Produces ~8.18 Diamonds per hour

The following extractors can be purchased in the lower level of `/warp shop`:
 - Netherrack/Quartz Extractor ($75,000)
   - Converts 1 Fuel Rod and 6 Netherrack into 6 Nether Quartz every 40 seconds.
   - Consumes 90 (1 stack + 26) Fuel Rods per hour
   - Consumes 540 (8 stacks + 28) Netherrack per hour
   - Produces 540 (8 stacks + 28) Nether Quartz per hour
 - Cobble/Gold Extractor ($150,000)
   - Converts 1 Fuel Rod and 10 Cobblestone into 3 Gold Ingots every 140 seconds.
   - Consumes ~25.71 Fuel Rods per hour
   - Consumes ~257.14 (4 stacks + 1.14) Cobblestone per hour
   - Produces ~77.14 (1 stack + 10.14) Gold Ingots per hour

Here are some hints for using extractors:
 - Extractors are slow, but a savvy player can always make more money from the product of the extractor, making them a good passive source of income.
 - The word `extractor` in the commands can be replaced with `ext` for faster typing.
 - You can add any number of materials or fuel to an extractor, so long as you have it in your inventory. It is not limited to a stack, so for example `/tech ext add fuel 1728` is a valid command.
 - Once an extractor is selected, it stays selected across all distance and all dimensions, until you select another extractor or the server restarts.

# Fuel Rods
Fuel Rods are custom items used to fuel some EcoTech machines.

***Fuel Rod Recipes:***

<img width="342" height="143" alt="image" src="https://github.com/user-attachments/assets/d0aba7f7-0a21-4ca8-b4ce-3c97cc8ae06a" />
<img width="338" height="140" alt="image" src="https://github.com/user-attachments/assets/0d15753d-49ec-4b98-b8b0-2bae1d56ab8c" />

This recipe is shapeless.

# Holographic Projectors
Holographic Projectors are fancy displays that you can use to show off your favorite items:

![image](https://github.com/lespauls19/EcoMC/assets/1322056/c32131ef-b3fd-4763-b985-4c0e8d5017b1)

To put an item on the projector, right click the projector with the item. To remove the item from a projector, right-click it with an empty hand. To view information about the projector and item, sneak-right-click it.

To craft a Holographic Projector, first craft a Projector Lens using 9 blocks of quartz:

![image](https://github.com/lespauls19/EcoMC/assets/1322056/f59f1cb9-f604-462c-9aee-539698e71ea6)

Then, craft the Holographic Projector like this:

![image](https://github.com/lespauls19/EcoMC/assets/1322056/22883cfe-00c4-4a5d-8741-c64d15868599)



# Molecular Forges
Molecular Forges can be used to repair weapons, tools, and armor. To use it, you will first need to craft Forge Alloy Filament:

***Alloy Filament Recipe:***

![image](https://github.com/lespauls19/EcoMC/blob/main/filamentrecipe.png?raw=true)

This recipe is shapeless. Some players may be willing to sell you filament, saving you a step.

Then, you'll need to put the filament and the items to be repaired into the forge, like this:

![image](https://github.com/lespauls19/EcoMC/assets/1322056/71d32bc4-69cb-405e-8339-535ad0aac0f6)

The forge can hold up to 256 filament and up to 5 repairable items. It will process all items at once. When you are ready to start the forge, click the Red Concrete to turn the forge on. Then, when you're ready to remove your equipment, click the Green Concrete to turn off the machine. 1 filament equates to +15 durability for each item in the forge.

Molecular Forges can be obtained from an EcoTech case at odds of 1/200, or purchased from the lower level of `/warp shop` for $1,750,000.

# Monster Disruptors
Monster Disruptors are small, handheld devices that disrupt mob's brains, turning them against one another and preventing them from attacking you. They work in a cube with a side length of 41 blocks centered on the player. Using the disruptor consumes 5% of its charge. A Disruptor may be recharged by holding the disruptor with an Energy Cell in your inventory, then using the command `/tech recharge`.

Monster Disruptors can be obtained from an EcoTech case at odds of 1/50, or purchased from the lower level of `/warp shop` for $549,999.99.

# Signal Boosters

Signal Boosters are an EcoTech Gadget which allows the range boosting of limited range EcoTech Gadgets like Detectors, Turrets and Disruptors. Installing signal boosters requires 1000xp and can be done using the `/tech installbooster` command with the Gadget to be boosted in hand. 
Each boost increases the range of the Gadget by 5 blocks. 
Detectors and Turrets can be boosted up to 3 times while Disruptors can be boosted up to 6 times.

# Remote Redstone Switches

Remote Switches are an EcoTech Gadget which allows remote control of powerable redstone Receiver block. Remote Switches must be paired to a designated Receiver in order to function. Configuring or pairing Remotes requires putting the Remote in off-hand slot. To pair a Remote, break the desired target Receiver block with the Remote in off-hand (Do the same thing but crouched to unpair). Use `/tech switch` for more configuration command info.

# Auto Turrets

Auto Turrets are a placeable EcoTech gadget that will auto target the nearest Enemy mobs within range with a volley of its turret projectile type approximately every 2-3 seconds. Auto Turrets are Signal Booster compatible and can be boosted up to 3 times. Auto Turrets come in 3 range tiers: Short-range (20 blocks), Medium-range (40 blocks), and Long-range (60 blocks). Auto Turrets currently have 3 projectile types; Standard arrows, and Spectral arrows. Spectral arrow Turrets are slightly rarer than standard arrow Turrets, have increased projectile speed, and do slightly increased damage. The rarest and deadliest tier of Turret is the grenade potion Turret which does a large amount of area-of-effect damage based on the range tier.

# Equipment Monitors

Equipment Monitors are single-use EcoTech devices which can be installed on any equipment with durability using the `/tech installmonitor` command which has an XP cost of 200 XP. Equipment monitors will provide warnings when the equipment the monitor is installed on falls below 50%, 10%, 5%, and 1% remaining durability.  

# Boosted Beacons
Boosted Beacons are currently in development. Check back soon!