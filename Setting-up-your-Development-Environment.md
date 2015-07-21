# On Mac
Install python3. Think this is fairly straight forward.
Pip should probably already be there, but if not I think you can get it on home-brew. Then run pip3 install MuseParse, which is the package being used to extract and render sheet music from music xml.
Download and install lilypond from their website and go through the mac command line instructions.
On mac you will probably need homebrew to make the process easier. Download pyqt4, and sip from riverbank, get qt4 from home-brew as well as poppler and poppler-qt4.
Install sip by going into the folder and running python3 configure.py, then do the same with pyqt4. Fetch the python poppler bindings using pip3 install python-poppler-qt4.
You will also need requests to handle the API portion of the program.

# On Linux
Linux is basically all apt-get based. Fetch python3-qt4, python-qt4-dev, python3-sip, python3-sip-dev, libpoppler-qt4-4, libpoppler-qt4-dev from apt-get as well as pip if you don't already have it, then pip3 install python-poppler-qt4. Requests will probably already be in your site packages. Also run pip3 install MuseParse which is our musicXML renderer.

# On Windows
Install python3, then pip. Go to the riverbank computing website and download the pyqt4 installer and run it. Poppler instructions still to come, but you should be able to run the program without issues, you just can't view any files just get.
Download and install lilypond. If you wish, you may also set up your path spec as detailed in their lilypond command line instructions. Also run pip3 install MuseParse which is our musicXML renderer.