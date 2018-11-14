If you have problems or find bugs in Jtag feel free to [open an issue](https://github.com/nittka/Jtag/issues/new).
If something is not working (anymore), check the following.

# General check whether Jtag is working
* Open the Jtag perspective (see [workspace setup](Workspace-setup#get-to-know-the-relevant-views)), possibly reset the already open perspective.
* Check that automatic build is enabled (menu `Project`, `Build Automatically` is checked).

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/tips/build.jpg|title=automatic build]]

* Clean the Jtag project (menu `Project`->`Clean...`, chose the Jtag project).
* Open a Jtag file.
  * If you are asked if you want the Xtext nature to be added, choose `Yes`
  * syntax coloring must work
  * code completion at the very beginning of the file must propose something

If this is not the case, open the context menu for the Jtag file (right-click in the navigator), choose `Open With` and make sure to use the Jtag Editor.

# Search seems not to work

You can check whether a search is started by closing the Search view and executing a search.
Only if the Search view is opened, a search is started at all.

* Make sure the search file does not contain any errors.
* Check that the `Jtag Search` entry in the context menu is enabled.
* Create a dummy search file (using the New Jtag search file wizard from the Navigator context menu).
The file created is syntactically valid and contains a quickfix search which is executable.

If you execute the last search in a search file and the cursor is located at the very end of the search (which is also the file end), an error message is shown that there might be syntax errors (although there are none).
Simply add an empty line at the end of the file or move the cursor *into* the search.

If you expect a browser to open, showing the search result images, make sure the corresponding flag is set on the [Jtag preference page](Preference-page#root-page).

# Error log

Technical errors are not presented in the Problems view, but in the error log.
Open the menu `Window`->`Show View`, choose `Other` which opens the `Show View` Dialog.
You find the `Error log` in the `General` folder.

Alternatively, enter `Log` in the `Quick Access` search field.
Check the log entries for messages written around the time the problem occured (something did not work as expected).

Usually, it should be OK to delete the log, restart eclipse, try again what you tried to do and then check whether there are any messages.