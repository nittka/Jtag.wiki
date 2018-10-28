Basic syntax and how to execute the search are covered [here](Search-file-syntax).

# Category search

There are two modifiers for category searches `orAbove` and `orBelow`.
These cause assigned categories to match if they are above or below the category specified in the search.

```
search category person:parents orBelow
```
Without the modifier, only file entries with the category `parents` will be found.
Those with `mom` or `dad` would not match, with the modifier they match because the two are sub-categories of `parents`.

```
search category person:son orAbove
```
Without the modifier, only file entries with the category `son` will be found.
With the modifier, file entries with the category `children` will be found as well, because `son` is a sub-category of `children`.

The nesting may be deeper, both modifiers apply to the full tree, not just the next level up or down.

# Restricting folders to search

There may be cases where you want to exclude search results found in particular folders.
Example: You have a folder (with many subfolders) for pictures of your kid.
So basically all of them have the category `person:daughter`.
If you want to know what *other* pictures with your daughter there are, tag or category search will help only, if you used specific tags or categories for (all) pictures in that folder.
Ignoring folders for search are a better option.
```
search category person:daughter
ignore "/Clair/", "/ClairScanned/"
```
Potential matches in the folders Clair and ClairScanned (and their subfolders) will be ignored. 
The ignore patterns are not allowed to contain wild cards.
The idea really is to ignore specific folders.

These ignore patterns are taken into account only for the search you execute.
Ignore patterns on a named search you reuse are ignored.

```
search named dad category person:dad
ignore "/vacations/"

search reuse dad && category person:mom
```
Executing the second search, pictures with mom and dad in the vacations folder will be found.
The ignore has an effect only when executing the first search directly.
If you define ignores for a named search a corresponding warning will be show in the search file

# Open on map

If you have many pictures with GPS-information you can view the search results on a map.
This option is disabled by default and can be enabled on the [Jtag preference page](Preference-page#root-page).

Note that search results without GPS-information will not be shown at all on the map.

# Further Examples

TODO