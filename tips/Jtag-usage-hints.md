# Search

Jtag's main use case is the search with respect to multiple criteria.
Before you start entering the data for your images, you should think about what *type* of information you will most likely be searching for.

## Categories vs. Tags

Here are some examples for category types that make sense for general personal images

* person (family members, friends)
* motive (buildings, animals, plants, nature in general)
* place (countries, cities)
* occasion (wedding, birthday, vacation)

The advantage of having these category types fixed early on is as follows.
When describing an image rather than asking "Is there something interesting to see which I might want to tag?", you can ask "Is there an interesting person?", "Is there an interesting motive?" etc.
These more specific questions will be easier to answer for individual images.
Adding an additional category (John, river, party) to one of the types is easy.
Adding an additional category type may be harder, as you might have to go through all the images you have already processed to check whether that new type applies to them.

Categories have more structure, tags are very flexible.
It is hard to recommend when to use which.
If there is something in the image for which there is no suitable category type, yet, use a tag.
Using the `Copy used Tags` function, you can later see which tags you used how often.
If there is a tag with heavy usage, you may think about turning it into a category (type) and use the search feature for finding, opening and modifying the file descriptions using that tag.

You can use tags for *come back later* markers.
Rather than thinking to long about a single image, mark it as not finished and quickly process the remaining 400.
`quickfix` and `noDate` are such tags added by Jtag for automatically created entries and files for which no date could be determined.
They indicate that there is still something to do.

## Title vs Description

The two are more or less redundant as (sub-string) text search will check both of them.
As the name suggests, make a title very short, the description may be longer.

## Saving a search result

A search file may contain many searches, so if a particular search is important to you, add a new one rather than modifying it.
You cannot save the search result shown in the search view, you can only re-run the search.
However, if you are interested in the actual image files found by the search, you can enable the `open browser for Jtag search results` option on the [Jtag preference page](Preference-page).
You can then use the browser's `save as`-function to save the html file along with all the pictures to a location of your liking — kind of a search to quick slide show feature.

# Stable folders

I recommend aiming at stable folders, i.e. folders whose content (image files) will not change, anymore.
Adding sub-folders is no problem as they need their own jtag-file.
The advantage of stable folders is that at some point the corrensponding jtag-file will be stable as well.

If files are permanently added, maintaining the folder ignores will become harder.
You will need to enumerate every single file to ignore.
For stable folders you can use `ignore: "*.*"` to say that all files that have no description need none.

There are simple methods ensuring stable folders

* structure images by occasion (summer holiday to France 2017)
* use subfolders according to the date pictures were taken (sunsets — 2016, 2017, 2018)

# Troubleshooting

If you have problems or find bugs in Jtag feel free to [open an issue](https://github.com/nittka/Jtag/issues/new).
If something is not working (anymore), check the following.

## General check whether Jtag is working
* Open the Jtag perspective (see [workspace setup](Workspace-setup#get-to-know-the-relevant-views)), possibly reset the already open perspective.
* Check that automatic build is enabled (menu `Project`, `Build Automatically` is checked).

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/tips/build.jpg|title=automatic build]]

* Clean the Jtag project (menu `Project`->`Clean...`, chose the Jtag project).
* Open a jtag file.
  * If you are asked if you want the Xtext nature to be added, choose `Yes`
  * syntax coloring must work
  * code completion at the very beginning of the file must propose something

If this is not the case, open the context menu for the jtag file (right-click in the navigator), choose `Open With` and make sure to use the Jtag Editor.

## Search seems not to work

You can check whether a search is started by closing the Search view and executing a search.
Only if the Search view is opened, a search is started at all.

* Make sure the search file does not contain any errors.
* Check that the `Jtag Search` entry in the context menu is enabled.
* Create a dummy search file (using the New Jtag search file wizard from the Navigator context menu). The file created is syntactically valid and contains a quickfix search which is executable.

If you execute the last search in a search file and the cursor is located at the very end of the search (which is also the file end), an error message is shown that there might be syntax errors (although there are none).
Simply add an empty line at the end of the file or move the cursor *into* the search.

If you expect a browser to open, showing the search result images, make sure the corresponding flag is set on the [Jtag preference page](Preference-page#root-page).

## Error log

Technical errors are not presented in the Problems view, but in the error log.
Open the menu `Window`->`Show View`, choose `Other` which opens the `Show View` Dialog.
You find the `Error log` in the `General` folder.

Alternatively, enter `Log` in the `Quick Access` search field.
Check the log entries for messages written around the time the problem occured (something did not work as expected).

Usually, it should be OK to delete the log, restart eclipse, try again what you tried to do and then check whether there are any messages.