# Help

If you have suggestions to fix or improve the plugin, feel free to [submit an issue here](https://github.com/eq2reapp/ActCurseTracker/issues/new).

## Configure healers

In ACT, open the `Plugins` tab, and then the `Curse Tracker` tab. Here you'll find some options to manage the popup window, as well an area to setup and manage healers you want to track.

By default, new healers will be added to the list whenever ACT detects a curse cured on a player. You can turn this off with the `Add healers from detected cures` checkbox. You can also add them with the following section:

![image](https://github.com/user-attachments/assets/bac64c75-6657-46d4-bc55-7721fd6a28f6)

- If you don't specify a group, `Default` will be assumed. Groups can be used to activate/deactivate a number of healers at the same time (see below).
- Most healers have a recast of 60 seconds, but Templars (at the time of writing) are 50
- Click the colour panel to change the colour of the recast bar for that healer in the pop-up window
- Making a healer `Active` (the default for new healers) will show them in the pop-up window. If you have a rotating cast of healers in your raid (or raid with multiple teams), this will help keep the pop-up window tidy. There are a some additional ways to manage the set of active healers, which will be explained below.
- The `Pin to top` option allows that healer to always appear at the top of the pop-up window list

Once you add a healer, they will be added to the grid underneath. At any time, you can select a healer in the grid, and edit their options (or remove them). Clicking on a column header will sort the grid.

If you right-click on a healer you will have the option to quickly remove or deactivate that healer, or you can activate or deactivate multiple healers simultaneously:

![image](https://github.com/user-attachments/assets/eee64479-906e-4d6a-b81a-7fed9bbab869)

When you deactivate a healer, they remain configured in your list but they will not show a cooldown timer in the pop-up window.

If you enable the `Activate healers from /whoraid` option, then any healers you have configured will be automatically activated or deactivated when you type `whoraid` in-game. This can be handy for updating the list whenever the raid composition is changed up.

## Pop-up window

You can open the pop-up window by clicking `Show Tracker Window` on the plugin options tab, or by clicking the `Show Curses` button in the top-right corner of the ACT window.

If you click on a healer in the pop-up window, the main ACT window will open to the plugin options tab, and automatically select the healer in the grid. You can use this feature to quickly edit that healer. You can also click the `Options` button to return to the plugin options tab.

Clicking the `Cures` button will show a tiny list of recent curse cures, including the healer and the victim. You can resize the window to see the details more easily.

Clicking the `Clear` button will reset any timers currently counting-down, and clear the list of cures.
