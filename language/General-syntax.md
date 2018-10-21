The file extension `jtag` indicates the file contains relevant information — category definitions, file descriptions or searches.
By default the `Jtag` editor is associated with files having this extension.
The editor comes with all the Xtext goodies — syntax highlighting, code completion, validation, outline view etc.

In all those files you can write comments which are ignored during processing.
```
//this is a singe-line comment

//you can quickly toggle a single line comment using ctrl-7

/* This is a multi-line comment.
It can be used for longer comments.

Or maybe you want to disable many file descriptions 
or an entire category definition (temporarily).
*/

//TODO this is a special comment which causes an entry in the task view to be created
```

Comments starting with `TODO` show up in the task view, which you can open via `Window`->`Show View`->`Tasks` (Xtext 2.6 and greater).
This would be another way for you to mark locations where something needs to be done.
Double-clicking the task entries opens the corresponding file.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/language/task_marker.jpg|title=TODOs in Tasks view]]

Comments are usually highlighted in a lightish green.
Keywords like `categoriesFor`, `folder` or `search` are used for structuring the file.
They are highlighed as well (red-brown).
Strings which may contain arbitrary characters are surrounded by double quotes and are generally highlighted blue.
They are used for file titles and descriptions.
You can change the colors and fonts on the [Jtag preference page](Preference-page#syntax-coloring).

At any point in a jtag file you may invoke [code completion](Code-completion) by pressing `ctrl-space`.
Depending on the context you get several proposals of how to go on or what input is expected next.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/language/codecompletion.jpg|title=code completion]]