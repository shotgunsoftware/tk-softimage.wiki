WORK IN PROGRESS

The Softimage engine contains a standard platform for integrating Shotgun Apps into Softimage.
It is light weight and straight forward and adds a bunch of new things to Softimage.

It creates a **Shotgun Menu** in Softimage on which various items are displayed:

<center>
![Tank Menu](images/menu.png)
</center>

# Information for App Developers

## Supported platforms

The Softimage engine is currently only supported on Windows.  Only versions 2012 & 2013 are supported - Softimage 2014 will run but there are known instability issues which are currently being looked into.

Support for the Softimage engine on Linux is coming soon!

## PySide

Under Windows, Softimage can be configured to use either the built-in Python distribution or an external distribution - see http://download.autodesk.com/global/docs/softimage2013/en_us/userguide/index.html?url=files/userprefs528.htm,topicNumber=d30e797817 for further details.

The Softimage engine comes bundled with versions of PySide & Qt for the installed versions of Python for Softimage, versions 2012 (Python 2.6 x64), 2013 (Python 2.6 x64) & 2014 (Python 2.7 x64).

However, if you are using an external distribution of Python then you should be sure to provide a binary compatible version of PySide & Qt as well.






Welcome to the documentation for the Softimage Engine! We are still working on the documentation and hope to have some useful examples and explanations here soon! 

# Known Issues

* Under Linux, Softimage does not include a SQLite3 library (you will get import errors for `_sqlite3`). You can install a Python 2.5 on your system that comes with `_sqlite3` and copy the library from there to a location which is on your _PYTHONPATH_ as seen from Softimage. If nothing else Softimage's factory location for Python modules is perfectly fine.
* Under Linux, Softimage does not include an `ssl` library. Disabling https and falling back to http on your Shotgun site or installing a proxy server that can do https to http conversion may be necessary. In either case, editing the `host:` attribute in `<tank_location>/config/core/shotgun.yml` will be necessary.
* Under Linux, when launching Softimage from Shotgun in Firefox, you may encounter difficulties importing the tank module. Starting Softimage from a standard shell and importing tank manually after having added `<tank_location>/install/core/python` to your _PYTHONPATH_ (sys.path) may resolve the issue.