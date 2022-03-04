# LOSTITEMS
You know, there a feature to let player see where's the closest death chest. All that player has to do is to execute this command
> `/noobhelper lostitems`

There is no permission required for this since they required to have `noobhelper.deathchest` to create one chest in the first place

<p align="center">
  <img src="https://i.ibb.co/XF9qSKF/lostitems-command.gif" alt="lostitems-command" border="0">
</p>

Of course it is modifiable when it comes to my plugin. Here is that you need to look into if you want to tweak a few lines

<p align="center">
  <img src="https://i.ibb.co/FzK8b4L/Death-Chest-In-Config.png" alt="Death-Chest-In-Config" border="0">
</p>

Looks like we have a lot to explain there, eh?\
Jokes aside, in this topic, you have to focus on the last <b>3</b> orange lines only.
```YAML
container_title: "%player%'s inventory at &4&lX:%x% Y:%y% Z:%z%"
```

This one is the title (or the name of the inventory) shows up when plugin finds a nearest death chest belongs to the play executed this command.\

> Available placeholders\
`%x%` - Shows location at X\
`%y%` - Shows location at Y\
`%z%` - Shows location at Z\
`%player%` - Shows player's registered name\
`%display%` - Shows player's nickname

```YAML
exp_bottle_name: "&eExp: &a%exp%"
```

Number of experience player lost after he/she died.

> Available placeholder\
%exp% - Shows number of experience

```YAML
no_previous_dead_location: "&eLooks like you're immortal, m8!"
```

Is the return message if there is no chest was found by the plugin.\
It happens if player neither didn't die after the plugin was added, or they did die but didn't have permission `noobhelper.death_chest` to save inventory.

## Tips
Command can be added one more argument to become `/noobhelper lostitems [id]` with **`[id]`** being the location of the chest to show the items contained inside the chest directly.

**`[id]`** can be obtained by accessing [***deathchests***](https://github.com/knighthat/NoobHelper/blob/master/deathchests) file located inside the plugin's folder. Any kind of text editor application can be used to read these file.

<p align="center">
  <img src="https://i.ibb.co/4jhPgwr/Death-Chest-Hierarchy.png" alt="Death-Chest-Hierarchy" border="0" height=400>
</p>

### Disclaimer: any changes made by following instructions can cause corruptions to your server. I'm not responsible for any thing that happens.

 Here is the hierarchical structure:
 - [Player's name]_[UUID]
   -  [World's name]
      - ***`[id]`***
        - [data]
 
When player dies, *`[id]`* will be created and stuffed with datas. You can change items and location here but I do recommend **NOT** to do so.
 
If you give player this *`[id]`*. That player will be able to locate the chest under one condition: **the chest must belong to player**

---

# RELOAD
Simply apply any changes made inside files.
> `/noobhelper reload` \
permission: _noobheler.command.reload_

<p align="center">
  <img src="https://i.ibb.co/XJkfKKB/reload-command.gif" alt="reload-command" border="0">
</p>

When a player execute this command, console will return a warning to notify.

<p align="center">
  <img src="https://i.ibb.co/wCFvLSp/Reload-Warning.png" alt="Reload-Warning" border="0">
</p>

Message can changed inside [***config.yml***](https://github.com/knighthat/NoobHelper/blob/master/config.yml) at line 

<p align="center">
  <img src="https://i.ibb.co/nzydcq6/Player-Reload.png" alt="Player-Reload" border="0">
</p>

> Available placeholder\
`%player%` - Shows player's registered name\
`%display%` - Shows player's nickname

# DELETECHEST
Allows operator to delete a certain chest to release spaces
> `/noobhelper deletechest [id]`\
permission: _noobhelper.command.reload_

<p align="center">
  <img src="https://i.ibb.co/sbxPYv1/deletechest-command.gif" alt="deletechest-command" border="0">
</p>

There is a confirm command and a countdown clock to prevent operator from accidentally delete a chest.\
Everything from countdown time to messages can be changed inside [***config.yml***](https://github.com/knighthat/NoobHelper/blob/master/config.yml) at

<p align="center">
  <img src="https://i.ibb.co/rsfx75d/Delete-Chest-Config.png" alt="Delete-Chest-Config" border="0">
</p>

Here is how it works after player executes command:
```YAMl
confirm_message: "&fPlease type &6/noobhelper deletechest confirm &fin &c%sec% seconds &fto delete this chest."
```
Returns this line once somebody executes command
```YAML
chest_deleted: "&aA death chest at &c&lX:%x% Y:%y% Z:%z% &ahas been removed!"
```
If confirmation issues within `countdown`
```YAML
timeout_message: "&4Timeout! &cPlease try again."
```
If not!
```YAML
missing_argument: "/noobhelper deletechest [id]"
```
If command stops at `/noobhelper deletechest`