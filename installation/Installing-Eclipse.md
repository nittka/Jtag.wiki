I did not want to make Jtag an Eclipse based standalone application.
There may be less clutter (plugins, menus etc. you don't need) but much more work for me.
So it is simply a plugin to be installed into a regular Eclipse.

# Oomph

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

# Update site

If you have an existing Eclipse into which you want to install Jtag directly, do so from the following update site:
[https://www.nittka.de/download/jtag](https://www.nittka.de/download/jtag).