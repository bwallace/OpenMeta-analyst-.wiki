h1. Misc. Notes.


h1. On encoding strings:

Note that QT houses strings as QtString objects. You should decode these as follows:

bq. unicode(form.outcome_name_le.text().toUtf8(), "utf-8")


h1. Setting breakpoints within QT

bq. pyqtRemoveInputHook()
pdb.set_trace() 

h1. 'Building' the UI

(This note only pertains to the main window, currently meta.ui). 

We've written a custom QTTableView component, by sub-classing the default the QTTableView class. The main ui needs to be informed of this, or else uses the default QTTableView (this will fail). Here's how to do this. First, generate the ui_meta.py in the standard way.

bq. > pyuic4.bat meta.ui -o ui_meta.py

Now open up the generated ui_meta.py (I know, I know, you shouldn't have to edit this directly; but it was the path of least resistance). First, add the following at the top of the module (after the "from PyQt4..." line):

bq. import ma_data_table_view

Now, replace

bq. self.tableView = QtGui.QTableView(self.nav_frame)

With:

bq. self.tableView = ma_data_table_view.MADataTable(self.nav_frame)

*you must also do this for results_window.py: we've subclassed QTextEdit to produce console-like behavior*

import qconsole
...
#self.psuedo_console = QtGui.QTextEdit(self.splitter)
self.psuedo_console = qconsole.QConsole(self.splitter)

h1. Clear all variables in R (because I always forget how)

bq. >  rm(list=ls(all=TRUE)) 