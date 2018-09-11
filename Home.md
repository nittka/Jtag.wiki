This Wiki was started when Jtag 1.0.1 was published.
The documentation is far from finished.
In order to indicate which topics will be covered, I will prepare the pages and their structure and insert TODOs — as a reminder for me and a hint that something is definitely missing for you.

I intend to keep the Wiki in synch with the latest released version **only**.
Removed features or obsolete syntax will not be kept documented, so make sure you have the latest Jtag version installed.

# Why

Why do I spend time on creating a system for tagging images when there are so many existing ones?
* I like text based data.
  * It is still usable even if the underlying program is gone.
  * With your favourite version control system, you can keep a history of the changes you made. Comparing versions is so much easier than with proprietary formats.
  * I like [Xtext](https://www.eclipse.org/Xtext/) and was involved in quite a number of Xtext-based projects.
* Like many others, I have collected a number of photos over the years. (Unlike many others, not so many, though.) So far the only structure they had was the folder structure.
* I want to be able to search for photos.
* I did not look at any of the existing software.

# Simplifying assumptions

I keep all my photos in a single folder (with a sub-folder structure of course).
This makes backups so much easier.

For Jtag, this folder is turned into a single project where all the interesting things happen.
The basic idea is to have a single definition file (which categories can be assigned to a photo) and a single file per folder holding all the data for the files within this folder.

To keep the syntax simple, the character range for categories, tags etc. is limited.
Titles and descriptions are put into quotation marks, anyway, so you can use whatever language you want.
File names can be put quotation marks if needed.

File names (excluding file extension) within a folder are assumed to be unique, i.e. it will not be possible to describe both `image.jpg` and `image.gif`. 