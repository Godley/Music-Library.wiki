# On Mac
I've written instructions for both brew and ports, but at present I just use ports because there's a recipe which gets the 3 main packages needed in one (python, poppler and qt4) without needing to fiddle with symbolic links.

Before going down either route, you will need to install Xcode from the App store and accept the license. You will probably need to install CLI tools using a specific command which I don't remember off the top of my head.

## The Homebrew Way
 1. Install homebrew. You can find out how to install this from [here](http://brew.sh). 
 
 1. Edit your python3 installer using `brew edit python3` so that it downloads and installs python34 instead, and save this as python34.rb. Then run `brew install python34.rb`

 1. Install pyqt - `brew install pyqt --with-python3`. 

 1. Install poppler and the pyqt bindings - `brew install poppler --with-qt`.

 1. 

 1. Clone this repo, go to the directory that you cloned it to and run `pip3 freeze > requirements.txt` if requirements.txt does not exist. Then run `pip3 install -r requirements.txt`. There's a fancier pipe way of doing this but I don't really know the syntax?

 1. If everything worked correctly, `python3 setup.py bdist_mac` should produce a mac app inside build. Go to the mac app and try and run it. If it fails, right click the app > view contents, then go into the folder and find Application which should be an executable file. Run this and it should give you a more useful error message, probably about a package being missing.

## On MacPorts
 1. Install [MacPorts](https://www.macports.org/install.php).

 1. Run `sudo port install py34-pip` followed by `sudo port select --set python3 python34` to get python and use the mac ports version rather than the default mac version. Then run `sudo port select --set pip3 pip34` which sets pip34 as your default pip3 package manager.

 1. `sudo port install py34-poppler-qt4`: this should fetch qt4, python qt4, poppler, poppler-qt4 bindings and finally, python poppler qt4 which allows you to create guis from python and use poppler, a pdf rendering library with qt and python.

 1. `sudo port install py34-cx_freeze` : cx_freeze is used to freeze the app to a mac app/windows/linux executable. For some reason pip3 installations alone of this package lead to issues with python linking.

# On Linux
Linux is basically all apt-get based. Fetch python3-qt4, python-qt4-dev, python3-sip, python3-sip-dev, libpoppler-qt4-4, libpoppler-qt4-dev from apt-get as well as pip if you don't already have it, then pip3 install python-poppler-qt4. Requests will probably already be in your site packages. Also run pip3 install MuseParse which is our musicXML renderer.

# On Windows
Install python3, then pip. Go to the riverbank computing website and download the pyqt4 installer and run it. Poppler instructions still to come, but you should be able to run the program without issues, you just can't view any files just get.
Download and install lilypond. If you wish, you may also set up your path spec as detailed in their lilypond command line instructions. Also run pip3 install MuseParse which is our musicXML renderer.