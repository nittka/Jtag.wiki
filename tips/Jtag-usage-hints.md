# Search

Jtag's main use case is the search with respect to multiple criteria.
Before you start entering the data for your images, you should think about what *type* of information you will most likely be searching for.

## Categories vs. Tags

Here are some examples for category types that make sense for general personal images

* person (family members, friends)
* motif (buildings, animals, plants, nature in general)
* place (countries, cities)
* occasion (wedding, birthday, vacation)

The advantage of having these category types fixed early on is as follows.
When describing an image, rather than asking yourself "Is there something interesting to see which I might want to tag?", you can ask "Is there an interesting person?", "Is there an interesting motif?" etc.
Such more specific questions will be easier to answer for individual images.
Adding an additional category (John, river, party) to one of the types is easy.
Adding an additional category type may be harder, as you might have to go through all the images you have already processed to check whether that new type applies to them.

Categories have more structure, tags are very flexible.
It is hard to recommend when to use which.
If there is something in the image for which there is no suitable category type yet, use a tag.
Using the `Copy Used Tags` function, you can later see which tags you used how often.
If there is a tag with heavy usage, you may think about turning it into a category (type) and use the search feature for finding, opening and modifying the file entries using that tag.

You can use tags for *come back later* markers.
Rather than thinking too long about a single image, mark it as not finished and quickly process the remaining 400.
`quickfix` and `noDate` are such tags added by Jtag for automatically created entries and images for which no date could be determined.
They indicate that there is still something to do.

## Title vs Description

The two are more or less redundant with respect to the Jtag text search.
Both will be checked by the sub-string search.
However, the title is shown in the outline view.
This may allow you to find a picture within a Jtag file by browsing through the titles in the outline.
When using the quick outline (invoke `ctrl-o` in the editor) you can even filter more quickly by starting to type part of the title.
The selected image will also be shown in the [Jtag Image View](Jtag-Image-View).
As the name suggests, make a title very short, the description may be longer.

## Saving a Search Result

A search file may contain many searches, so if a particular search is important to you, add a new one rather than modifying it.
You cannot save the search result shown in the search view, you can only re-run the search.
However, if you are interested in the actual image files found by the search, you can enable the `open browser for Jtag search results` option on the [Jtag preference page](Preference-page).
You can then use the browser's `save as` function to save the html file along with all the pictures to a location of your liking. — This is like a search-to-quick-slide-show feature.

# Stable Folders

I recommend aiming at stable folders, i.e. folders whose content (image files) will not change anymore.
Adding sub-folders is no problem as they need their own Jtag file.
The advantage of stable folders is that at some point the corresponding Jtag file will be stable as well.

If images are permanently added, maintaining the folder ignores will become harder.
You will need to enumerate every single image to ignore.
For stable folders you can use `ignore: "*.*"` to say that all images without file entry need none.

There are simple methods to ensure stable folders

* structure images by occasion (summer holiday to France 2017)
* use subfolders based on the date pictures were taken (sunsets — 2016, 2017, 2018)