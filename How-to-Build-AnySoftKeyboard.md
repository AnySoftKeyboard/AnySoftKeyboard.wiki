# Development Environment
Follow the installation process as described by Google [here](http://developer.android.com/sdk/installing.html), and install the SDK, NDK, Eclipse and ADT for Eclipse!

# Forking
Forking allows you to work on your own copy of the code, and share back, if you wish (please do).  
Read more about forking [here](http://help.github.com/fork-a-repo/)  

Fork these repositories:  
* AnySoftKeyboard tools from here: https://github.com/AnySoftKeyboard/AnySoftKeyboardTools
* AnySoftKeyboard API from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard-API
* AnySoftKeyboard main code from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard

Then clone your repositories:  
`git clone git://github.com/[your git username]/AnySoftKeyboardTools.git`  
`git clone git://github.com/[your git username]/AnySoftKeyboard-API.git`  
`git clone git://github.com/[your git username]/AnySoftKeyboard.git`  

Make sure they are stored under the same parent folder, e.g., _workspace/AnySoftKeyboard/_, _workspace/AnySoftKeyboard-API/_ and _workspace/AnySoftKeyboardTools/_.  

After cloning, don't forget to add an _upstream_ remote for each of the repositories (in the repository folder):  
`git remote add upstream git://github.com/AnySoftKeyboard/AnySoftKeyboardTools.git`  
`git remote add upstream git://github.com/AnySoftKeyboard/AnySoftKeyboard-API.git`  
`git remote add upstream git://github.com/AnySoftKeyboard/AnySoftKeyboard.git`  
And don't forget to fetch from time to time, to keep your repository up-to-date:  
`git fetch upstream`  

# Building
## Preparing for build
You'll need to first ready the build scripts to your system: under _AnySoftKeyboard/_ and _AnySoftKeyboard-API/_ run (from shell):  
`android update project -p .`  
This will create some local files which point the script to the SDK path and more.
## Building
You can build AnySoftKeyboard either using _ant_, under the _AnySoftKeyboard_ folder run (from shell):  
`ant release`  
or  
`ant debug`  

## Install APK on device
AnySoftKeyboard runs on any Android device with OS version 1.5 or higher.  
`ant installr` (release)  
or  
`ant installd` (debug)  

# Import into Eclipse
Open Eclipse, and import the projects using the "Existing Projects into Workspace" option.