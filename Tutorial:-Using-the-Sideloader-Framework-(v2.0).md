The Sideloader Framework is a feature of the LE1 Community Patch that was introduced in version 2.0. This tool allows you to load additional package files into existing parts of LE1 without creating level streaming objects, messing with streaming states, or creating compatibility issues with the master level files. The framework allows you to define additional level files in a Config Delta file which will be loaded by the game automatically. Previously, this framework was a standalone mod.

## Setting up a Config Delta file

LE1 Community Patch inserts a new class into the basegame to handle the sideloader. Other mods can merge into this class to add streaming behavior using the [Config Merge feature](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md) added in version 8.1 of the ME3Tweaks Mod Manager. Please follow the documentation on the mod manager to fully understand how this merge feature works.

Add a new .m3cd file to your mod's CookedPCConsole folder that starts with `ConfigDelta-`. For example, Mako Squadmate Banter's file is called `ConfigDelta-MakoAmbientsSideload.m3cd`. 

```ini
[BioGame.ini SFXGame.SideloaderFramework]
+Levels=(LevelName="YOUR_LEVEL_NAME_HERE", LoadIfPrefix=("BIOA_UNC10_01", "BIOA_UNC10_02"))
```

Above is a template for your .m3cd file. The first line tells the mod manager to merge into the added Sideloader Framework class, while the second line is a template for adding a level into the game.

## Configuring Levels
For each additional level you would like to be streamed in to the game, you will add an item to the Levels array with a new line in your config delta file. This item is an instruction set on when/where your file should be loaded or visible. The primary feature is to pick existing levels in the game that your added level will be loaded alongside. Additionally, there are options to gate your level load off of plot bools or conditionals.

An item in the Levels array is an instruction struct of the following format:

```c++
struct SideloadInstruction 
{
    var string LevelName;
    var array<string> LoadIfPrefix;
    var int ConditionalId;
    var int StateId;
    var bool MatchGameStreaming;
};
```

Here is how each field in the struct affects the streaming of the game:

| Field Title            | Data Type       | Description                                                  |
| ---------------------- | --------------- | ------------------------------------------------------------ |
| **LevelName**          | String          | Required. Full name of the level file added by your mod that you wish to load, omitting .pcc. Localized files will be loaded automatically and don't need their own entries. |
| **LoadIfPrefix**       | Array of string | Required. This is how the framework knows where to load your file. Each string can match an existing level name. If that level is loaded/visible, your added level will also be loaded. <br><br> You can match a partial or whole level name. For example, adding "BIOA_STA20" will load your level for the entire Presidium, while "BIOA_STA" will match the entire citadel. If you specify multiple level prefixes, your level will be loaded if any (not all) prefixes are loaded. |
| **ConditionalId**      | Integer         | Optional. If specified and greater than zero, the plot conditional of the given ID will be checked when your file is loaded. If false, your file will not be loaded or visible. Be careful, as this conditional becoming true can cause an unexpected blocking load. |
| **StateId**            | Integer         | Optional. If specified and greater than zero, the plot boolean of the given ID will be checked when your file is loaded. If false, your file will not be loaded or visible. Be careful, as this boolean becoming true can cause an unexpected blocking load. |
| **MatchGameStreaming** | Boolean         | Optional. This feature only matters when your LevelName is a level that is **already present** in the game's streaming system. If true, your file will adhere to the game streaming behavior, in addition to sideloader settings. If false, this level will only ever be visible based on the sideloader configuration, and not BioTriggerStreams. <br><br> You can use this flag to extend when a vanilla file is loaded into additional parts of the map. |

## Example Configuration
Here is an example .m3cd file adding two files to the Citadel Wards.

```ini
[BioGame.ini SFXGame.SideloaderFramework]
+Levels=(LevelName="BIOA_ElcorConsoleTest", LoadIfPrefix=("BIOA_STA60"))
+Levels=(Levelname="BIOA_ElcorShop", LoadIfPrefix=("BIOA_STA60_02b"), StateId=2508)
```

This configuration will load a level file called BIOA_ElcorConsoleTest.pcc whenever you are in the wards. Whenever Morlan's shop is loaded by the game, an additional file called BIOA_ElcorShop.pcc will also be loaded, but only if bool 2608 (Noveria_Done) is true. In this example, an Elcor shop could be additionally loaded to the Lower Markets, with some additional console command added for the entire wards.

## Requiring the Framework

To keep your mod's dependencies clear for users, we recommend that you state on your mod page that your mod depends on the LE1 Community Patch, and that you add a line to your moddesc.ini file that prevents your mod from being installed unless a recent version of the LE1 Community Patch is installed. Since the sideloader framework is bundled with the patch, this should ensure the dependency is always present.

Add the following line to the [ModInfo] section of your moddesc.ini file to require the patch. You must be targeting moddesc 8.0 or higher to use this feature.

`requireddlc = DLC_MOD_LE1CP[minversion=2.0]`

## Tips and Tricks

- You should use the Streaming Levels HUD ASI to see which levels are loading where, and to ensure your level is getting properly loaded at the right time. The framework handles loaded vs visible state of your level based on the specified LoadIfPrefix levels. If one is visible, your level will be visible. If none are visible but one is loaded, your file will be loaded etc.
- It is pretty easy to accidentally cause a "blocking load" through misconfiguration of this mod. This is where your level goes directly from unloaded to visible and a "Loading..." popup is briefly displayed on screen. **I recommend rigorous testing of your added level** and it's configuration to ensure this doesn't happen, especially when using the Conditional or State loading features.
- A LoadIfPrefix of "BIOA" or "" would load your added file at *all times*, however this does not ensure that your file loads first! Please look into adding a Startup file to your mod if you would like to add something globally available like that.

## Troubleshooting
- If LoadIfPrefix has no items empty or is missing, your level will not be loaded. If you instead mean to load your level at all times, provide an empty string, or "BIOA" as a prefix.