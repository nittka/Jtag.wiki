All Jtag files are validated.
They must comply with the syntax restrictions as well as meet other requirements.
Validation issues are presented in the editor and the problems view.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/validation1.jpg|title=where to find validation issues]]

On the left side of the editor, there are markers next to the line with the issue.
On the right side of the editor, there are markers for the entire document.
If possible, the problematic content is underlined (red for error, yellow for warning).
Hovering over a marker or the problematic content will show a message telling you what the problem is.

The Problems view contains a list of issues.
Double-clicking an entry will open the corresponding Jtag file at the position of the problem.
I recommend configuring the Problems view to show only the issues on the current selection (edited Jtag file, file or folder selected in the navigator) — this way you will not always see all errors in the entire workspace but rather the ones you want to focus on.
You can configure the view content by opening the Problems view menu and selecting `Show`->`Errors/Warnings on Selection`.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/validationPrVConf.jpg|title=Problems view Content configuration]]

# Error Messages (incomplete)

* `mismatched input...`, `extraneous input...`, `missing EOF at...`: The input does not correspond to the syntax definition. Try to invoke code completion directly before the error to see the possible inputs, and check the documentation for the corresponding Jtag file type.
  * If such an error occurs on a file name, try enclosing the complete name in double quotes (`"name(with special characters).jpg"`)
* `could not resolve reference...`: A category (type) or search with that name does not exist. Check the quickfixes or invoke code completion for possible values — maybe you have to define the corresponding element first.
* `duplicate category type`: Both in the definitions file and in a file entry, a category type must appear at most once.
* `duplicate category within...`: Within the same type, a category name must appear at most once.
  * A warning will be shown if the same category name is used in different types, as this is valid but may be confusing.
* `illegal date format`: Dates must match the pattern yyyy-mm-dd
* `illegal date`: The date entered does not exist (e.g. 2018-02-30).
* `duplicate name`: The names for searches must be unique in order to prevent ambiguity when referencing them.
* `<filename> does not exist`: You are trying to describe an image which is not contained in the folder.
* `no description for:...`: For the given images, the Jtag file does not contain a description entry.
  * You can add entries (e.g. by quickfix), or add the names to the folder's ignore list.

# Quickfixes

Errors for which a quickfix exists are marked with [[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/validationQuickfix.jpg|title=Quickfix-Marker]] both in the editor and the Problems view.
You can check what the possible quickfixes are by
* (single-)clicking the marker in the editor
* pressing `ctrl-1` on the Problems view entry or the error location in the editor
* opening the context menu and choosing `Quick Fix` on the Problems view entry or the error location in the editor

and then apply one of the quickfixes if you want.