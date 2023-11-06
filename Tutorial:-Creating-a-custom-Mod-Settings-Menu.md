The Mod Settings Menu is a new feature included in the LE1 Community Patch that allows you to customize some aspects of the game at runtime based on user preference. It is designed to match the functionality found in the mod menu in the LE3 Community Patch. The mod settings menu allows you to update plot bools and integers at any time within the game, which allows you to alter almost anything in game through custom sequences or dialogue checks. Just like the LE3 version, it is designed to be extensible by other mod authors to allow you to customize your own mod's behavior. If you have worked with the mod menu for LE3 before, you will find the functionality very similar, just with a different method of setting up your menu. 

A set of template mod menu files can be found as an optional download in the LE1 Community Patch.

### Prerequisites

You should be familiar with the following concepts at a basic level before starting to work on a custom mod menu.

- Adding new strings to the game via a TLK table
- Plot management, specifically working with booleans and conditionals (see [[Introduction to Plot Management](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Introduction-to-Plot-Management)](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Introduction-to-Plot-Management) tutorial)
- The very basics of creating a custom UnrealScript class. You do not need to write any actual UnrealScript to make a mod menu
- Coalesced editing in LE1 through the [[M3CD coalesced delta](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md)](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md) feature
- Sequence editing, to allow your settings to affect the game

### Adding Submenus

Each mod using the mod menu will have it's own top level submenu. For some mods, like the LE1 Community Patch, this is all you will need. More complicated mods may require additional submenus nested within your mod's menu to better organize the settings. An extreme example would be Project Variety for LE3, which uses a large number of submenus to customize character appearances in nearly every scene of the game. **Plan your submenu structure before you start creating menus.** 

You need to create a package file in your mod that contains all of your submenus. This should not be a level file. I would recommend this file being dedicated to your menu settings. For this example, this file is called `TemplateMod_ModSettingsSubmenus.pcc` and lives in my CookedPCConsole folder in my mod's DLC folder. 

#### 1. Create a New Class 

Each submenu will be it's own class, a subclass of the `ModSettingsSubmenu` class that is shipped with LE1CP. Clone over the `ModSettingsSubmenu_Template` class from the template mod into your submenu PCC using the Clone all References option. Extra data getting pulled over is expected, this can be safely ignored.

The submenu class name must be globally unique. The easiest way to rename it is by renaming the class in script editor and clicking 'Compile'. Alternatively you can rename both the class and it's defaults object in the Metadata tab. You should name the class something to do with your mod, or which submenu it will be. 

![set up new class](https://github.com/henbagle/LE1CommunityPatch/assets/8151477/78007d00-7d8f-4810-9783-c825f59f375e)

A new file with custom submenu set up. The exports nested under export 1 are what get cloned over, exports 77 and 78 are the custom submenu for this mod.

#### 2. Install the Top Level Submenu in Coalesced

Your new submenu class now must be installed into the settings menu framework to show up in the "top level" of submenus. You may skip this step if your submenu will be accessed from within another menu you are working on.

This step happens entirely within a text editor, using the new [[M3CD Coalesced Delta feature](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md)](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md) of the ME3Tweaks Mod Manager. Please read the tutorial on that feature for more details of how to set it up.

Add the following section to your .M3CD file to install your submenu into the top level settings menu:

```
[BioUI.ini ModSettings_Submenus_LE1CP.ModSettingsSubmenu_Root]
+menuItems=(srCenterText=200050, srDescriptionTitleText=200050, srDescriptionText=200052, Images=("GUI_MOD_LE1CPMenuImages.Images_LE1CP"), SubmenuClassName="TemplateMod_ModSettingsSubmenus.ModSettingsSubmenu_Template")
```

The menu item options need to be configured for your mod. The important one is SubmenuClassName.

**SubmenuClassName**: This should be the fully instanced path name of the class you just created, including PCC filename. This can be found in the metadata tab (Instanced Full Path), but you will need to append the full package file name, without file extension, to the start of this. 

For example, if your class was called "Submenu4" nested inside a package export called "MySubmenus" in the file "CoolModMenu.pcc", the path would be `CoolModMenu.MySubmenus.Submenu4`

**srCenterText:** The TLK string ID for the name of this submenu

**srDescriptionTitleText:** The TLK string ID for the header at the top of the description section for this submenu

**srDescriptionText:** The TLK string ID for the description that will show up when you select this submenu

I will not cover how TLK works in this tutorial, but these should be unique strings found within your mod's TLK table.

**Images:** A list of instanced full paths (including package name) for images that will show up when selecting this submenu. See the below section on Images.

#### 3. Configure your Submenu

Your submenu can be configured in one of two ways. The both methods work the exact same, but the method you use to edit it is up to you.

1. You can directly modify the DefaultProperties object for your class. This method provides type safety and syntax highlighting, but it can be harder to work with outside of LEX. Once configured, you can also make any edits using the properties tab in the Package Editor.
2. You can edit your custom class using Coalesced changes from your M3CD file. No syntax highlighting, but can be easier to copy and paste from outside of LEX. If you are used to working on Coalesced in LE2/3 you will be most familiar with this option.

This guide will use the Script Editor tab/properties to edit, as it provides syntax highlighting, but the data struct format would be the same for coalesced. An example of coalesced format will be shown at the end.