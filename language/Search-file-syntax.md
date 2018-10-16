You can define one or more search files which contain the searches you can perform.
I recommend placing them in the root folder next to the definitions file.
To create a search file, you select the folder in the [Jtag Navigator](Jtag-Navigor), open the context menu (right-click) and choose `New`->`Jtag search file`.
This will open a dialog suggesting a name for the file, which you may alter.
After clicking `Finish` the file is created and opened for editing.

# Basic search syntax

At this point, only the basic search syntax will be presented.
More complex examples will follow [later](Search).

Each search starts with the keyword `seach`.
A simple search for files tagged with "boring" will look as follows.
```
search tag boring
```

You can search in texts (title, description, file names), tags, categories and dates.
The following example contains simple searches, one for each of these.
Note that the text search does *not* include the folder description.
```
search text "at the sea"
search tag cool
search category person:dad
search date 2017-05-?
```

You can name a search in order to reuse it in other searches.
Search names must be globally unique.
Using `!` you can negate a (part of a) search. 
```
search named imagesWithoutDad
  ! category person:dad
```

With `reuse <searchName>` you refer (and reuse) an existing search and with `&&` (and), `||` (or) you combine searches logically (`!` binding stronger than `&&` binding stronger than `||`).
Parentheses allow you to override the binding order.

```
search 
  reuse imagesWithoutDad
    &&
  (
    title "at the sea"
      ||
    ! tag boring
  ) 
```
This search would be matched by an image if a) it does not have the category dad and b) either has "at the sea" in the title or does not have the tag "boring".

## Category search

When describing a file, you can assign many categories at once.
A basic search is restricted to a single category (should the comma separated list mean that all categories or that at least one must apply?).
Of course you can combine category searches.

```
search category person:dad && category person:mom

search category person:mom || category person:son
```

There are two modifiers for category searches `orAbove` and `orBelow`.
These cause assigned categories to match if they are above or below the category specified in the search.

```
search category person:parents orBelow
```
Without the modifier, only files with the category `parents` will be found.
Those with `mom` or `dad` would not match, with the modifier they match because the two are sub-categories of `parents`.

```
search category person:son orAbove
```
Without the modifier, only files with the category `son` will be found.
With the modifier, files with the category `children` will be found as well, because `son` is a sub-category of `children`.

The nesting may be deeper, both modifiers apply to the full tree, not just the next level up or down.

## Date search

One important difference to the other searches is that date searches (even if negated which is not recommended) will be matched only if the image has date information.
If it is missing, this image will never be found by a search including a date search.

The basic date format is `yyyy-MM-dd`, but searching for exact dates (year, month and day specified) is not very helpful.
This is why wild cards (`?`) are allowed in searches.
There are two categories of search dates:
* with year: `yyyy-MM-dd` (exact date), `yyyy-MM-?` (month of a given year), `yyyy-?-?` (year)
* without year: `?-MM-dd` (same date in any year), `?-MM-?` (month)

Searches for date ranges (from-to) are allowed only for search dates of the same category.
Border dates are always included and intervals may be open.

```
//exactly March 6th, 1993
search date 1993-03-06

//any date in December 2015
search date 2015-12-?
//is short for
search date from 2015-12-01 to 2015-12-31

//after (and including) May 4th, 2016
search date from 2016-05-04

//before (and including) July, 2011
search date to 2011-07-?

//May 2014 to any date in 2016 
search date from 2014-05-? to 2016-?-?
//is short for
search date from 2014-05-01 to 2016-12-31

//invalid search
search date from 2015-07-? to ?-09-?
```

Note the presence or absence of the keywords `from` and `to`.
More interesting are searches without a specified year as this allows expressing "around christmas, in Summer, on my birthday".

```
//between May and August (including those months)
search date from ?-05-? to ?-08-?

//given date in any year
search date ?-02-29

//Christmas 
search date from ?-12-24 to ?-12-26
//or depending on the definition of Christmas
search date from ?-12-24 to ?-01-06
```

Note that in the very last search, the to date is before the from date.
This type of date interval search is allowed only when the year is not specified and is interpreted as "from December 24th to January 6th the following year". Basically, it is short for 

```
search date from ?-12-24 to ?-12-31 || date from ?-01-01 to ?-01-06

//further examples
//between September and March
search date from ?-09-? to ?-03-?
```

## Restricting folders to search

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

## Executing a search

After you have written down the search you place the cursor somewhere within the search and press `Alt-x`.
Alternatively, you open the context menu (right-click) and choose `Jtag search`. 

After executing the search, the search results are shown in the Search view.
In addition a browser is opened with a page showing all the images.
You can turn off this feature on the [Jtag preference page](Preference-page).
Right-click in the Jtag editor, choose `Preferences...`.
This should open the root page, where you can uncheck the option `open browser for Jtag search results`.

The search results are grouped by jtag file (i.e. by folder). Double-clicking on an entry opens the file at the point where the image is described.