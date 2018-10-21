You can open the Jtag preference page from the `Window` menu selecting the `Preferences` entry and the `Jtag` subtree.

Alternatively, the context menu of in the Jtag editor has a preferences entry.
It will open the same dialog but already filter the tree.

# Root page

The Jtag preference root page contains three toggles.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/preference_root.jpg|title=Jtag preference page]]

The first controls whether file entries are folded on opening a jtag file.
The second causes a web browser to open when executing the Jtag search.
All the search result images will be presented, giving a quick overview.

When the third opton is selected, the search results of the Jtag search will be checked for GPS-information and those with location information will be rendered on a map.
An internet connection is required for this feature as well as enabled JavaScript.

# Syntax Coloring

On this page you can define the styling different syntactic elements of the jtag files.
The most interesing will be Comment, Date, Filename, Keyword, String.

# Templates

On this page you can define code completion templates.
These are longer snippets you may need often.
Rather than typing the content every time, you start typing the template name, invoke [code completion](Code-completion) and select the template.

Templates may contain variables which you can navigate using tab and shift-tab, replacing the variable name (possibly invoking code completion again).

One pre-defined template is for tags.
Using this template, the keywords `tags` and colon are inserted.
You type or select a tag via code completion.