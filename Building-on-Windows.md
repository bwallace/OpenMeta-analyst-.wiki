h1. Notes on Building for Windows

Use: python setup.py py2exe

Note that we can make the console disappear by editing the setup.py file to read:

bq. setup(windows=["meta_form.py"])

Instead of:

bq. setup(console=["meta_form.py"])

*UPDATED INSTRUCTIONS FOR BUILDING ON WINDOWS:*
* Note: Let OMADISTROOT refer to top-level build directory (i.e /dist)
# python gsetup.py py2exe --includes sip
# mkdir R_dist in /dist (i.e. the root build directory)
# Copy R 2.15 or what-have-you to from the local install to R_dist
# Copy sample_data directory to OMADISTROOT/sample_data
# Edit building_in_windows\LaunchOpenMetaAnalyst.bat appropriately
# Copy LaunchOpenMetaAnalyst.bat to OMADISTROOT
# Convert to exe with Bat To Exe Converter (v1.6 e.g. www.f2ko.de) and get set icon from images directory
