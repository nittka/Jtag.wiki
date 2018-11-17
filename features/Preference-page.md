You can open the Jtag preference page from the `Window` menu selecting the `Preferences` entry and the `Jtag` subtree.

Alternatively, the context menu of in the Jtag editor has a preferences entry.
It will open the same dialog but already filter the tree.

# Root Page

The Jtag preference root page contains five toggles.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/preference_root.jpg|title=Jtag preference page]]

## Jtag Editor

The first toggle controls whether file entries are folded on opening a Jtag file.
Only the first line (including file name) is shown.
A second toggle allows showing a sub-entry for ignored files in the Outline view.
This is useful if you used ignore patterns with wildcards.
The outline is updated whenever the file content changes (with every change in the editor).
This is why you should activate this feature only if you have finished describing the folder content.
After changing the value, you may need to re-open the editor for the change to take effect.

## Jtag Search

The first option causes a web browser to open when executing the Jtag search.
All the search result images will be presented, giving a quick overview.

If the other option is enabled, the search results of the Jtag search will be checked for GPS information and those with location information will be rendered on a map (OpenStreetMap).
An internet connection is required for this feature as well as enabled JavaScript.

## Jtag Navigator

In order to prevent unintended file operations (like deleting or moving images) in the Jtag Navigator, you can enable the corresponding option.

# Syntax Coloring

On this page, you can define the styling for different syntactic elements of the Jtag files.
Likely the most interesting ones are Comment, Date, Filename, Keyword, String.

# Templates

On this page, you can define code completion templates.
These are longer snippets you may need often.
Rather than typing the content every time, you start typing the template name, invoke [code completion](Code-completion) and select the template.

Templates may contain variables, which you can navigate using `tab` and `shift-tab` ant then replace the variable name (possibly invoking code completion again).

One pre-defined template is for tags.
Using this template, the keyword `tags` and colon are inserted.
You type or select a tag via code completion.