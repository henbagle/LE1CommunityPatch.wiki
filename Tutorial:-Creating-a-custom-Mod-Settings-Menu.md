#### This tutorial is still WIP and is not finished! 

The Mod Settings Menu is a new feature included in the LE1 Community Patch that allows you to customize some aspects of the game at runtime based on user preference. It is designed to match the functionality found in the mod menu in the LE3 Community Patch. The mod settings menu allows you to update plot bools and integers at any time within the game, which allows you to alter almost anything in game through custom sequences or dialogue checks. Just like the LE3 version, it is designed to be extensible by other mod authors to allow you to customize your own mod's behavior. If you have worked with the mod menu for LE3 before, you will find the functionality very similar, just with a different method of setting up your menu. 

A set of template mod menu files can be found as an optional download in the LE1 Community Patch. (This file is not available yet as of this writing)

### Prerequisites

You should be familiar with the following concepts at a basic level before starting to work on a custom mod menu.

- Adding new strings to the game via a TLK table
- Plot management, specifically working with booleans and conditionals (see [[Introduction to Plot Management](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Introduction-to-Plot-Management)](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Introduction-to-Plot-Management) tutorial)
- The very basics of creating a custom UnrealScript class. You do not need to write any actual UnrealScript to make a mod menu
- Coalesced editing in LE1 through the [[M3CD coalesced delta](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md)](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md) feature
- Sequence editing, to allow your settings to affect the game

> [!NOTE]
>
> **A note on strings**
>
> Nearly all fields in the menu framework that display user-facing text, such as titles, descriptions, button text, etc, can be set as a TLK string reference, or by writing strings directly in the coalesced file (or default properties block). For example, in the submenu class, `srTitle` sets the string reference for the title of a submenu, an example value would be 200050, which references a string in the TLK table. The field `sTitle` is also available, an example value would be the string "My Submenu". This would let you set the title by editing the string in your coalesced instead of the TLK table.
>
> This tutorial will use `sTitle` and equivalents as it makes for a better example.
>
> We recommend all user-facing strings be stored in the TLK table and referenced via the "sr" variant of the fields. This allows your mod to be localized to other languages in the future. The direct string fields can however be very useful when developing your mod to keep track of what is what. If your mod will never be localized into another language it may be easier to use the "s" variant of the fields.
>
> If both an "sr" and an "s" value are provided to the same element, the string written in coalesced will override and be shown. 

### Adding Submenus

Each mod using the mod menu will have it's own top level submenu. For some mods, like the LE1 Community Patch, this is all you will need. More complicated mods may require additional submenus nested within your mod's menu to better organize the settings. An extreme example would be Project Variety for LE3, which uses a large number of submenus to customize character appearances in nearly every scene of the game. **Plan your submenu structure before you start creating menus.** 

You need to create a package file in your mod that contains all of your submenus. This should not be a level file. I would recommend this file being dedicated to your menu settings. For this example, this file is called `TemplateMod_ModSettingsSubmenus.pcc` and lives in my CookedPCConsole folder in my mod's DLC folder. 

### 1. Create a New Class 

Each submenu will be it's own class, a subclass of the `ModSettingsSubmenu` class that is shipped with LE1CP. Clone over the `ModSettingsSubmenu_Template` class from the template mod into your submenu PCC using the Clone all References option. Extra data getting pulled over is expected, this can be safely ignored.

The submenu class name must be globally unique. The easiest way to rename it is by renaming the class in script editor and clicking 'Compile'. Alternatively you can rename both the class and it's defaults object in the Metadata tab. You should name the class something to do with your mod, or which submenu it will be. 

