# Preparing your images folder

As indicated before, there is supposed to be a single folder which contains all images (possibly in further subfolders).
If such a folder does not exist, create one and move all your image folders there.

Download the following [.project](.project) file and place it in the root folder.
It is a minimal project file, allowing for a simple import in Eclipse.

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
