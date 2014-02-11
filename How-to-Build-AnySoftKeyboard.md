# Development Environment
Follow the installation process as described by Google [here](http://developer.android.com/sdk/installing.html), and install the SDK, NDK, Android Studio and Gradle 1.10.

# Forking
## At GitHub
Forking allows you to work on your own copy of the code, and share back, if you wish (please do).  
Read more about forking [here](http://help.github.com/fork-a-repo/)  

If you want to hack only in the keyboard project (with no changes to the API, for example), you'll need to fork just the main code from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard

# Building
## Preparing for build
You'll need to first ready the build scripts to your system: under _AnySoftKeyboard/_ run (from shell):  
`android update project -p .`  
This will create some local files which point the script to the SDK path and more.

## Building
You can build AnySoftKeyboard using _gradle_, under the _AnySoftKeyboard_ folder run (from shell):  
`gradle build`
or, if you want just the _DEBUG_ build
`gradle assembleDebug`

## Install APK on device
AnySoftKeyboard runs on any Android device with OS version 2.1 or higher.  
`gradle installRelease` (release)  
or  
`gradle installDebug` (debug)  

# Importing into _Android Studio_
Open _Android Studio_, and open *build.gradle* file using _File->Open_ menu command.
