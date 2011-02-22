To build a Windows binary, we're using Py2exe. The nearest equivalent for mac is py2app. However, I could not get a build going with py2app, presumably because of complications caused by PyQt. A consultation of the Internet seems many people have run into this. Fortunately, PyInstaller seems to work beautifully (see: http://tech.xster.net/tips/deploy-pyqt-applications-on-mac-os-x-with-pyinstaller/). 


```python
svn co http://svn.pyinstaller.org/trunk ~/PyInstaller
cd ~/PyInstaller
python Configure.py
python Makespec.py --onefile [path to OpenMeta]/meta_form.py
python Build.py meta_form/meta_form.spec
```


This will generate a double-clickable executable. Hurray!