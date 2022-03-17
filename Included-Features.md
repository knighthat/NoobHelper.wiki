# Break Assistant
Are you tired with mining block by block? If you do, this feature is all you need.

<p align="center">
  <img src="https://i.ibb.co/PG9WD43/Block-Break-Assistant.gif" alt="Block-Break-Assistant" border="0">
</p>

Looks fantastic, right? One click is all you need to make this what happen (Of course you have to make some changes inside [***config.yml***](https://github.com/knighthat/NoobHelper/blob/master/config.yml))\
Let's take a look what are your options for this feature

<p align="center">
  <img src="https://i.ibb.co/HYtpDMy/Break-Assistant-Config.png" alt="Break-Assistant-Config" border="0">
</p>

99% of my feature can be enabled/disabled in case you don't want it in your server but you need the rest. So you will have the `enabled: true` to adjust that.
```YAML
requirements:
  sneaking: true
  permission: false
  survival_mode: true
```
These are some basic requirements to execute Break Assistant. If `sneaking` is true then player have to hold whatever key to go into couch mode.\
If you want player has to have permission `noobhelper.break_assistant` in order to perform this action, just change the false at `permission: false` to true and reload plugin and that's it.\
Currently, `survival_mode` is the only option you can turn on because I don't see any other game modes except **Survival** and **Creative** that allow player to break blocks. And since Creative Mode can cause so many problem if player accidentally break a block when this feature is turned on, so I decided to add this switch to prevent that from happening.

```YAML
max_block:200
```
Default: 200\
This limit the maximum blocks that can be broken at once to prevent server from overload as well as prevent player from breaking something they will regret later (massive destruction for example).

```YAML
food_consumption:
  enabled: true
  rate: 0.1
```
Just like Minecraft Vanilla, you mine a certain number of block, you'll get hungry. If you want to keep this mechanism go on and on, leave the `enabled` on true, otherwise, turn it of.\
Plugin will decide whether or not to take away one food unit in the food bar if the condition of `rate` is met.\
For example, `rate: 0.1` means that player will lose 1/10 food bar for every block the plugin mines. And consume a total of 1 food bar every 10 blocks are mined by the plugin.
```YAML
apply_damage: true
```
Another feature comes from Minecraft Vanilla itself. You mine a block and if you're lucky your tool will remain the same durability.\
The chance depends heavily on the level of **`UNBREAKING ENCHANTMENT`**. Means that the higher the level of the enchantment, the harder for it to damage your tool.\
In case you're curious about the algorithm
```JAVA
chance = random number range from 1 to 100
protection = 100 / (enchantment level + 1)

if chance less or equals than protection we apply one damage to item that used to mine the block.
```
The last 3 lines are kind of optional, where `add_delay: true` means that plugin will wait a little bit before breaking next block. And how long depends on `delay: 1` option right below it (remember we're talking about ticks in time, with every second in real life, the sever counts 20 times hypothetically)\
`add_effect: true` basically means that there will be sound and particles when a block is broken (which add more lag and delay to your server). But the problem is that it only apply for server that is running on version at least 1.16.4

# Fast Leaf Decay
This feature is very simple you cut down a tree, all the leaves attached to it will be decayed in a blink of an eye. That's it!

<p align="center">
  <img src="https://i.ibb.co/2n99p0c/Faster-Leaf-Decay.gif" alt="Faster-Leaf-Decay" border="0">
</p>

This feature doesn't require any permission since it doesn't really know who cut down the tree.

<p align="center">
  <img src="https://i.ibb.co/6bSjgdX/Fast-Leaf-Decay-Config.png" alt="Fast-Leaf-Decay-Config" border="0">
</p>

Configuration for this feature is pretty easy too, here's what you got:
`enabled: true` is for you to turn it on and off
`slowness: 1` is how long plugin has to wait before remove the leaf (counts by ticks which 20 ticks is one second in real life)
`add_effect: true` allows particles and sound to be played on each leaf gets decayed.

# Smart Harvest
> Requires permission: _noobhelper.smart_harvest_ 

No more break the crops then plant it back again. Simply just right-click on the crop that is able to be harvest and you're good to go! No more re-planting

<p align="center">
  <img src="https://i.ibb.co/b3K1PD3/Smart-Harvest.gif" alt="Smart-Harvest" border="0">
</p>

Special tools can be specified inside [***config.yml***](https://github.com/knighthat/NoobHelper/blob/master/config.yml) under smart_harvest#special_tools.

<p align="center">  
  <img src="https://i.ibb.co/1XNDpFz/Smart-Harvest-Special-Tool.png" alt="Smart-Harvest-Special-Tool" border="0">
</p>

To point a specific tool, such as a hoe made of wood, type in **_WOODEN_HOE_**. To accept every material of a hoe, type in **_HOE_**.


# Equipment Reload
This is one of the most useful features in my plugin.
> Imagine you're going into a cave, mining desperately and BOOM, your tool just broke itself. What are you gonna do now, oh, you open inventory to bring the same tool to the same slot before. And BOOM, creeper blew you up. It sucks, right? Yes, but no more. Equipment Reload here to rescue.

<p align="center">
  <img src="https://i.ibb.co/zJKSb3B/Tool-Replacement.gif" alt="Tool-Replacement" border="0">
</p>

Tool Reload will do everything for you after your tool break, which include checking inventory for the same item -> bring it to the slot where the last one broken without you to do anything, not mention it's lightning fast.

Replaceable items will be divided into 4 types:
```YAML
weapon class contains:
  - BOW
  - SWORD
  - TRIDENT
  - CROSSBOW
```

```YAML
armoor class contains:
  - HELMET
  - CHESTPLATE
  - LEGGINGS
  - BOOTS
```

```YAML
shield class contains:
  - SHIELD
```

```YAML
tool class contains:
  - TOTEM_OF_UNDYING
  - Every breakable items haven't listed above.
```
 
 
# Trash Bin
Your server constantly filling with trash? You can't really destroy [Netherite Items](https://minecraft.fandom.com/wiki/Netherite)? Here comes another feature to help you with it.

<p align="center">
  <img src="https://i.ibb.co/6nTFZsQ/TrashBin.gif" alt="TrashBin" border="0">
</p>

Once items are loaded inside the container and player turn the container off, a confirmation menu will pop-up asking if player is sure with items being deleted. `Yes` button makes sure they will be gone, `No` will return everything back to owner's inventory.

<p align="center">
  <img src="https://i.ibb.co/kHqDmWt/Trash-Bin-Confirmation-Menu-Config.png" alt="Trash-Bin-Confirmation-Menu-Config" border="0">
</p>

```YAML
represent_item: CHEST
border_material: BLACK_STAINED_GLASS_PANE
accept_material: GREEN_STAINED_GLASS_PANE
decline_material: RED_STAINED_GLASS_PANE
```
These are material used to show inside the menu. More [**HERE**](https://papermc.io/javadocs/paper/1.18/org/bukkit/Material.html)

# Death Chest
> permission: _noobhelper.death_chest_
<p align="center">
  <b>
    BEST FEATURE IN THIS PLUGIN SO FAR!<br>
    In the future, there will be a separate plugin for this feature ONLY,   where advanced optimization and sub-features are stuffed in it. Be ready!
  </b>
</p>

When a player dies, plugin creates a chest in order to save item. To retrieve items, player needs to right-click or break the chest. Required original owner to be retrieved successfully!

<p align="center">
  <img src="https://i.ibb.co/fNGxPjC/Death-Chest.gif" alt="Death-Chest" border="0">
</p>

There is a special button allows player to review items inside, plus, the location that chest was created.

<p align="center">
  <img src="https://i.ibb.co/tKcnnGH/Special-Button-Hover.png" alt="Special-Button-Hover" border="0">
  <img src="https://i.ibb.co/X254NkQ/Special-Button-Click.png" alt="Special-Button-Click" border="0" width=820>
</p>

And every single line can be changed in [***config.yml***](https://github.com/knighthat/NoobHelper/blob/master/config.yml) at 

<p align="center">
  <img src="https://i.ibb.co/r7R7vrk/Death-Chest-Config.png" alt="Death-Chest-Config" border="0">
</p>

Looks scary, isn't it? But no worries, they're just messages (mostly) so leave it as is still good, tho.

```YAML
content_message: "&2Click %&b&l[HERE]% &2to review your lost items"
```
This line very special since the `%[HERE]%` will be replaced by a special button. **HOWEVER**, the text will be kept. Thus, use it wisely!

# GUI Shortcuts
It's very frustrating carrying all the necessary utility blocks to use it in the time of need. Such a waste of space, right?\
Here goes one command to sort it all out for ya.
<details><summary>Examples</summary>

  <p align="center">
    <img src="https://i.ibb.co/nDd6wfp/Stonecutter-Command.gif" alt="Stonecutter-Command" border="0">
  
    <img src="https://i.ibb.co/kQd6DKR/Smithing-Table-Command.gif" alt="Smithing-Table-Command" border="0">
  
    <img src="https://i.ibb.co/mX9hpkH/Loom-Command.gif" alt="Loom-Command" border="0">
  
    <img src="https://i.ibb.co/5MWM431/Grindstone-Command.gif" alt="Grindstone-Command" border="0">
  
    <img src="https://i.ibb.co/PNTX8Mn/Cartography-Command.gif" alt="Cartography-Command" border="0">
  
    <img src="https://i.ibb.co/xMGkJMW/Workbench-Command.gif" alt="Workbench-Command" border="0">
  
    <img src="https://i.ibb.co/R3pRmQq/Anvil-Command.gif" alt="Anvil-Command" border="0">
  </p> 

</details>

Specially, custom aliases can be modified for each command inside [***config.yml***](https://github.com/knighthat/NoobHelper/blob/master/config.yml)

<p align="center">
  <img src="https://i.ibb.co/ZGRt4yW/Custom-Aliases-GUIShortcuts.png" alt="Custom-Aliases-GUIShortcuts" border="0">
</p>

[Reload command](https://github.com/knighthat/NoobHelper/wiki/Available-commands#reload) will update the aliases **BUT** restarting server is **RECOMMENDED** 