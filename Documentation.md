The Softimage engine contains a standard platform for integrating Shotgun Apps into Softimage.  The engine supports the usual suite of apps providing automatic file management, a well defined work-area/publish workflow, snapshot, etc.

When the engine is loaded, a **Shotgun Menu** is provided in the main Softimage menubar:

<center>
![Shotgun Menu](images/shotgun_menu.png)
</center>

Available Toolkit commands are displayed here.

Please note that the Softimage engine is quite new and there are a few known issues - please see below for a full list.

# Information for App Developers

## Supported platforms

The Softimage engine is currently only supported on Windows.  Only versions 2012 & 2013 are supported - Softimage 2014 will run but there are known instability issues which are currently being looked into.

Support for the Softimage engine on Linux is coming soon!

## PySide

Under Windows, Softimage can be configured to use either the built-in Python distribution or an external distribution - see http://download.autodesk.com/global/docs/softimage2013/en_us/userguide/index.html?url=files/userprefs528.htm,topicNumber=d30e797817 for further details.

The engine is bundled with versions of PySide & Qt for the installed versions of Python for Softimage, versions 2012 (Python 2.6 x64), 2013 (Python 2.6 x64) & 2014 (Python 2.7 x64).

However, if you are using an external distribution of Python then you should be sure to provide a binary compatible version of PySide & Qt as well.

A good resource for Windows PySide distributions can be found here: http://www.lfd.uci.edu/~gohlke/pythonlibs/

## Known Issues
- The engine currently doesn't support Linux.
- Although the engine will run under Softimage 2014 on Windows there are known issues and it hasn't been fully tested.  Opening the Publish dialog will cause Softimage to crash!
- Qt windows created without a parent and without using the engine's `show_modal` or `show_dialog` methods will not be parented correctly to the main Softimage application.