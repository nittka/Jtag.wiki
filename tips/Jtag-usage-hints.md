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