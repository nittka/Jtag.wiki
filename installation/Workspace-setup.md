# Preparing your images folder

As indicated in the introduction, there is supposed to be a single folder which contains all images (possibly in further subfolders).
If such a folder does not exist, create one and move all your image folders there.

Download the following [.project](https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/.project) file and place it in the root folder.
It is a minimal project file, allowing for a simple import in Eclipse.

Download the following [file](https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/categories.jtag) and place it in the root folder.
It is the skeleton for your [category definitions](Definition-file-syntax).

# Importing the images project

* start Eclipse (when using the installer, this is done automatically after successful installation)
* possibly close the Welcome view
* open the `File` menu and choose `Import`

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/ws_import_project.JPG|title=import project into workspace]]

* in the import dialog, choose `General`-> `Existing Existing Projects into Workspace` and click `Next`
* browse to the image folder location and click `OK`
* in the `Projects` area you should now see `MyJtagProject` which should be checked
* make sure the option `copy projet into workspace` is **not** checked

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/ws_import_project2.JPG|title=import project into workspace]]

* click `Finish`

The project should now be imported.
You can rename it to your liking by right-clicking on the project and selecting `Refactor`->`Rename`.

# Get to know the relevant views

If you installed Jtag via the Eclipse installer, the Jtag perspective should be opened by default.
Otherwise open the `Window` menu and choose `Perspective`->`Open Perspective`->`Other`, then select `Jtag` and click `OK`.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/open_perspective.jpg|title=open Jtag perspective]]

I recommend using the Jtag perspective as a starting point.
It contains the views, you will most likely be needing.

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/perspective.jpg|title=Jtag perspective]]

On the left, you find the [Jtag Navigator](Jtag-Navigator) which is a tree view of your images project. 
Use it for opening and closing folders, opening files, creating new Jtag files etc.

The top right is the editor area.
If you open a [Jtag file](Jtag-file-syntax) (e.g. by double-clicking it in the Jtag Navigator), the file will be opened here for editing.

Below the editor area on the left, you find the [Jtag Image View](Jtag-Image-View) which will show an image whenever one is selected.
On the right the Outline and the Problems view are opened.

The Outline view contains a tree structure of the Jtag file currently edited.
For the definition file it is the tree of categories, for a regular Jtag file a list of the described images, and for a search file the list of searches.

The Problems view lists errors found in Jtag files, e.g. if you used an undefined category, or if images in a folder have do description.
Double-clicking on an entry in the list will open the Jtag file containing the error.

If you accidentally closed a view and want to restore the orignial perspective layout, right-click on the perspective name in the top-right corner and choose `Reset` or open the `Window` menu and choose `Perspective`->`Reset Perspective`.