# Development Environment
Follow the installation process as described by Google [here](http://developer.android.com/sdk/installing.html), and install the SDK, NDK, Eclipse and ADT for Eclipse!

# Forking
## At GitHub
Forking allows you to work on your own copy of the code, and share back, if you wish (please do).  
Read more about forking [here](http://help.github.com/fork-a-repo/)  

Fork these repositories:  
* AnySoftKeyboard tools from here: https://github.com/AnySoftKeyboard/AnySoftKeyboardTools
* AnySoftKeyboard API from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard-API
* AnySoftKeyboard main code from here: https://github.com/AnySoftKeyboard/AnySoftKeyboard

## At your development machine
Download the helper script from [here](https://raw.github.com/AnySoftKeyboard/AnySoftKeyboardTools/master/GitStuff/ready_ask.sh)  
`wget https://raw.github.com/AnySoftKeyboard/AnySoftKeyboardTools/master/GitStuff/ready_ask.sh -O ready_ask.sh`  
or (if wget does not work for you)
`curl -s -O https://raw.github.com/AnySoftKeyboard/AnySoftKeyboardTools/master/GitStuff/ready_ask.sh`
And save it to your workspace folder. Make it executable:  
`chmod +x ready_ask.sh`  
Run the script, and use your github username as the first parameter (for the example, lets say your username is thedude):  
`./ready_ask.sh thedude`  
The script will clone your forks, add the required origin and upstream git remotes, and create links to additional helper scripts (to push, pull and fetch for all your AnySoftKeyboard repositories).  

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