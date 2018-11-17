You can define one or more search files which contain the searches you can perform.
I recommend placing them in the root folder next to the definitions file.
To create a search file, you select the folder in the [Jtag Navigator](Jtag-Navigator), open the context menu (right-click) and choose `New`->`Jtag search file`.
This will open a dialog suggesting a name for the file, which you may alter.
After clicking `Finish`, the file is created and opened for editing.

The remarks regarding the [general syntax](General-syntax) apply.

# Basic Search Syntax

At this point, only the basic search syntax is presented.
More information and examples follow [later](Search).

Each search starts with the keyword `seach`.
A simple search for images tagged with "boring" looks as follows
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
Using `!`, you can negate a (part of a) search. 
```
search named imagesWithoutDad
  ! category person:dad
```

With `reuse <searchName>` you refer (and reuse) an existing search and with `&&` (and), `||` (or), you combine searches logically (`!` binding stronger than `&&` binding stronger than `||`).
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

## Category Search

When describing an image, you can assign many categories at once.
A basic search is restricted to a single category (it is not clear for a comma-separated list whether all categories or at least one should apply).
But of course you can combine category searches.

```
search category person:dad && category person:mom

search category person:mom || category person:son
```

## Date Search

One important difference to the other searches is that date searches (even if negated, which is not recommended) will be matched only if the image has date information.
If the date information is missing, this image will never be found by a search including a date search.

The basic date format is `yyyy-MM-dd`, but searching for exact dates (year, month and day specified) is not very helpful.
This is why wild cards (`?`) are allowed in searches.
There are two categories of search dates:
* with year: `yyyy-MM-dd` (exact date), `yyyy-MM-?` (month of a given year), `yyyy-?-?` (year)
* without year: `?-MM-dd` (same date in any year), `?-MM-?` (month)

Searches for date ranges (from-to) are allowed only for search dates of the same category.
The dates given are always included, and intervals may be defined by only one end.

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

## Executing a Search

After you have written the search, you place the cursor somewhere within the search and press `Alt-x`.
Alternatively, you open the context menu (right-click) and choose `Jtag search`. 

After executing the search, the search results are shown in the Search view.
In addition, a browser is opened with a page showing all the images.
You can turn off this feature on the [Jtag preference page](Preference-page#root-page).
Right-click in the Jtag editor, choose `Preferences...`.
This should open the root page, where you can uncheck the option `open browser for Jtag search results`.

The search results are grouped by Jtag file (i.e. by folder).
When you select an entry, the corresponding image is shown in the [Jtag Image View](Jtag-Image-View) if possible.
Double-clicking on an entry opens the Jtag file at the point where the image is described.