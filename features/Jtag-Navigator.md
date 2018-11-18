The Jtag navigator provides an overview over the project, folders and their contents.
It is the entry point for opening files for editing (double-click/Return), creating new files ([wizards](#new-file-wizards)) etc.
If a single image is selected, a preview is shown in the [Jtag Image View](Jtag-Image-View).

Changes made outside Eclipse, e.g. adding images to a folder, may not be immediately visible.
You can force the project contents to be updated by selecting the project an pressing `F5`.
Alternatively, open the context menu for the project by right-clicking and select `Refresh`.

# Customizing Content

There are two important possibilities for controlling the content of the view — filters and sorting.
The view menu (triangle pointing down in the upper right corner) contains the entry `Customize View ...`.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/navigator_menu.jpg|title=Jtag navigator menu]]

In the `Filters` tab, you can toggle `non jtag files`.
When this option is activated, only files with the jtag-extension will be shown.
This may help you to identify folders which do not have a description yet.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/navigator_filter.JPG|title=Jtag navigator filters]]


In the `Content` tab you can toggle `Sort: jtag files first`.
When this option is activated, the folder content is sorted as follows: subfolders first, then Jtag files, then the rest.
Sorting within the categories is by name.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/navigator_content.JPG|title=Jtag navigator sorting]]

You can use the default features of closing projects and hiding closed projects or working sets if you want to focus on the Jtag-project.

# New File Wizards

When a single folder is selected, the `New` entry in the context menu will contain shortcuts for creating a Jtag and a Jtag search file.
The `New jtag file` wizard is useful because it creates initial description entries for all images within the folder (including the date a picture was taken if that information is available).

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/newFileWizard.jpg|title=new file wizard]]

# Show on Map

On an arbitrary selection in the navigator, you can invoke the `Show on map` command from the context menu.
It will check all selected images and images within selected folders for GPS information and open a browser showing an OpenStreetMap map with markers where the pictures were taken.
An internet connection is required for this feature, as well as enabled JavaScript.
# File Operations

By default, file operations on non-jtag files are restricted.
Trying to move or delete a folder or an image file will fail with an error message.
This feature prevents accidentally dragging files or folders to another location — Jtag is primarily intended for describing the files, not for file management.
Creating, moving and deleting jtag-files is not restricted.

You can turn off this safety feature on the [Jtag preference page](Preference-page#root-page).
If you execute file management operations outside Eclipse, be sure to refresh the project afterwards (`F5` on the project, or project context menu `Refresh`).
You can also execute all operations in the standard Eclipse navigator (menu `Window`->`Show View`, select `Navigator`).

# Decorators

File and folder icons in the Navigator view are decorated with problem markers in the bottom left corner if errors exist.
In addition, Jtag adds a warning marker in the top right corner for folders that contain no Jtag file.
This is done for projects recognized as Jtag projects (projects containing a Jtag file in the project root folder).
You can disable these decorations in Eclipse's default label decorations preference page — `Window`->`Preferences` under `General`->`Appearance`->`Label Decorations`.
The list of decorations contains a toggle for `Jtag file missing`.