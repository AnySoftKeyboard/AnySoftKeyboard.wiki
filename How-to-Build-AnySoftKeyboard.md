# Development Environment
Follow the installation process as described by Google [here](http://developer.android.com/sdk/installing.html), and install the SDK, NDK, Eclipse and ADT for Eclipse!

# Code Cloning
## Cloning my repository
_If you prefer to fork, then skip to the next section_
You'll need to clone 3 repositories:
* AnySoftKeyboard tools from here: https://github.com/AnySoftKeyboard/AnySoftKeyboardTools
`git clone git://github.com/AnySoftKeyboard/AnySoftKeyboardTools.git`
* AnySoftKeyboard API from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard-API
`git clone git://github.com/AnySoftKeyboard/AnySoftKeyboard-API.git`
* AnySoftKeyboard main code from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard
`git clone git://github.com/AnySoftKeyboard/AnySoftKeyboard.git`

Make sure they are stored under the same parent folder, e.g., _workspace/AnySoftKeyboard/_, _workspace/AnySoftKeyboard-API/_ and _workspace/AnySoftKeyboardTools/_.

## Forking
Forking allows you to work on your own copy of the code, and share back, if you wish.  
Read more about forking [here](http://help.github.com/fork-a-repo/)  
After forking, don't forget to add an _upstream_ remote for each of the repositories:  
`git remote add upstream git://github.com/AnySoftKeyboard/AnySoftKeyboard.git`  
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