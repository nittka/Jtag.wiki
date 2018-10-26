Code completion is a standard feature of IDE's and invoked (for Eclipse editors) by pressing `ctrl-space`.
Depending on the cursor position in the editor, the system proposes possible next elements.
The proposals depend only on the editor content *before* the cursor.
Anything after the current position is not considered (this explains why text which is already present may be proposed).

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/cc_proposal.jpg|title=code completion]]

In the above example, the cursor is located after the space following the file name.
As title and date are optional, the two possible category types are proposed (first two proposals).
A title would be valid (third proposal).
If the image has EXIF-information about when the picture was taken,
this date is proposed (forth proposal).
As only the file name is mandatory and all other describing elements are optional, the file entry may end at this point which is why the concluding full-stop is proposed (fifth proposal).
A description or tags may start at this point, so the corresponding keywords are proposed (sixth and seventh proposal).

The two last proposals are template proposals (see below).

While the proposals are shown you can start typing in order to narrow down the options.
Analogously, the options are already filtered if you do not invoke code completion after a whitespace (new line, tab or space).
If code completion had been invoked after the 2 in 2018, only the date would be proposed.

A proposal is actually applied by double-clicking an entry or selecting one (mouse or arrow keys) and pressing `Return`.

The following elements are proposed

* keywords
* category type names (in file definitions and searches)
* categories if the type is already fixed
* already used tags (in file definitions and searches)
* the file date as described above
* ignore patterns for a folder are proposed based on the files that do not have a description yet

For files that do not have a description the file name is proposed as well, but using the quickfix on the folder is recommended, because then a complete entry (including date and todo-tag) is created.

# Templates

Whereas standard code completion proposes the possible next syntactic elements, the idea of templates is to insert complete structures.
There is no separate command for invoking code completion for templates — appropriate templates are shown together with regular proposals.
Usually you can identify them by a green bullet followed by the template name and the template description.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/features/cc_template.jpg|title=template proposal]]

Here `tags`, colon, space are inserted and you can then enter the tag you want (or invoke code completion to choose an already used tag).

The template name is of relevance as it is used for checking if a proposal should be shown.
If you invoke code completion after having written `ta` both the keyword and the template proposal whould be shown because both the keyword and the template name start with `ta`.
If the same template's name was (changed to) `ducks`, invoking code completion after having written `du` whould still show the template bot not the keyword anymore.
Applying the proposal would replace `du` with the actual template content.
This is why it may make sense to use a template name that differs from the template content — removing other proposal options for faster access to the template proposal.

A(nother) very simple example is the description string for a file.
Syntactically, it is the keyword description followed by a white space (which is optional actually, but it improves readability) and opening double quotes, then the actual description and finally closing double quotes.

```
description "nice explanation of what can be seen"
```

With standard code completion you would first get the description keyword, then type space and invoke code completion again for the two double-quotes.
The template idea is to write the description-keyword, space and the two double-quotes in one step and position the cursor between the quotes so that you can immediately start typing the actual description.
Positioning the cursor is done using template variables.
A template may contain several variables and after invoking code completion and choosing a template, you can navigate between variables using `tab` (jump to the next variable) and `shift-tab` (jump to the previous variable).

You can manage the templates in the templates section of the [Jtag preference page](Preference-page#templates).
Here you find predefined templates shipped with Jtag.
You can add your own, modify and deactivate/delete templates.