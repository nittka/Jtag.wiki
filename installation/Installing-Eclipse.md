I did not want to make Jtag an Eclipse based standalone application.
There may be less clutter (plugins, menus etc. you don't need) but much more work for me.
So it is simply a plugin to be installed into a regular Eclipse.

I recommend using Jtag in a separate installation rather than combining it with other plugins.
With the default bundle pool mechanism the disk memory overhead and installation time for separate Eclipse instances are insignificant.

If you insist on using Jtag in an Eclipse prior to Oxygen, make sure to install Xtext 2.14 or before, Xtext 2.15 requires Oxygen or later. 

# Oomph

The simplest way to use Jtag is installing it via the [Eclipse Installer](https://www.eclipse.org/downloads/).

* download it
* start it
* switch to the advanced mode (in the menu in the top right corner TODO screenshot?)
* choose any Product you like (Eclipse Platform will do, but Eclipse Standard may be better, if you want Git for versioning your jtag files)
* go to the next page (Projects)
* add a user project by clicking on the green plus in the top right (TODO screenshot)
* Copy the following into the field `Resource URIs`: [https://raw.githubusercontent.com/nittka/Jtag/master/JtagUser.setup](https://raw.githubusercontent.com/nittka/Jtag/master/JtagUser.setup) and click `OK`. This has to be done only once, in case you want to install Jtag again at a later time.
* select the now existing `Jtag` entry (if you chose an Eclipse before Oxygen, you cannot use the Release stream, choose the stream `Eclipse before Oxygen`)
* go to the next page (Variables)
* fill all the fields (TODO screenshot and variable explanations)
* go to the next page (Confirmation) and click `Finish`

The installation should now start and open your Jtag Eclipse at the end.

# Update site

If you really want to install Jtag into an existing Eclipse, you can do so from the following update site:
[https://www.nittka.de/download/jtag](https://www.nittka.de/download/jtag).