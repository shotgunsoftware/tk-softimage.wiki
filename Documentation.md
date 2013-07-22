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
- Currently modal dialogs do not block the main application (although they will block all other Qt-based dialogs).  If you find that a dialog is not responding it's likely that there is another modal dialog somewhere that is blocking it!
- Some message/prompt dialogs may drop behind the main application window - if this happens they can be found on the Windows task-bar!
- When using the screenshot for Multi-Publish or Multi-Snapshot, the action can crash if too much time is taken leaving the dialog off-screen!  With Multi-Publish this means the dialog never gets closed but with Multi-Snapshot, because it is Modal it will block all other Qt dialogs.  The workaround for this is to select another Qt dialog and press `escape`!