For each folder, you can define a Jtag file which holds the data for all the images directly located in that folder.
Subfolders need their own Jtag file.
To create such a file, you select the folder in the [Jtag Navigator](Jtag-Navigator#new-file-wizards), open the context menu (right-click) and choose `New`->`Jtag file`.
This will open a dialog suggesting a name for the file, which you may alter.
After clicking `Finish` the file is created and opened for editing.

The wizard will prepare minimal entries for all images in the folder.
All of them will have the `quickfix` tag.
This will help you find file entries which you have not edited yet.
Once you are done with a description, simply remove the tag.

The wizard will also try to determine the date from exif-data.
If no date could be determined, a `nodate` tag will be added.
This will help you find file entries for which you have to enter the date yourself.
If you did so or do not want or need a date for the image, simply remove the tag.

The remarks regarding the [general syntax](General-syntax) apply.

# Simple File Entry

Each Jtag file starts with a header.
The keyword `folder` is followed by a short description of the folder content in double quotes.
Further header options are covered later.

The minimal entry for a single image is the file name.
A full stop marks the end of each file entry.
If a file name contains non-standard characters, simply put it in double quotes.
If the entries are prepared by the new file wizard, or a quickfix, this should automatically be done.
A `mismatched input` error at a file name position hints that you need to put it in double quotes.
```
folder "birthday party 2014"

IMG_9924.jpg.
"strange file name (5).jpg".
```

All the other metadata is optional:
* date (format: yyyy-MM-dd)
* title (short)
* categories
* tags
* description (longer)

The more data you provide, the more can be searched for.
Searching the file name with text search only will not be rewarding.

```
//a file entry with only a date
IMG_1427.jpg 2013-07-24.

//a file entry with only a title
funny.png "me with odd socks".

PIC_7243.jpg 2001-03-11 "My 10th birthday".
```

Note that while editing a file entry, the corresponding image is shown in the [Jtag Image View](Jtag-Image-View).
In order to see more details, you can maximize the preview temporarily by pressing `shift-ctrl-m`.
Use the same keys to restore the previous size without changing the cursor position in the editor.

# Categories

After file name, optional date and title, you enumerate the categories describing the image best.
In contrast to tags, categories must be defined in the [definition file](Definition-file-syntax) before they can be used.

```
IMG_1427.jpg
person: mom, son;
place: home;
.
```

You may provide as many categories per type as you want.
They are separated by comma.
Using code completion, possible types or categories within types are proposed.
A `could not resolve reference` error indicates that a category type is not defined or the category belongs to a different type.
Again you can use code completion to see the acceptable values. 

# Tags

Tags are defined simply by using them in a file entry.

```
PIC-01.jpg
tags: someTag, someOtherTag
.
```

Tags are case sensitive and have a restricted syntax (basically ascii letters).
You can assign several tags.
Like categories, they are separated by comma.

A full image description entry may look as follows
```
IMG_0824.jpg 2016-07-21 "Happy family"
person: mom, son, daughter;
place: away;
tags: dayTrip, nature
description "Picknick on the way back."
.
```
# Jtag File Header
As stated before, the minimal file header is `folder` followed by a brief description of the folder content — for your convenience only.
This description is not processed anywhere else.

By default, Jtag will complain if there is no description for a particular image.
With an optional ignore-list you can exclude images from being marked as needing a description.
The ignore can be a single image (file name) or a pattern.
The standard case will be images with a particular file extension.

```
folder "Greg's wedding"
ignore: "IMG_1324.jpg", "*.txt, "*.pdf"
```

If all images in a folder share the same tag or the same category, you can declare those globally in the folder header.
When searching for those categories or tags later on, all file entries within the folder will be found.

```
folder "Greg's wedding"
place: home;
occasion: wedding;
tags: niceWeather
```