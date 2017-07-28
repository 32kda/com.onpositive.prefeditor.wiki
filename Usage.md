To open the view, choose _Window > Show View > Other_, from the list select category _Preferences_ and view _Preferences_

The main part of this view is a table containing preferences stored in selected folder, which has two columns, Key and Value. Double click some item in "Value" column to edit it. Key changing is not supported, you need to remove old and create new one

## Important!
There's no working copy/dirty state used. Your changes are immediately saved to preference file. 

The main purpose of this plugin is debugging Eclipse plugins you create. While changing preferences for someone else's plugins, please be sure you know what you do - preferences are inner stuff for plugins, and their values are usually assumed to be correct, with no additional checks being done for preference values.

This editor is provided "AS IS", with absolutely no warranty. Author is not responsible for any software problems, data loss etc. caused by it's usage.

## Toolbar actions

Use "Open Preferences" action to open some folder with preferences. Dialog would be opened, in which you can coose some previously selected location using combo or choose new location using links:

1. From folder - choose folder containing ***.prefs** files inside
2. From workspace prefs - choose workspace folder to edit it's workspace-level prefs. Subfolder would be chosen automatically
3. From installation - choose existing Eclipse/RCP app installation to edit it's config level preferences
4. From launch config - choose Eclipse launch configuration and edit it config preferences from debug config area

For all options except 1 view will try to locate preference folder for chosen workspace/installation/launch cfg and would remember it's location.

You can use dropdown for this action to choose one of the previously selected folders

Use "Reload" action to reload preference values from current folder

Use "Toggle hierarchical/flat view" to view preference entries either as a tree with bundle id's being first level nodes or as flat list with items like "bundle.id/key=value"

Use "Add" (plus button) to add new preference. You need to specify parent node/bundle for it (required), it's key (required) and it's value. If preference file for parent bundle does not exist, it would be created

Use "Remove preference" (red cross button) to remove either preference key-value pair or whole node/bundle preference file. Removing file needs approval.

Use "Copy" action to copy node/bundle id or preference key to clipboard