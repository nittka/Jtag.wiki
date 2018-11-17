I intend to keep the Wiki in synch with the latest released version **only**.
Removed features or obsolete syntax will not be kept documented, so make sure you have the latest Jtag version installed (currently 1.0.3).

Unfinished parts of the documentation are marked with TODOs — as a reminder for me and a hint that something is definitely missing for you.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/full_screenshot.jpg|title=Jtag in action]]

# Why

Why do I spend time on creating a system for tagging images when there are so many existing ones?
* I like text-based data.
  * It is still usable even if the underlying program is gone.
  * With your favourite version control system, you can keep a history of the changes you made. Comparing versions is so much easier than with proprietary formats.
  * I like [Xtext](https://www.eclipse.org/Xtext/) and was involved in quite a number of Xtext-based projects.
* Like many others, I have collected a number of pictures over the years. (Compared to others, not so many, though.) So far the only structure they had was the folder structure.
* I don't want them in the cloud.
* I want to be able to search for pictures with non-trivial queries.
* I did not look at any of the existing software.
* It's a good exercise and contains code samples for features that could be reused in other Xtext related projects.

# Preliminaries and Simplifying Assumptions

In the documentation I will always use the words **image** and **images** when refering to any type of file to be described.
In fact, Jtag does not care for the file type.
**Describing** refers to adding any type of metadata in a Jtag file and **file entry** to the section in a Jtag file which contains all the metadata for the corresponding image.

I keep all my images in a single folder (with a sub-folder structure of course).
This makes backups so much easier.

For Jtag, this folder is turned into a single project where all the interesting things happen.
The basic idea is to have a single definition file (describing which categories can be assigned to an image) and a single meta file per folder holding all the data for the images within this folder.
Several parallel projects — each with its own definition file — are not explicitly supported (it may work, but this use case is not in the focus of development at all).

To keep the syntax simple, the character range for categories, tags etc. is limited.
Titles and descriptions are put in quotation marks, anyway, so you can use whatever language you want.
File names can be put in quotation marks if needed.