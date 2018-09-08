I did not want to make Jtag an Eclipse based standalone application. There may be less clutter (plugins, menus etc. you don't need) but much more work for me. So it is simply a plugin to be installed into a regular Eclipse.

# Preparing your images folder

As indicated before, there is supposed to be a single folder which contains all images (possibly in further subfolders).
If such a folder does not exist, create one and move all your image folders there.

Download the following [.project](.project) file and place it in the root folder.
It is a minimal project file, allowing for a simple import in Eclipse.

# Installing Eclipse

## Oomph

The simplest way to use Jtag is installing it via the [Eclipse Installer](https://www.eclipse.org/downloads/).

* download it
* start it
* switch to the advanced mode (in the menu in the top right corner)
* choose any Product you like (Eclipse Platform will do, but Eclipse Standard may be better, if you want Git for versioning your jtag files)
* go to the next page (Projects)
* add a user project by clicking on the green plus in the top right
* copy the following into the field `Resource URIs`: [https://raw.githubusercontent.com/nittka/Jtag/master/JtagUser.setup](https://raw.githubusercontent.com/nittka/Jtag/master/JtagUser.setup) and press OK. This has to be done only once, in case you want to install Jtag again at a later time.
* select the now existing Jtag entry
* go to the next page (Variables)
* fill all the fields (I will write more on that later)
* go to the next page (Confirmation) and press Finish

## Update site

If you have an existing Eclipse into which you want to install Jtag directly, do so from the following update site:
[https://www.nittka.de/download/jtag](https://www.nittka.de/download/jtag).

# Importing the images project

* start Eclipse (when using the installer, this is done automatically after successful installation)
* possibly close the Welcome view
* open the `File` menu and choose `Import`
* in the import dialog, choose `General`-> `Existing Existing Projects into Workspace` and click `Next`
* browse to the image folder location and click `OK`
* in the `Projects` area you should now see `MyJtagProject` which should be checked
* make sure the option `copy projet into workspace` is **not** checked
* click `Finish`

The project should now be imported.
You can rename it to your liking by right-clicking on the project and selecting `Refactor`->`Rename`.
