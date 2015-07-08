_Ostinato Release Process_

**This document is not useful for users of Ostinato. This is for use by the development team and acts as a formal documentation of the Release Process and a checklist.**

# Release Process #
Verify top of the tree code base compiles and works on all platforms
  * Windows
  * Linux
  * FreeBSD
  * OS X

While the code builds, update the changelog

## Source Packaging ##
  1. Bump the version number in version.pri and commit-push
  1. Create a directory $(VERSION). Create 2 subdirs inside - 'src' and 'winbin'
  1. cd $(VERSION)/src
  1. Clone the repo as ostinato-$(VERSION) - all subsequent steps will operate on this clone
  1. Modify version.pri so that the revision is hardcoded instead of using 'hg identify -i'; append a '@' at the end of the hg revision hash to identify it as a 'src pkg' revision
  1. Delete the .hg directory and .hgignore file
  1. Create ostinato-src-$(VERSION).tar.gz
  1. Delete the ostinato-$(VERSION) directory

## Windows Packaging ##
  1. Unarchive ostinato-src-$(VERSION).tar.gz
  1. Build
```shell
cd ostinato-$(VERSION)
qmake -config release
make
make install
```
  1. Download and unpack the last bin-win32 zip archive into the winbin directory and replace ostinato.exe and drone.exe
  1. Run and check the version/revision in both Ostinato and Drone
  1. Sanity test as required
  1. Empty out ostinato.ini
  1. Create archive ostinato-bin-win32-$(VERSION).zip
  1. Repeat the above build/run/test steps for all platforms viz. Linux, FreeBSD, Mac OS X

## Python-Ostinato Packaging ##
  1. Create the package (creating tar.gz directly has an issue on the build machine, so do in 2 steps)
```shell
cd ostinato-$(VERSION)/binding
python setup.py sdist --formats=tar
gzip dist/python-ostinato-$(VERSION).tar
```
  1. Test the package
```shell
pip install dist/python-ostinato-$(VERSION).tar.gz
python -m ostinato.example
```

## Linux Packaging ##
  1. Create a branch of package home:pstavirs:ostinato/ostinato - use web
  1. Checkout the branch and replace the old src tarball with new
```shell
osc co home:pstavirs:branches:home:pstavirs:ostinato
osc rm ostinato-src-$(OLD-VERSION).tar.gz
osc add ostinato-src-$(VERSION).tar.gz
```
  1. Make other spec file changes - refer last diff on OBS for the same
  1. Remove any patches previously applied (if not needed any more)
  1. Check diffs and commit
```shell
osc diff
osc commit
```
  1. Rinse and Repeat till all builds are successful

## Mac OS X Packaging ##
  1. Compile protobuf as "intel 32 bit only" (commands below unchecked)
```shell
./configure --disable-dependency-tracking
make CFLAGS="-arch i386" CPPFLAGS="-arch i386"  LDFLAGS="-arch i386"
sudo make install
```
  1. Compile QT as "intel 32 bit only"
```shell
./configure -arch x86 -cocoa
make
sudo make install
```
  1. Modify PATH (to bin directory) to use the above Qt e.g.
```shell
export PATH=/usr/local/Trolltech/Qt-4.6.3/bin:$PATH
```
  1. Download and unarchive the source package
```shell
tar zxvf ostinato-src-$(VER).tar.gz
cd ostinato-$(VER)
mkdir bin
```
  1. use PREFIX as <absolute-path-to-ostinato-$(VER)>/bin in subsequent commands
```shell
qmake -spec macx-g++ -config release PREFIX=<path> "CONFIG += ppc x86" "QMAKE_MAC_SDK = /Developer/SDKs/MacOSX10.4u.sdk"
make && make install
macdeployqt Ostinato/Ostinato.app -verbose=2
macdeployqt Ostinato/drone.app -verbose=2 -no-plugins
```
  1. Copy HOWTO-INSTALL.txt into the $(PREFIX)/Ostinato folder
  1. Create soft link to /Applications in the $(PREFIX)/Ostinato folder
  1. Create dmg
```shell
create-dmg --volname Ostinato --icon-size 96 ostinato.dmg <path-given-as-PREFIX>/Ostinato/
mv ostinato.dmg ostinato-bin-osx-universal-$(VER).dmg
```
create-dmg is available from http://www.yoursway.com/free/

## Upload the release ##
  1. Upload the source and binary packages (Windows/OSX) to BinTray (select show in downloads list)
  1. On OBS, submit the branch project to the main project and then accept it
  1. Update ChangeLog Wiki
  1. Publish the source and binary packages on BinTray

## Build the VM distros ##
  1. Wait for openSUSE\_12.1 (or whatever the base release is) packages to be published on OBS, before updating SUSEstudio
  1. On SUSEstudio, resync the home:pstavirs repository
  1. Build and Publish vDrone, Ostinato Live (all selected formats)

## Upload/Announce python-ostinato ##
  1. Go to PyPi
  1. Edit | Upload PKG\_INFO
  1. Releases | Files | Upload

## Announce the release ##
  1. Update the News Wiki page
  1. Update Project News and Breaking News on the home page
  1. Update Roadmap page - mark release as DONE
  1. Update FAQ page (if required)
  1. Update User Guide page (if required)
  1. Tweet!
  1. Post a release announcement on Ostinato mailing list
  1. Inform Ostinato maintainers

## Update PAD file ##
  1. Do a hg pull -u on the wiki repository
  1. Go to http://padbuilder.com and import PAD file from URL
```shell
http://wiki.ostinato.googlecode.com/hg/html/pad.xml
```
  1. Edit/Update PAD file -
    * Version
    * Release Date
    * Size (Bytes)
    * Direct Download URL
    * Description (optional)
  1. Commit and push the PAD file into the wiki repository
  1. Verify http://wiki.ostinato.googlecode.com/hg/html/pad.xml
  1. Update github ostupd repo PAD file from the above

## Other updates/announcements ##
  1. Send update email to softpedia editors
  1. Update qt-apps.org - Version, Win32 binary URL, Description (optional), Changelog
  1. Submit to http://opensourcetesting.org/submit_news.php

## Home Page Announcement Template ##
```
----
*Breaking News (yyyy-mm-dd): Ostinato version $(ver) released!* [http://ostinato.org/wiki/ChangeLog ChangeLog]
----
*News*: 20 Gbps using Ostinato! [http://bit.ly/hmOAuY Full Story]<br>
```
