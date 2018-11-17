I did not want to make Jtag an Eclipse-based standalone application.
There may be less clutter (plugins, menus etc. you don't need) but much more work for me.
So it is simply a plugin to be installed into a regular Eclipse.

I recommend using Jtag in a separate installation rather than combining it with other use cases.
With the default bundle pool mechanism, the disk memory overhead and installation time for separate Eclipse instances are insignificant.

Jtag itself requires Xtext 2.6 or later.
If you insist on using Jtag in an Eclipse prior to Oxygen, make sure to install Xtext 2.14 or before, as Xtext 2.15 requires Oxygen or later.

# Oomph

The simplest way to use Jtag is installing it via the [Eclipse Installer](https://www.eclipse.org/downloads/).

* download it
* start it
* switch to the advanced mode (in the menu in the top right corner [[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/advanced_mode_menu.JPG|title=Eclipse Installer menu]])
* choose any Product you like (Eclipse Platform will do, but Eclipse Standard may be better, if you want Git for versioning your Jtag files)
* go to the next page (Projects)
* add a user project by clicking on the green plus in the top right ([[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/oomph_add_project.JPG|title=add project]])
* select the `Gihub Projects` catalog and copy the following into the field `Resource URIs`: [https://raw.githubusercontent.com/nittka/Jtag/master/JtagUser.setup](https://raw.githubusercontent.com/nittka/Jtag/master/JtagUser.setup), then click `OK`.
This has to be done only once, in case you want to install Jtag again at a later time.
* select the now existing `Jtag` entry from `Github Projects` -> `<User>` (if you chose an Eclipse older than Oxygen, you cannot use the Release stream, use the stream `Eclipse before Oxygen` instead)
* go to the next page (Variables) and fill out all the fields

[[https://raw.githubusercontent.com/wiki/nittka/Jtag/installation/oomph_variables.JPG|title=variable page]]

* go to the next page (Confirmation) and click `Finish`. The installation should now start and open your Jtag Eclipse at the end.


For the variable page, I recommend using the rules from the above screenshot.
The installation location rule `Install in a uniquely-named folder within the root installation folder` will cause all installations to be placed in the folder you choose for the variable `Root install folder` within a subfolder (`Installation folder name`).
The workspace location rule `Located in a folder 'ws' within the installation folder` will cause the workspace to be located next to the corrensponding installation.
The target platform should not matter for Jtag, so choose the same version as for the product.

# Update site

If you really want to install Jtag into an existing Eclipse, you can do so from the following update site:
[https://www.nittka.de/download/jtag](https://www.nittka.de/download/jtag).