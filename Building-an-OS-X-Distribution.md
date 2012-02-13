We have moved to using [cx-freeze](http://cx-freeze.sourceforge.net/) for creating mac builds. Once cxfreeze is built and in your path, the following should do the trick:

> cxfreeze path/to/meta_form.py 

This will generate a double-clickable executable (by default in the "dist" directory of whatever directory cx_freeze is in; you can change this using --target=... (I think)). 
Hurray!


@TODO figure out R packaging...