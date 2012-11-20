Welcome to the Wiki Documentation for this Tank Component!

# Documentation
For general Documentation, see the following page: [[Documentation]]

# Known Issues

* Under Linux, Softimage does not include a SQLite3 library (you will get import errors for `_sqlite3`). You can install a Python 2.5 on your system that comes with `_sqlite3` and copy the library from there to a location which is on your _PYTHONPATH_ as seen from Softimage. If nothing else Softimage's factory location for Python modules is perfectly fine.
* Under Linux, Softimage does not include an `ssl` library. Disabling https and falling back to http on your Shotgun site or installing a proxy server that can do https to http conversion may be necessary. In either case, editing the `host:` attribute in `<tank_location>/config/core/shotgun.yml` will be necessary.
* Under Linux, when launching Softimage from Shotgun in Firefox, you may encounter difficulties importing the tank module. Starting Softimage from a standard shell and importing tank manually after having added `<tank_location>/install/core/python` to your _PYTHONPATH_ (sys.path) may resolve the issue.

# Release Notes
For version history and release notes, see the following page: [[Release Notes]] 