The documentation is not finished.
The structure of the pages is prepared and TODOs are inserted — as a reminder for me and a hint that something is definitely missing for you.

I intend to keep the Wiki in synch with the latest released version **only**.
Removed features or obsolete syntax will not be kept documented, so make sure you have the latest Jtag version installed (currently 1.0.2).

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/full_screenshot.jpg|title=Jtag in action]]

# Why

Why do I spend time on creating a system for tagging images when there are so many existing ones?
* I like text based data.
  * It is still usable even if the underlying program is gone.
  * With your favourite version control system, you can keep a history of the changes you made. Comparing versions is so much easier than with proprietary formats.
  * I like [Xtext](https://www.eclipse.org/Xtext/) and was involved in quite a number of Xtext-based projects.
* Like many others, I have collected a number of photos over the years. (Unlike many others, not so many, though.) So far the only structure they had was the folder structure.
* I don't want them in the cloud.
* I want to be able to search for photos with non-trivial queries.
* I did not look at any of the existing software.
* It's a good exercise and contains code samples for features that could be reused in other Xtext related projects.

# Simplifying assumptions

I keep all my photos in a single folder (with a sub-folder structure of course).
This makes backups so much easier.

For Jtag, this folder is turned into a single project where all the interesting things happen.
The basic idea is having a single definition file (which categories can be assigned to a photo) and a single file per folder holding all the data for the files within this folder.
Several parallel projects — each with its own definition — are not explicitly supported (it may work, but this usecase is not in the focus of development at all).

To keep the syntax simple, the character range for categories, tags etc. is limited.
Titles and descriptions are put into quotation marks, anyway, so you can use whatever language you want.
File names can be put quotation marks if needed.