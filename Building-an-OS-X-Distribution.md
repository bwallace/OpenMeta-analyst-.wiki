We have moved to using [cx-freeze](http://cx-freeze.sourceforge.net/) for creating mac builds. Once cxfreeze is built and in your path, the following should do the trick:

> cxfreeze path/to/meta_form.py 

Be careful to use the correct paths; for whatever reason it complains otherwise. For example, on my laptop:

> $ build/scripts-2.7/cxfreeze /Users/byronwallace/dev/OpenMeta-analyst-/meta_form.py

(From $HOME). 

This will generate a double-clickable executable (by default in the "dist" directory of whatever directory cx_freeze is in; you can change this using --target=... (I think)). 
Hurray!

There's also the issue of setting a pointer to (our) R distribution. This can be done using cx-freeze's initscript argument, as follows

> byronwallace$ build/scripts-2.7/cxfreeze /Users/byronwallace/dev/OpenMeta-analyst-/meta_form.py --init-script=/Users/byronwallace/dev/OpenMeta-analyst-/open_meta_mac.py 

This tells cx_freeze to run open_meta_mac first -- this script sets the R_HOME variable accordingly. 