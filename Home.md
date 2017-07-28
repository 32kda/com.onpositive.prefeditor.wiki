# Preference Editor

Eclipse Preference Editor would be useful for developers debugging Eclipse/RCP applications - it allows to view/edit preferences from the workspace, configuration area, debugged configuration area or some arbitrary folder.
### "Offline" editing
Editing can be done "offline", prior to launching particular IDE or workspace, changes are saved to corresponding files immediately. 
### "Online" editing
For now, no fully "online" changes possible - preferences are saved to files, which is also possible when IDE using these preferences is launched, but you can't be sure, when changed values would be picked and whether they wouldn't be rewrittten.

Introducing ability to edit preferences of currently running platform is in neareast plans

## Important!

The main purpose of this plugin is debugging Eclipse plugins you create. While changing preferences for someone else's plugins, please be sure you know what you do - preferences are inner stuff for plugins, and their values are usually assumed to be correct. 

This editor is provided "AS IS", with absolutely no warranty. Author is not responsible for any software problems, data loss etc. caused by it's usage.

## Installation
Drag "Install" button from Eclipse Marketplace into your IDE. URL: https://marketplace.eclipse.org/content/preference-editor

OR

Go to your Eclipse/Eclipse-based IDE, open _Help_-> _Install new Software..._ Paste the following URL into "Work with:" text field: https://32kda.github.io/com.onpositive.prefeditor/

## Usage
To open the view, choose _Window > Show View > Other_, from the list select category _Preferences_ and view _Preferences_

Please refer [Usage](https://github.com/32kda/com.onpositive.prefeditor/wiki/Usage) page for more details

## License
All the code is licensed under [Eclipse Public License - v 1.0](https://www.eclipse.org/legal/epl-v10.html)

## To Be Done
* Support editing preferences for currently running platform
* Introduce filtering