![set up new class](https://github.com/henbagle/LE1CommunityPatch/assets/8151477/dfc2e753-2099-4c69-af3e-a3183b5f53fb)

A new file with custom submenu set up. The exports nested under export 1 are what get cloned over, exports 77 and 78 are the custom submenu for this mod.

### 2. Install the Top Level Submenu in Coalesced

Your new submenu class now must be installed into the settings menu framework to show up in the "top level" of submenus. You may skip this step if your submenu will be accessed from within another menu you are working on.

This step happens entirely within a text editor, using the new [[M3CD Coalesced Delta feature](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md)](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/configdelta.md) of the ME3Tweaks Mod Manager. Please read the tutorial on that feature for more details of how to set it up.

Add the following section to your .M3CD file to install your submenu into the top level settings menu:

```
[BioUI.ini ModSettings_Submenus_LE1CP.ModSettingsSubmenu_Root]
+menuItems=(srCenterText=78888723, srDescriptionTitleText=78888724, srDescriptionText=78888725, Images=("GUI_MOD_TemplateMod.Images_Example"), SubmenuClassName="TemplateMod_ModSettingsSubmenus.ModSettingsSubmenu_Template")
```

The menu item options need to be configured for your mod. The important one is SubmenuClassName.

**SubmenuClassName**: This should be the fully instanced path name of the class you just created, including PCC filename. This can be found in the metadata tab (Instanced Full Path), but you will need to append the full package file name, without file extension, to the start of this. 

For example, if your class was called "Submenu4" nested inside a package export called "MySubmenus" in the file "CoolModMenu.pcc", the path would be `CoolModMenu.MySubmenus.Submenu4`

**srCenterText:** The TLK string ID for the name of this submenu

**srDescriptionTitleText:** The TLK string ID for the header at the top of the description section for this submenu

**srDescriptionText:** The TLK string ID for the description that will show up when you select this submenu

**Images:** A list of instanced full paths (including package name) for images that will show up when selecting this submenu. See the below section on Images.

Other fields are available to add to this menu item if needed, see the full documentation on the menu item format below. These fields will only apply to the top level menu item for your mod - the entry point. All other settings will be configured on your own menu class that was created in the previous step.

Once this coalesced file is configured properly, you should now be able to apply your mod in the mod manager and see your menu installed, like the following image. This image uses the example stringrefs and images that are shipped in the template mod. Editing the stringref of the matching field in the coalesced will update the text as shown.

![installed top level menu](https://github.com/henbagle/LE1CommunityPatch/assets/8151477/10ea0849-656a-4759-83a5-ce2a7bc189d4)

### 3. Configure your Submenu

Your submenu can be configured in one of two ways. Both methods work the exact same, but the method you use to edit it is up to you.

1. You can directly modify the DefaultProperties object for your class. This method provides type safety and syntax highlighting, but it can be harder to work with outside of LEX. Once configured, you can also make any edits using the properties tab in the Package Editor.
2. You can edit your custom class using Coalesced changes from your M3CD file. No syntax highlighting, but can be easier to copy and paste from outside of LEX. If you are used to working on Coalesced in LE2/3 you will be most familiar with this option.

This guide will use the Script Editor tab/properties to edit, as it provides syntax highlighting, but the data struct format would be the same for coalesced. An example of coalesced format will be shown at the end.

#### Configuring the Menu

Your menu class itself has several fields that need to be set. Primarily, this is the Title and Subtitle fields that are shown at the top of the menu. The following fields are available for configuration on the ModSettingsSubmenu class:

**ModSettingsSubmenu:**

| Field Name        | Data Type                   | Description                                                  |
| ----------------- | --------------------------- | ------------------------------------------------------------ |
| srTitle           | TLK stringref               | The title that will be displayed at the top of the menu      |
| sTitle            | string                      | Same as above                                                |
| srSubtitle        | TLK stringref               | The subtitle that will be displayed at the top of the menu   |
| sSubtitle         | string                      | Same as above                                                |
| defaultActionText | TLK stringref               | The default action text that will be displayed on menu items that provide no action text. |
| menuItems         | Array of ModSettingItemData | An array of all menu items that are in this menu             |

#### Configuring the Settings

The menuItems array will be populated with the settings for your mod, in the ModSettingItemData class format. The format for an item is listed below. You will likely not need every field for most menu items, no field is required.

**ModSettingItemData:**

| Field Name                    | Data Type                            | Description                                                  |
| ----------------------------- | ------------------------------------ | ------------------------------------------------------------ |
| srActionText                  | TLK stringref                        | The text of the action button that the user can press to apply this item |
| sActionText                   | string                               | Same as above                                                |
| srLeftText                    | TLK stringref                        | Left justified text of this item's menu entry                |
| sLeftText                     | string                               | Same as above                                                |
| srCenterText                  | TLK stringref                        | Center justified text of this item's menu entry              |
| sCenterText                   | string                               | Same as above                                                |
| srRightText                   | TLK stringref                        | Right justified text of this item's menu entry               |
| sRightText                    | string                               | Same as above                                                |
| srDescriptionTitleText        | TLK stringref                        | Text shown at the top of the description box for this item as a header |
| sDescriptionTitleText         | string                               | Same as above                                                |
| srDescriptionText             | TLK stringref                        | Text shown in the description box for this item              |
| sDescriptionText              | string                               | Same as above                                                |
| ApplySettingInts              | Array of PlotIntSetting              | An array of plot integer values that will be set upon the user applying this setting. See the "Working with Plot Ints" section below for more details |
| ApplySettingBools             | Array of int                         | An array of plot bool ids that will be set upon this setting. A positive int will set that bool to true. A negative int will set that bool to false. |
| DisplayConditional            | int                                  | An ID of a plot conditional that will be used to determine if this menu item should be visible. True conditional means visible, false means not visible. A negative ID will flip that behavior. |
| DisplayBool                   | int                                  | An ID of a plot conditional that will be used to determine if this menu item should be visible. True means visible, false means not visible. A negative ID would flip the bool to mean the inverse, false being visible. |
| DisplayInt                    | PlotIntSetting                       | Plot integer value that will be used to determine if this menu item should be visible. See "Working with Plot Ints" |
| EnableConditional             | int                                  | An ID of plot conditional that will be used to determine if this menu item should be greyed out or not. False is greyed out, true is enabled and usable. As above, negative ID flips the behavior. |
| EnableBool                    | int                                  | An ID of plot bool that will be used to determine if this menu item should be greyed out or not. False is greyed out, true is enabled and usable. As above, negative ID flips the behavior. |
| EnableInt                     | PlotIntSetting                       | Plot integer value that will be used to determine if this menu item should be greyed out. See "Working with Plot Ints" |
| Images                        | Array of strings                     | A list of full instanced paths to images that will be displayed and can be cycled through when this setting is selected. Images need to be in SWF format. See "Working with Images" below |
| SubMenuClassName              | string                               | The class name as a string of a submenu to be opened when this menu item is activated |
| SubmenuClass                  | Class, subtype of ModSettingsSubmenu | The class of a submenu to be opened when this menu item is activated |
| inlineSubmenu                 | bool                                 | ???                                                          |
| disabled                      | bool                                 | A direct boolean value to override whether this menu item should be greyed or not. True means greyed out. |
| hidden                        | bool                                 | A direct boolean value to override whether this menu item should be hidden or not. True means hidden. |
| displayRequiredPackageExports | Array of strings                     | A list of fully instanced paths to determine if this menu item should be shown. If all the listed paths are loaded in game, the menu item will be visible. |
| comment                       | string                               | An unused field that you can use to write a comment for this menu item. Comment will not be user visible. |

This is how each of the text fields will show up in the mod menu:

<img width="962" alt="what the fields look like" src="https://github.com/henbagle/LE1CommunityPatch/assets/8151477/28f16df8-eca7-4d3d-9c5f-91cedd5cb539">


Settings, and other actions that can take place, are represented as menu items within a submenu. The various plot variable settings, primarily the three Disable fields and the three ApplySetting fields, are used to set and react to setting status. Each state of a setting will need to be represented as it's own menu item. Menu items can also be set to open additional submenus, which can help you further organize your settings.

##### A simple boolean setting

A common setting that we will use as a basic example is a boolean mod setting that can either be on or off. The plot bool id that we want to set the state of is bool id 2079. For this setting, we will have two menu items. 

One is the "off" state. When we press the button on this state, we want bool id 2079 to be set to true, as the user will "enable" it.

```{
                 {
                  sLeftText = "Example Setting", 
                  sRightText = "DISABLED", 
                  sActionText = "Enable", 
                  sDescriptionTitleText = "Description Title", 
                  sDescriptionText = "Change Me!", 
                  Images = ("GUI_MOD_Template.Images_Example"), 
                  ApplySettingBools = (2079), 
                  DisplayBool = -2079
                 },
```

The other is the "on" state, which will set the same plot variable to false when the button is pressed.

```
                 {
                  sLeftText = "Example Setting", 
                  sRightText = "ENABLED", 
                  sActionText = "Disable", 
                  sDescriptionTitleText = "Description Title", 
                  sDescriptionText = "Change Me! This setting is enabled.", 
                  Images = ("GUI_MOD_Template.Images_Example"), 
                  ApplySettingBools = (-2079), 
                  DisplayBool = 2079
                 }
```

These two menu items typically would have similar text strings and images. By setting the DisplayBools to be the inverses of each other (the first is displayed when 2079 is false, the other when it is true), it will appear to the user to be one setting that has two states. Toggling the states will change the plot variable in the user's savegame.

This will result in a setting that looks more or less like the following and toggles the state of bool 2079:

<img width="962" alt="example boolean setting" src="https://github.com/henbagle/LE1CommunityPatch/assets/8151477/bf6f76ce-2b3f-4ae9-a89e-2ef97f86aef0">


Conditionals can be used to enable more advanced behavior. For example, you could configure a setting to be greyed out when playing as FemShep to create a setting that modifies BroShep's mesh.

#### Other Techniques

##### Working with Plot Ints

Working with plot ints is the same as conditionals or booleans, but instead of just specifying the ID of the plot variable, you also need to specify the value you are looking for or want to set. Wherever a plot int will be referenced, the PlotIntSetting struct will be used.

**PlotIntSetting:**

| Field Name | Data Type | Description            |
| ---------- | --------- | ---------------------- |
| Id         | int       | Plot Int id            |
| Value      | int       | Desired plot int value |

For DisplayInt and EnableInt, the menu item will only be shown if the plot id matches the given value.

For ApplySettingInts, the menu item will set the given plot int to the given value.

<img width="296" alt="ints" src="https://github.com/henbagle/LE1CommunityPatch/assets/8151477/3302d728-e3f8-47bc-871a-cc30789d4184">


##### Working with Images

Todo

##### Working with the ConfigDelta file

Modders coming from LE2 and LE3 may find it easier to configure the mod settings menu through the .m3cd coalesced delta file, instead of default properties. The exact same data structures are used in either case. Below is a snippet from an .m3cd file that is used to configure a submenu with the exact same boolean example as was used above. All field work the exact same.

```todo```

### 4. Affect the game with your settings

Since our setting states are simple plot variables, you can reference them anywhere the game interacts with the plot system. Typically, that is either going to be in level sequencing or conditionals. But you could in theory tie your settings into the quest system, dialogues, planet visibility, etc. We will not be going in depth on how these systems work as it's out of the scope of this tutorial.

To make "instant reloading" of settings work nicely in level files, the mod menu fires the remote event `re_settings` whenever it is closed. If your sequencing is programmed properly, this allows you to instantly see the result of, for example, a material swap that is applied by your setting, without reloading the game.

<img width="653" alt="sequencing" src="https://github.com/henbagle/LE1CommunityPatch/assets/8151477/b375a80b-d2c9-42d0-8614-f6818e74d42d">
