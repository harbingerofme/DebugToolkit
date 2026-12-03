
## Changelog ##

### 3.24 ###

* **3.24.2**
    * Fixed the hook for `RoR2.Console.RunCmd` that was broken with 1.5.1.
    * Unlocked the new `interactable_angle_penalty` ConVar.

* **3.24.1**
    * Fixed `midgame` and `lategame`: Fixed the commands not working without MultiplayerModTesting.

* **3.24.0**
    * Added `list_pickup`
    * Modified `create_pickup`: The arguments have changed to `{pickup} [pickup_type] [player]`. Since `pickup` uniquely identifies all pickups, the `search` argument has been removed. This is technically a breaking change, but we assume this argument wasn't widely used. This also fixes key items not being supported previously.
    * Updated item commands to differentiate between `item_type` and `pickup_type`, where the former now supports Channeled items as well.
        * `give_item`, `remove_item`, and `random_items` continue using `item_type` which has been extended.
        * `create_pickup` has switched to `pickup_type` which is the old `item_type`.
        * `remove_item_stacks`, `remove_all_items`, and `clean_inventory` now remove Channeled stacks as well.
    * Updated `add_portal`: The `virtual` portal is now also supported.
    * Updated the message when a server command is run without a network session to include the name of said command.
    * Fixed `list_directorcards`: Fixed an NRE for spawn cards with missing prefabs.
    * Fixed autocompletion names not updating when the language changes. For developers who use this feature, the updated usage can be found [here](https://github.com/harbingerofme/DebugToolkit/blob/c216230e59b3006ce084bd9f9a0f8aca1daf0300/Code/AutoCompletion/README.md?plain=1#L58-L64).

### 3.23 ###

* **3.23.0**
    * Updated for Hallowed Concepts.
        * Added support for the `Rental` item type for any item commands that make use of it.
        * Modified `dump_build` and `dump_inventories` to als include key item information.
        * Modified `charge_zone`: The max charge now uses the max charge of the target zone instead of always using 100%.
    * Added key item commands:
        * `give_keyitem`
        * `remove_keyitem`
        * `list_keyitem`
    * Added karma commands:
        * `karma`: Change the current karma. A negative value disables it.
        * `dump_karma_triggers`: List all available karma triggers and their completion status.
    * Added quest commands:
        * `start_quest`
        * `list_quest`
    * Added trial commands:
        * `force_trial`: Set the next trial variant override either by index or partial variant name.
        * `dump_trial_variants`: List all trial variants for the current stage.
        * `trial_timer`: Change the remaining trial time.
    * Added `reload_stage`: Reload the current stage. Effectively a shortcut for `set_scene currentstage`.
    * Added `goto_boss`: Teleport outside the arena of the final boss for the current stage. This is also works when the Voidling runs away to a new location.
    * Added `clean_inventory`: Clear all items, equipment, and key item from a target.
    * Unlocked new cheat ConVars:
        * `acolyte_infinite_soul`
        * `champrush_skip`
        * `slipperyHexMult`
        * `slipperyHexSub`

### 3.22 ###

* **3.22.0**
    * A lot of the new changes have been contributed by [Wolfo](https://github.com/WolfoIsBestWolf), thanks!
    * Added `no_interactables`: Disables interactable spawning.
    * Added `set_difficulty`: Changes the difficulty setting mid-run.
    * Added `list_difficulty`
    * Added `spawn_drone`: Spawns a Drone/Turret as a minion with the specified tier.
    * Added `list_drone`
    * Added `spawn_lemurian`: Spawns a Devoted Lemurian minion with a certain item and Devoted Level.
    * Added `evolve_lemurians`: Evolve all Devoted Lemurians.
    * Added `remove_all_minions`: Removes all minions from a target without leaving a trace behind.
    * Added `give_equip_extra` and `remove_equip_extra`: Modify the equipment in a certain slot/set.
    * Added `dump_build`: Prints the list of commands required to recreate your inventory and minions.
    * Added `kill`: Kills the pinged target.
    * Added `give_void`: Similar to `give_lunar` but for Void Coins.
    * Added macros similar to some useful vanilla cfg files:
        * `peace`: Kills all enemies, disables enemy spawning, and turns god mode on.
        * `scanner`: Gives the Radar Scanner equipment with decreased cooldown for easy stage exploration.
    * Updated `give_item`, `random_items`, and `create_pickup`: The item type argument can now be partially matched.
    * Updated `charge_zone`: The charge argument is not required anyore and if omitted it will fully charge all holdout zones.
    * Updated `kill_all`: By default it now kills all characters not in the Neutral and Player teams with the new `enemies` keyword. An optional `true_kill` argument has also been added to kill any characters without the chance of revival.
    * Modified `random_items` and `create_potential`: The droptable argument's default value has been changed to `Tier1:100,Tier2:60,Tier3:4`.
    * Removed `delay`: This command was also introduced in Alloyed Collective with the exact same signature so this shouldn't affect anything.
    * Fixed `god` and `buddha`: Using an explicit on/off argument now properly updates the command's internal state.
    * Fixed `no_enemies` and `lock_exp`: Calling the command in the on state multiple times in succession no longer applies the command's hook again.
    * Fixed `restock_equipment`: Fixed an ArgumentOutOfRangeException when the target has never held an equipment before.
    * Fixed various command descriptions and moved `give_money` to the money commands in the README.
    * Refactored any command parsing and argument validation.

### 3.21 ###

* **3.21.2**
    * Updated `spawn_ai`: Added the `ally` keyword to the team parameter which makes the spawned target automatically your minion.
    * Fixed `spawn_as`: The new body now persists stage transitions, restoring pre-AC behavior.

* **3.21.1**
    * Fixed the cheat ConVars not getting unlocked.
      * Also enabled the following Alloyed Collective ConVars: `bag_disable_breakout`, `bounce_velocity`, `junk_unlimited`
    * Updated the README to mention that `ctrl+alt+f2` also opens the console and removed old recommended mods.

* **3.21.0**
    * Updated for the Alloyed Collective.
    * Added temp item support for item-related commands. A new `type` parameter is added to some commands before the `target` parameter, e.g., `give_item item count type target`. While this may interfere with pre-existing scripts that assume `target` is the third parameter, we expect `type` to be more frequently used which justifies this breaking change. Apologies for any inconvenience caused. The affected commands are:
        * `give_item`
        * `remove_item`
        * `random_items`
        * `create_pickup`
    * Modified `remove_item_stacks` and `remove_all_stacks`: They now remove both permanent and temporary stacks.
    * Modified the autocompletion to use the internal name of the selected option instead of its index. The index used to have some edge cases, e.g. in `create_pickup` it would be impossible to differentiate between item and equipment indices. This fix introduced a change in the Autocompletion API, but no mods are currently making use of it, so we're good.
    * Fixed the `team` and `dot` autocompletion to not rely on hardcoded enum values. They are now robust to future game updates and also allow compatibility with TeamsAPI. This feature was contributed by [Goorakh](https://github.com/Goorakh), thanks!
    * Fixed `noclip`: The command used to not work for the client if they simply toggled the value without an explicit on/off state.

### 3.20 ###

* **3.20.0**
    * Console changes:
        * **THE CONSOLE IS ENABLED BY DEFAULT.** There is no need to do `Ctrl+Alt+~` after launch anymore.
        * We have added `Page Up` as an additional key to toggle the console window if you can't figure out which key does it for your language. Configurable and can be turned off.
    * Added `delay`: Execute a set of commands after a period of time.
    * Added `stop_timer`: Pause/unpause the run timer. Only works for "Stage" and "TimedIntermission" stages and can be used to lock the difficulty. This only pauses the stopwatch and not the game physics, for the latter use `time_scale 0`.
    * Added optional explicit "enable" argument for toggle commands. Useful for macros that require deterministic results, e.g., `god 1; no_enemies 1`. Affects the following commands:
        * `god`
        * `buddha`
        * `noclip`
        * `no_enemies`
        * `lock_exp`

### 3.19 ###

* **3.19.3**
    * Holding the arrow key in the console window for smooth scrolling now works as expected for all time scales. However, when time is frozen it requires a new key press to cycle to the next/previous command.

* **3.19.2**
    * Fixed `force_family_event`: Update hooks for 1.3.7 and modify the command to only apply its hooks once.

* **3.19.1**
    * Fixed `spawn_ai`: Fixes NRE when explicitly using -1/None for the elite argument.

* **3.19.0**
    * Added `hurt`: Damage yourself or another target.
    * Added `heal`: Heal yourself or another target.
    * Added `list_survivor`
    * Updated `spawn_ai`: Prints a message if the selected elite is from a disabled expansion.
    * Updated `give_dot`: Adds an explicit duration for Lunar Ruin and also prints a message if a selected DoT does not have one.

### 3.18 ###

* **3.18.3**
    * Fixed `give_money`: Properly grants War Bonds buff stacks when given a positive amount of gold.

* **3.18.2**
    * Fixed explicit simulacrum waves from crashing when `next_boss` is not set.

* **3.18.1**
    * Updated `noclip`: Apply its hooks once per session to prevent stutter when toggling the command.
    * Updated `next_boss`: Also apply its hooks once per session. Futhermore, the next boss state does not persist between runs anymore if it is not consumed in the current run.
    * Items, equipment, and survivors are blocked internally by ror2 if the relevant expansion is currently disabled. A message is shown in such cases. Affects `give_item`, `remove_item_stacks`, `give_equip`, and `spawn_as`.
    * Updated `set_artifact`: Also ignores expansion-locked artifacts.
    * Fixed `dump_stats`: Report correct attack speed base value while also removing level stat values that are most likely pointless, e.g., levelCrit.
    * Various fixes for `dt_bind`:
        * Binds with overlapping sets of keys are not triggered at the same time, e.g., "x" and "x+y". Key binds can now be a combination of only a set of specific modifiers ("left shift", "left ctrl", "left alt", and their "right" equivalent ones) and a single other key.
        * Key combos are now treated as invariants; "x+y" and "y+x" are not unique combinations anymore.
        * Fixes the command sometimes overwriting an existing macro if another macro had been previously deleted.
        * The orange command hint now appears above the command when typing it. This also applies to `dt_bind_delete`.
    * Added a section in the README for when to use quotes in command arguments. Read about it at "Command Parsing".

* **3.18.0**
    * Updated `spawn_interactable` : Interactables with collision do not clip the player into the ground or spawn under their feet.
    * Updated `respawn` : Now places the player at the closest ground node instead of back at the spawn point.
    * Updated `remove_buff` : Correctly reports how many stacks are removed since negative stacks are not possible anymore. A related note in the README has also been removed.
    * Updated `dt_bind` : Key names with a space are parsed correctly, e.g. "page down". Key combinations are now also possible, e.g. "left shift+x".
    * Various updates to the permission system:
        * `perm_enable` can parse integers as bool.
        * The functionality for `perm_mod` has been implemented.
        * Permission registration is more robust to errors and now only considers server commands. The `say` command from vanilla has been whitelisted so users can still use the chat.

### 3.17 ###

* **3.17.0**
    * Updated `add_portal` and `spawn_portal`: Adds the green portal.
    * Updated `set_artifact`: The enable argument is now optional for individual artifacts and will toggle their state if not supplied. It is still required for "all" artifacts.
    * Updated `dump_stats`: Fixes stat values rounding down to integers.
    * Updated `dump_state`: Fixes the command executing outside of a run and the equipment cooldown not scaling with cooldown-related items.
    * Fixed cheat ConVars not getting unlocked.
    * Fixed autocompletion not working when pressing tab during a run.
    * Fixed `help` and `find` from vanilla not printing any output. Let us know if there are more such commands you frequently rely on.
    * Fixed `no_enemies` not preventing enemies from spawning from Halcyon Shrines and the event trigger on Prime Meridian.
    * Fixed an NRE on stages that have no interactable categories or when they contain a non-interactable spawn card.
    * Fixed an NRE for item giving commands when the target argument is invalid.
    * Fixed the wording in the object not found message.

### 3.16 ###

* **3.16.2**
    * Updated to work with Seekers of the Storm update.
    * Fixed a bug with autocompletion where if the parameter were a number, e.g. "01", the dropdown would match that with the language text instead of its catalog index.

* **3.16.1**
    * Fixes macros not working in Photomode

* **3.16.0**
    * Added `list_scene`
    * Updated `next_stage`: Adds partial and case-insensitive name matching and also supports the stage language names. Filters out offline scenes from the autocompletion as they are invalid inputs.
    * Fixed throwing an error when an expansion-locked stage was used for `next_stage` and `set_scene`. A friendly message is printed instead.

### 3.15 ###

* **3.15.0**
    * Updated project for the Devotion Update. Fixes `create_potential` that was broken because of it.
    * Added the keyword `devotion` for the target of item commands to modify the player's devotion inventory.
    * Updated `noclip`: Allows toggling the setting while dead and it does not disable itself when changing scenes.
    * Updated `set_artifact`: Fixes disabling all artifacts not removing the Kin display.
    * Updated `post_sound_event`: Now works client-side and also accepts either an event name or event ID.
    * The console now prints a message if a server command is used offline, e.g., on the main menu.
    * Enabled/disabled toggling messages are now color-coded green/red.

### 3.14 ###

* **3.14.0**
    * This update is carried by [SChinchi](https://github.com/SChinchi), thanks!
    * Added `set_artifact`: Enable/disable any Artifact.
    * Added `list_artifact`
    * Added `charge_zone`: Set the charge of all active holdout zones between 0 and 100.
    * Updated `kill_all`: Fixes a crash when a killed entity instantly spawns a new one, e.g., Mending Elites.
    * Updated `spawn_as`: Now internally uses CharacterMaster.TransformBody for simplicity. This has no effect in functionality.
    * Updated `teleport_on_cursor`: Fixes a crash when used with survivors that lack a KinematicCharacterMotor component.
    * Updated package references.
    * Fixed the NetWeaver not working. Now a fork can build a networked version with the workflow already in place.
    * Fixed the ping functionality to refer to the correct entity for commands that are submitted by a client to the server.
    * Updated the command autocompletion functionality. Now features autocompletion for all arguments past the first one, match highlighting, and match aliases for each option. A reminder of the command's signature also appears above the input field while typing. This functionality is open to other mods to make use of. More info [here](https://github.com/harbingerofme/DebugToolkit/tree/master/Code/AutoCompletion).

### 3.13 ###

* **3.13.0**
    * This update is carried by [SChinchi](https://github.com/SChinchi), thanks!
    * Add config for allowing keybinds with a runtime inspector.
    * Added `spawn_portal`: Spawns any portal in front of the player.
    * Updated `add_portal`: Now strictly for the teleporter related portals. Improved the void portal logic.
    * The infinite portal has been excluded from all of this because there is nothing special about it; it has no special destination and uses the run's next scene.
    * Updated `next_boss`: Fix the command spawning the max allowed count for 0 credit spawn cards.

### 3.12 ###

* **3.12.0**
    * This update is carried by [SChinchi](https://github.com/SChinchi), thanks!
    * Breaking change `set_run_waves_cleared` -> `run_set_waves_cleared`: To be consistent with the stage command counterpart.
    * Updated `create_pickup` and `create_potential`: Can now specify direction. Giving control of the spawning direction also allows one to spawn lunar coins on pressure plates more easily. Slightly adjusted the forward magnitude so that the objects don't go too far when aiming at 45 degrees.
    * Updated `spawn_as`: Fixes the command rolling a random body instead of the specified one when Metamorphosis is enabled.
    * Updated `next_boss`: Fixes the command rerolling the selection in some rare cases.
    * Updated `god`: The command now works similarly to both `buddha` and `no_enemies`, which persist between runs. And like the latter, there is no reason to have the value toggleable only within a run.
    * Updated arguments partial matching for commands. Details in PR #164
    * Updated `noclip`: Fix the command not working for flying entities. Fix noclip not behaving correctly after quitting a run with it on. Fix noclip restoring gravity even inside anti-gravity zones.

### 3.11 ###

* **3.11.0**
    * This update is carried by [SChinchi](https://github.com/SChinchi), thanks!
    * Updated `give_money`: Support negative amounts. This change was actually done in 3.10 but forgor to put it into the changelog.
    * Added `create_potential`: Creates a potential in front of a player. The first item tier defined in the droptable decides the color of the droplet and what items will be available with the Artifact of Command.
    * Some commands support a weighted item selection, referred to as _droptable_. More info in the README.
    * Updated `random_items`, `midgame`, and `lategame`. The last two now restore their behavior to the original `Inventory.GiveRandomItems` functionality.
    * Added `restock_equip`: Restock charges for the current equipment.

### 3.10 ###

* **3.10.0**
    * This update is carried by [SChinchi](https://github.com/SChinchi), thanks!
    * Updated `give_item`, `give_equip`, `random_items`, `remove_item`, `remove_item_stacks`, `remove_all_items`, `remove_equip`: Add the keywords "evolution", "simulacrum", and "voidfields" for item-related commands.
    * Updated `spawn_ai`: null spawn_card, player clipping, flyers flung away.
    * Updated `buff` commands: Work for masterless bodies.
    * Ignore keybinds when an inspector window is open.
    * Updated `force_family_event`: Fix some edge cases. [Details here](https://github.com/harbingerofme/DebugToolkit/pull/155)
    * Updated `give_money`: Support negative amounts.
    * Add `prevent_profile_writing`: Prevent saving the user profile to avoid bogus data. Enable before doing something and keep it until the end of the session.

### 3.9 ###

* **3.9.0**
    * This update is basically carried by [SChinchi](https://github.com/SChinchi) and [RandomlyAwesome](https://github.com/yekoc), thanks!
    * Added `buddha` (aliases: `budha`, `buddha`, `buda`, `budda`): Become immortal. Instead of refusing damage you just refuse to take lethal damage. It works by giving all damage a player takes `DamageType.NonLethal`.
    * Added `dump_buffs`, `dump_inventories`, `dump_stats ` and `dump_state `: [Image showcasing the new commands](https://user-images.githubusercontent.com/57867641/273559529-cc505004-4f21-474a-84ed-672227183f65.png). The buff/inventory ones are useful for keeping track of who has what. The latter is also helpful to verify which characters get any NoTier items. The stats one is mostly for wiki work, while the state one to get current stats during gameplay and/or skill cooldowns, entity state and AI values.
    * Added various simulacrum commands: `next_wave`, `set_run_waves_cleared`, `force_wave ` and `dump_state `: `next_wave` (similar to `next_stage` for a classic run). `set_run_waves_cleared` {wave} (similar to `set_run_stages_cleared`). `force_wave` [wave_prefab] (similar to `force_family`). They add control to fast-track progression to certain wave numbers, e.g., transition waves, and force certain wave augments.
    * Updated `create_pickup`: Add autocomplete support, fix equipment not found without the 'equip' search. Add void coin support; useful for the Released From The Void mod. Explicit arg strings should be prioritised before partial search terms to avoid ambiguity.
    * Updated `give_equip`: Explicit arg strings should be prioritised before partial search terms to avoid ambiguity.
    * Updated `spawn_interactable`: Fix floating interactables when on ground.
    * Updated `midgame` and `lategame`: The previous update changed the command signature for `random_items` to include tiers. They now correctly include tier 1 to 3.
    * Updated `spawn_ai`: Fix spawns not properly getting UseAmbientLevel item, Evolution items, and artifact effects such as Swarms.

### 3.8 ###

* **3.8.2**
    * Updated `give_item` and `remove_item`: A negative amount is an alias for the other command and vice versa. Also simplified the code internally. Thanks [SChinchi](https://github.com/SChinchi)
    * Some changelog entries were missing for the `3.8.0` update, they have been retroactively added.

* **3.8.1**
    * Updated `random_items`: Can now specify which tiers of items you want to include. By default, all tiers are included.
    * Added: `list_itemtier`
    * Updated `next_boss`: Should work correctly for any master. Work consistently in simulacrum.
    * Fix commands (`spawn_ai` `next_boss`) that had an elite type arg. Specifying `-1` / `None` now works correctly.
    * Fix networked commands like `noclip` or `time_scale` not working in all custom gamemodes.

* **3.8.0**
    * This update is basically carried by [SChinchi](https://github.com/SChinchi), thank you!
    * Added: `give_buff`
    * Added: `give_dot`
    * Added: `remove_buff`
    * Added: `remove_buff_stacks`
    * Added: `remove_all_buffs`
    * Added: `remove_dot`
    * Added: `remove_dot_stacks`
    * Added: `remove_all_dot`
    * Added: `list_buff`
    * Added: `list_dot`
    * Details of how to use these commands are listed in the README file.
    * Many commands have a much better description of how they work and the errors printed in the console in case of misuse should also be clearer.
    * Ping functionality has been added for some commands, refer to the README for a complete list and look for the `pinged` arg.
    * Updated `remove_item`: Split into `remove_item_stacks` and `remove_all_items`.
    * Fixed `next_boss`: It just works.
    * Fixed `list_interactable`: Should now show all possible entries.
    * Fixed `list_directorcards`: Should now show all possible entries.
    * Fixed `force_family_event`: Wasn't working since SOTV DCCS pool changes.

### 3.7 ###

* "Survivors of the Void"
* **General**
    * Updated to work with the new game update.
* **3.7.1**
    * Fixed: `scene_list` was not prodiving all scenes. Thank you [DestroyedClone](https://thunderstore.io/package/DestroyedClone/)!
    * Fixed: `spawn_as` made people softlock.
    * Added: Support for void portals. Thank you [DestroyedClone](https://thunderstore.io/package/DestroyedClone/)!
    * Fixed: `set_scene` was broken.
    * Added: `set_scene` now also allows numbers from `scene_list` to be passed.
    * 'Fixed': `set_scene` and `next_stage` allowed players to visit DLC scenes when the DLC was not enabled.
* **3.7.2**
    * Added split assembly support Thank you [HeyImNoop](https://thunderstore.io/package/Heyimnoob/)
    * Started work on better interactible loading. Thank you [HeyImNoop](https://thunderstore.io/package/Heyimnoob/)
* **3.7.3**
    * Added filtering to listing commands (list_item, etc). Thank you [DestroyedClone](https://thunderstore.io/package/DestroyedClone/)

### 3.6 ###

* "DebugToolkit"
* **General**
    * Microsoft.CSharp.dll dependency is gone.
* **Additions**
    * `spawn_interactable` Now support custom interactables.
    * `spawn_interactible` Does the same as `spawn_interactable`.
    * `lock_exp` toggles EXP gain, note that this applies to all players. Thank you [DestroyedClone](https://thunderstore.io/package/DestroyedClone/)!
*  **Fixes**
    * Description of `add_portal` now mention the null portal, also you can now spawn it in teleporter-less stages.

### 3.5 ###

* "Anniversary Update"
*  **Fixes**
    * Updated for anniversary update.
    * **3.5.1** Updated for the update to the anniversary update.

### 3.4 ###

* "Full Release"
* **General**
    * **3.4.1** Made some internal classes public.
    * **3.4.1** Now supports custom stages too.
    * **3.4.1** Now has keybinds and macros.
    * **3.4.1** We are considering moving the permissions module to it's own seperate mod. Please give your feedback.
    * **3.4.2** Harb was a dumb dumb and didn't put the Microsoft assembly in the zip.
    * Updated for game version `1.0`.
    * ~~We are considering adding macros and keybinds to the base mod. [We would like your input on this.](https://github.com/harbingerofme/DebugToolkit/issues/101)~~
* **Additions**
    * **3.4.1** `dt_bind` You can now bind keys to macros. 
    * `list_item` When we removed this command, we forgot that people can forget. As the game now counts over 100 items, there's value in adding these lists back. They have been improved for more user readability.
    * `list_equip` (see list_item)
* **Fixes**
    * **3.4.1** Fixed an issue introduced in Gameversion 1.0.1 where `list_item` and `list_equip` wouldn't work.
    * **3.4.2** Fixed needing to have a config file so a config file could be generated.
    * **3.4.2** Fixed not having the Microsoft assembly in the zip.

### 3.3 ###

* "Artifacts"
* **General**
    * **3.3.2** Improved networking
    * **3.3.1** Removed minirpclib as a dependency. [Learn how for your own mod here](https://github.com/risk-of-thunder/R2Wiki/wiki/Networking-with-Weaver---The-Unity-Way)
    * Updated for artifacts.
    * `give_money` is now compatible with ShareSuite's money sharing.
    * We did a lot of cleanup behind the scenes. You won't notice this (hopefully), but it makes everything easier to maintain.
    * We've added some predefined macros for testing. We still recommend the macro plugins linked in our description if you want to define your own macros.
* **Additions**
    * **3.3.2** Permission System can now be enabled on the RoR2 Assembly Console Commands.
    * `random_items` generates an inventory of items for you.
    * `give_equip random` now gives you a random equipment from your available drop pool.
    * `midgame` and `lategame` allow you to test your mod in a typical mid/endgame scenario. The presets come from HopooGames.
    * `dtzoom` gives you some items to make you move around the map faster. This is a macro that was present in the original release of RoR2.
* **Fixes**
    * **3.3.2** Fix noclip failing to work in any subsequent run after it was activated.
    * **3.3.1** Fix incorrect parsing on some arguments in commands. Thank you Violet for reporting these!
    * **3.3.1** Removed double embbeded dependency. This shaves off about half the file size!
    * Fix a faulty ILHook in CCSetScene
    * Fix `spawn_as`.

### 3.2 ###

* "Dedicated Servers"
* **General**
    * Commands are now safe to run with a dedicated server as the sender. Want to know how you can issue commands during runtime as a server? [R2DSE](https://github.com/harbingerofme/R2DS-Essentials)
        * Some commands have not yet been implemented this way and merely do nothing, expect fixes for that in `3.2.X` updates.
        * When a player is needed for a command, dedicated servers will have to fully qualify their command.
* **Additions**
    * **3.2.1** reworked `spawn_ai` so that it can now spawn multiple enemies. As a result the command arguments have been shuffled around a bit.
    * Added the null portal to `add_portal`
    * `reload_all_config` makes a best effort to reload all plugins' configurations.
    * Permission system:
        * There's a config for the permission system located in your `bepinex/config/` folder after running the new version once.
        * The permission system is by default DISABLED.
* **Fixes**
    * **3.2.2** Fix seeveral premature game ends with noclip enabled crashing outside stuff.
    * **3.2.2** DT now correctly handles nonpostive enums. this fixes an annoying persistent issue in `spawn_ai`.
    * **3.2.1** `spawn_ai` now parses braindead if it's an integer.
    * **3.2.1** Fix `spawn_as` crashing dedicated servers.
    * **3.2.1** fixed_time now actually sets/displays the ingame time. Thank you [@Rayss](https://github.com/SuperRayss).
    * `Noclip` now disables the out of bounds teleport. Go take a look at that collossus head!
    * `add_portal` now gives a nicer error message with all available portals
    * Reenabled `next_boss`. Behaviour might still be weird.
* **Known Bugs**
    * Some commands work improperly when connected to a dedicated server with this enabled. Due to the amount of testing required basically doubling because of dedicated servers, we ask you to report these issues as you spot them.
* Other things:
    * Want to get bleeding edge builds? Check out our [Discord](https://discord.gg/yTfsMWP)!

### 3.1 ###

* "DebugToolkit"
* **General**
    * **3.1.2:** Disabled `next_boss` so that everyone can use it to update their mods.
    * **3.1.1:** Now known as DebugToolkit on Thunderstore.
    * **3.1.1:** Removed obsoleted commands.
    * **Paddywan** has left the modding community. We thank them for their contributions to this project and wish them the best of luck in future endavours.
    * **iDeathHD** has joined the team behind RoR2Cheats/DebugToolkit, their expertise has been of amazing use and we're excited to have a joint venture in this.
    * You may have noticed *MiniRPCLib* is a new dependency. This is to network cheats better over the network. Functionally nothing has changed.
    * A secret new convar is added: `debugtoolkit_debug`. Only available for those people who read the changelog. ❤️
    * Various commands have had their ingame descriptions updated to better inform what args are expected.
    * added the *"all"* overload to `add_portal`.
    * *Modders stuff:* Hooks that do not permanently need to exists have been been made to only exist for as long as they are needed.
    * *Modders stuff:* All hooks, temporary or not, have been added to the readme to help resolve mod conflicts.
* **New Commands**
    * **3.1.1:** `post_sound_event` Sounds be hard. This should help.
    * `next_boss` We've worked hard on this. We hope you find use for it. *(And with 'we', Harb means the other contributor who isn't Harb nor iDeathHD.)*
    * `give_lunar` Editing your save is an unnessecary task. This command is restricted to the issuing player to prevent grieving.
    * `remove_item` While this functionality could already be achieved with *give_item* and a negative amount, this was not obvious.
    * `remove_equip` While this functionality could already be achieved with `give_equip None, this was not obvious.
    * `create_pickup` A lot of custom item mods also need to test their descriptions. Maybe you have an on pickup hook.
    * `force_family_event` We initially tried it being able to do any family, but this proved to be hard. So instead we force an event to happen next stage.
    * `noclip` Fly freely through the map.
    * `kick` Not much to say there are better ways to resolve your issues with players. 
    * `ban`You can talk it out.
    * `spawn_interactible` Implemented with full range of interactles, not limited to types. Accepts InteractableSpawnCard partial as parameter.
* **Fixes**
    * `Spawn_as` now temporarily disables arriving in the pod to prevent not being able to get out of a pod.
    * Clients now see the output of commands with the ExecuteOnServer flag. *This change only applies to commands created by this mod.*
    * Host now sees the input of commands with the ExecuteOnServer flag. *This change applies to all commands, even that of other mods.*
    * `set_team` is now smarter in detecting which team you want.
    * `add_portal` now sets better values to get the vanilla orb messages to appear in chat.
    * Several issues with argument matching are now resolved better.
    * Special characters are now handled better (or rather, are ignored completely) when matching arguments.
    * `set_scene` is now no longer denying access to you because you don't have cheats enabled. (you do, after all.)

### 3.0 ###

* "Initial Release"
* **General**
    * Reworked almost every command to be more maintainable. This should have no impact on current users.
    * FOV is now outside the scope of this project and has thus been removed
* **New Features**
    * Object & Character names can now be queried using partial language invariants. For example: `give_item uku` will give one ukulele under "en".
    * Several vanilla cheats have now been unlocked.
* **Fixes**
    * No longer forcefully changes FOV settings.
    * No longer hooks stuff for disabling enemies, improving mod inter compatibility.
    * `seed` is now networked.
    * Elites now spawn with correct stats, and should be update-proofed.

### < 3.0 ###

See [the old package](https://thunderstore.io/package/Morris1927/)

---

## Hooks ##

This mod always hooks the following methods:

* `On.RoR2.Console.InitConVar` - We do this to 'free' the vanilla convars and change some vanilla descriptions.
* `On.RoR2.Console.RunCmd` -  We do this to log clients sending a command to the Host.
* `IL.RoR2.Console.Awake` - We do this to 'free' `run_set_stages_cleared`.
* `IL.RoR2.Networking.GameNetworkManager.CCSetScene` - We do this to 'free' `set_scene`.


This mod hooks the following methods when prompted:

* `On.RoR2.PreGameController.Awake` - We use this to change the seed if needed.
* `On.RoR2.CombatDirector.SetNextSpawnAsBoss` - We use this for `set_boss`.
* `On.RoR2.ExperienceManager.AwardExperience` - We use this for `lock_exp`.
* `On.RoR2.Stage.Start` - We hook this to remove the IL hook on ClassicStageInfo.
* `IL.RoR2.ClassicStageInfo.Awake` - We hook this to set a family event.
* NoClip requires 3 hooks:
    * `On.RoR2.Networking.GameNetworkManager.Disconnect` 
    * These two trampoline hooks are initialized, but are only applied on prompt:
        1. UnityEngine.NetworkManager.DisableOnServerSceneChange
        2. UnityEngine.NetworkManager.DisableOnClientSceneChange
    
