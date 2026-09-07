You can use both, keyboard and mouse to navigate between the different components in pacseek.

#### Components

pacseek contains 3 main components.

The left part consists of the search-bar (1) and the result-list (2).  
On the right, the package details of selected package in the result-list is displayed (3).

![image](https://user-images.githubusercontent.com/13588013/162568828-034a9128-0a05-4bf8-a493-918ed2e1d4d6.png)

#### Searching

When you start pacseek, the cursor resides in the search-bar.  
To search for a package, enter a search term and hit <kbd>Enter</kbd>.

The results of you search query will be displayed in the result-list.  
You can navigate to the list with either <kbd>Down</kbd> or <kbd>TAB</kbd>.

To navigate within the list and select another package, use the arrow keys <kbd>Up</kbd> and <kbd>Down</kbd>.  
When the very first record is selected and you press <kbd>Up</kbd>, the search-bar will be focused again.  
In case you are somewhere in the middle of the list and want to jump back to the search-bar, press <kbd>Ctrl</kbd> + <kbd>Up</kbd> or <kbd>TAB</kbd>.

To list all installed packages press <kbd>Ctrl</kbd> + <kbd>L</kbd> or use the parameter `-i` when starting pacseek.

#### Sorting

The result-list can be sorted by either clicking on a column header or by using keyboard.  
To change the order, simply sort again.

By default, the list is sorted by package name in ascending order.

Possible sort options:

|Key binding|Sorts by|
|-|-|
|<kbd>Shift</kbd> + <kbd>N</kbd>|package name|
|<kbd>Shift</kbd> + <kbd>S</kbd>|source/repository|
|<kbd>Shift</kbd> + <kbd>I</kbd>|installed state|
|<kbd>Shift</kbd> + <kbd>M</kbd>|last modified date|
|<kbd>Shift</kbd> + <kbd>P</kbd>|popularity|
|<kbd>Shift</kbd> + <kbd>V</kbd>|votes|

#### Installing / Removing a package

To install or remove a package, make sure that the result-list is focused.  
Navigate to the package and then press <kbd>ENTER</kbd>.  
This will execute the Install/Uninstall command and suspend pacseek until the execution finished.

#### Upgrading

To run the upgrade command, hit <kbd>Ctrl</kbd> + <kbd>U</kbd>.  
If you chose to use separate commands for the AUR, the AUR upgrade command is executed with <kbd>Ctrl</kbd> + <kbd>A</kbd>.

You can also generate a list with upgradable packages with <kbd>Ctrl</kbd> + <kbd>G</kbd> or flag `-u` when starting pacseek.  
This will download/sync to a temporary database (similar to `checkupdates` from `pacman-contrib`)  
and perform AUR lookups to display a list of upgradable packages.

#### Settings 

To open the settings form, press <kbd>Ctrl</kbd> + <kbd>S</kbd>.
It will open on the right side where the package details are shown.  
Navigate to the settings form with <kbd>TAB</kbd> or <kbd>Ctrl</kbd> + <kbd>Right</kbd>.  
You can navigate back to the previously selected component with <kbd>Ctrl</kbd> + <kbd>Left</kbd>.  

To navigate though the different options on the form, use either <kbd>TAB</kbd> or <kbd>Ctrl</kbd> + <kbd>Down</kbd>.  
Going upwards to the previous option can be done with <kbd>Ctrl</kbd> + <kbd>Up</kbd>.  
(You can also simply use <kbd>Down</kbd> and <kbd>Up</kbd> unless you end up on a drop-down, so it's recommended to use <kbd>Ctrl</kbd>...)

Checkbox and drop-down values can be changed with <kbd>Space</kbd> or <kbd>Enter</kbd>.

To save your changes, navigate to the "Apply & Save" button and press <kbd>Enter</kbd>.

The individual settings are explained in the [[Configuration]] section...

#### Resizing components

In some cases you might change the size / ratio between the result-list and the details components.  
For example if you have long package names in the result-list.

This can be done with <kbd>Shift</kbd> + <kbd>Left</kbd>/<kbd>Right</kbd>

![resize](https://github.com/moson-mo/pacseek/blob/main/assets/pacseek_resize.gif)


#### Command line options

The following options can be used with pacseek:

|Option|Description|
|-|-|
|-r|Limit searching to a comma separated list of repositories|
|-s|Search term|
|-a|ASCII mode|
|-m|Monochrome mode|
|-u|Show upgrades after startup|
|-i|show installed packages after startup|

The `-a`, (ASCII mode) option can be used if your terminal emulator does not support Unicode characters.

Examples:

Immediately start searching for `linux`, but only within the `core` repository  
* `$ pacseek -s linux -r core`

Search for `firefox` in `community` and `extra`
* `$ pacseek -s firefox -r community,extra`

Search for `firefox` in all available repositories
* `$ pacseek -s firefox`
* `$ pacseek firefox` (old way of searching still works, but might be removed at some point)

Don't start a search, but limit all results in this session to `core` and `extra`
* `$ pacseek -r core,extra`
