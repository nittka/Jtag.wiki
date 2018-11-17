# Navigation

## Open Declaration (F3)

With `F3` (or the corresponding entry in the context menu) you can navigate to the declaration of a referenced element.
For Jtag, these references are category types, categories and named searches.
So if the cursor is located on a category (type) name in a Jtag (or search) file and you press `F3`, the definition file is opened at the position where this element is defined.

When referencing a named search (`reuse aSearch`) pressing `F3` on the name will navigate to where the search is defined.

When located on a file name in the Jtag file, `F3` causes the corresponding file entry to be opened.
Depending on the current configuration, the internal or external editor is opened.
I recommend defining your favourite editor for the file extensions of the images you describe.
To do so, you can select a file in the [Jtag Navigator](Jtag-Navigator), open the context menu and select `Open With` and then `Other`.
This opens a dialog for selecting an internal or external editor.
At the bottom, you can select a checkbox telling Eclipse to use this editor for all files with this file extension.

## Find References (Shift-ctrl-g)

With `Shift-ctrl-g` (or the corresponding entry in the context menu) you can find out where a particular element is referenced.
You will get results for category types and categories in the definition file as well as for named searches in a search file.
Invoking the action on the name will open the Search view with a (possibly empty) tree of search results.
You can open a search result by pressing `Return` or double-clicking an entry in the Search view.

The [Jtag search](Search-file-syntax) is more expressive than `Find references` when searching for categories, as you can combine several search criteria.

# Context Menu Elements

From the editor context menu you can invoke `Open declaration` and `Find references`.
The `Preferences` entry is a short cut for opening the [Jtag Preference Page](Preference-page).

There are three entries that are specific to Jtag.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/editor_contextmenu.jpg|title=Jtag context menu entries]]

`Jtag search` starts the search as described [here](Search-file-syntax#Executing-a-search).
`Show on Map` checks all the images described in the current Jtag file for GPS information and presents the result on a map (OpenStreetMap).
An internet connection is required for this feature as well as enabled JavaScript.

`Copy Used Tags` copies all used tags and the usage count to the clipboard.
You can then paste the result to a text file and check how often you used which tags.
This function may be useful for identifying "duplicate" tags (spelling mistakes, upper-case and lower-case versions).

# Other

## Folding

File entries in a Jtag file can be folded, i.e. only the first line of an entry is shown, the remaining ones are hidden.
A minus-icon ([[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/editor_fold_minus.jpg|title=folding: collapse]]) to the left of the file entry indicates that lines can be hidden by clicking on the icon.
A plus-icon to the left of the file entry indicates that lines are hidden and can be revealed by clicking on the icon.
Hovering over the plus-icon will show the complete entry in a popup.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/editor_fold_plus.jpg|title=folding: expand and hover]]

On the [Jtag Preference Page](Preference-page) you can specify whether file entries should be folded by default when opening a Jtag file.
When first editing the Jtag files this may not be wanted, but later, when searching rather than describing, hiding the details may be more convenient.

## Hover

Popups with additional information may be shown when moving the mouse cursor over an element in the Jtag file.

Hovering over a file name will show a small preview of the image (if possible).
Hovering over a category type or category name will show the additional description text you provided in the definition file.
For a category, potential parent categories are shown as well.
Hovering over any text with an error marker will show the error message.