# A menu for SVN actions

![custom SVN menu](https://github.com/Altium-Designer-addons/scripts-libraries/raw/master/UI%20customizations/Menu_SVN/Menu_SVN_AD19.png)


## Contexts

All menus in Altium Designer are "contextual", i.e. depend on the file being edited. The proposed menu and shortcuts are only available in the following contexts:

|File type (example)|Context|
|:---|:---|
|.SchDoc|Schematics editor|
|.PcbDoc|PCB editor|
|.MbsDoc|Multi-board schematics editor|
|.MbaDoc|Multi-board assembly editor|
|.BomDoc|BOM editor|
|.SchLib|Symbol library editor|
|.PcbLib|Footprint library editor|
|.PvLib |Pads & Vias library editor|
|.PCBDwf|Draftsman editor|
|.OutJob|Output job manager|


## Actions

Below is the list of available actions and associated shortcuts present in the menu.\
Each function can work **only if** you have the **focus** on a document. A menu items is greyed out if the function cannot apply on the current file.

|Action|Keyboard shortcut|Special instructions|
|:---|:---|:---|
|Lock|CTRL + ALT + K|
|Unlock|CTRL + ALT + N|
|Refresh|CTRL + ALT + F|
|TSVN Commit folder (2)|CTRL + ALT + PgUp|Needs TortoiseSVN installed + [this script](https://github.com/Altium-Designer-addons/scripts-libraries/tree/master/Scripts%20-%20Misc/TortoiseSVN), see the prerequisites below|
|TSVN Update folder (2)|CTRL + ALT + PgDn|Needs TortoiseSVN installed + [this script](https://github.com/Altium-Designer-addons/scripts-libraries/tree/master/Scripts%20-%20Misc/TortoiseSVN), see the prerequisites below|
|Commit whole project (1)|CTRL + ALT + M|
|Update whole project (1)|CTRL + ALT + U|
|Revert local modifications|CTRL + ALT + V|Needs [this script](https://github.com/Altium-Designer-addons/scripts-libraries/tree/master/Scripts%20-%20Misc/BetterRevertVCS), see the prerequisites below|
|Add to version control|CTRL + ALT + I|"Insert"|
|Remove from version control|CTRL + ALT + D|"Delete"

**Warning 1**: The functions « Commit whole project » and « Update whole project » are built-in features of Altium Designer and apply to the currently active project. If the currently open document is not inside a project, the functions cannot be used.  
**Warning 2**: The functions « TSVN Commit folder » and « TSVN Update folder » are add-ons and apply to the whole content of the directory containing the current file or project. If the current file has never been saved on the disk, the functions cannot be used.


## Create the menu

### Prerequisites

Before the creation of the menu you need to follow those instructions:
1. Create a folder named exactly "AltiumDesigner_AddOns" on your root drive C:\
1. Create two other folders into "C:\AltiumDesigner_AddOns\": "MenuIcons" and "Scripts"
1. Download the content of https://github.com/Altium-Designer-addons/scripts-libraries/tree/master/UI%20customizations/Menu_SVN/Icons and put it into the directory "C:\AltiumDesigner_AddOns\MenuIcons\Menu_SVN"
1. Download the content of https://github.com/Altium-Designer-addons/scripts-libraries/tree/master/Scripts%20-%20Misc/BetterRevertVCS and put it into the directory "C:\AltiumDesigner_AddOns\Scripts\BetterRevertVCS"
1. Download the content of https://github.com/Altium-Designer-addons/scripts-libraries/tree/master/Scripts%20-%20Misc/TortoiseSVN and put it into the directory "C:\AltiumDesigner_AddOns\Scripts\TortoiseSVN"
1. Install [TortoiseSVN](https://tortoisesvn.net) (free and open source) to get the full potential of the TortoiseSVN script and menu

You should now have the following folder structure:  
> C:\AltiumDesigner_AddOns\

>> MenuIcons
>>> Menu_SVN
>>>> [icon files]

>> Scripts
>>> BetterRevertVCS
>>>> [script files]

>>> TortoiseSVN
>>>> [script files]

### Import the menu
Now that everything is ready:
1. Load the [pre-made preferences file](https://github.com/Altium-Designer-addons/scripts-libraries/raw/master/UI%20customizations/Menu_SVN/Menu_SVN.DXPPrf) into the Altium Designer preferences.
1. Deselect all options but "System > Customizations" like in the screen capture below and click OK.
1. Restart Altium Designer.

![how to import a custom menu](https://github.com/Altium-Designer-addons/scripts-libraries/raw/master/UI%20customizations/Menu_SVN/Load_Custom_Menus_Altium.png)


## Appendix: Manual creation of your own menu

Instead of importing a configuration file, you can manually edit the `DXP.RCS` file which describes the menu structure and actions.\
[Read the full instructions](https://github.com/Altium-Designer-addons/scripts-libraries/blob/master/UI%20customizations/Menu_SVN/README.md)

Or you can do it the hard way by re-creating the menu yourself. Use "DXP > Customize" or right-click on any menu item and choose "Customize".

Do not forget that you probably need to create the same menu many times if you want it to be accessible in several contexts (e.g. Schematic editor, PCB editor, SCH library editor, etc.). If you do not have specific needs you are encouraged to import the preference file.