1. [[Can I run KSP DarkMultiPlayer on Ubuntu/Debian|FAQ#Can I run KSP DarkMultiPlayer on Ubuntu/Debian]]
2. [[Synchronizing resourcemaps between players|FAQ#Synchronizing resourcemaps between players]]

# Can I run KSP DarkMultiPlayer on Ubuntu/Debian

Short answer: Yes you can.<br>
Long answer: Yes, but you will need to install Mono (http://www.mono-project.com/docs/getting-started/install/linux/)

Mono is the linux .net framework that is required to run applications developed in .net. For installation instructions you can follow the wiki-page here intended for the RasPi (https://github.com/godarklight/DarkMultiPlayer/wiki/RasPi-Install)


# Synchronizing resourcemaps between players

Basically what works (but not perfect) is symlinking the files

Collect the files you want shared among players in a common spot.<br>
_I recommend Initial so new players get a sort of up to date version till you symlink them in the group_

## Windows Method
Goto the folder you keep all your copies you want shared<br>
Shift+Rightclick the folder and 'open an command window here'<br>
(mklink /h [sourcefile] [destinationfile])

_So if your in DMPServer\Universe\Scenarios\Initial it would be something like:_<br>
mklink /h ResourceScenario.txt ..\Username\ResourceScenario.txt<br>
do this for all the users

_File can't exist in destination or it will throw an error_<br>
**/H is very important, dmpserver may crash if you forget !**

**Important to note:**<br>
_This is not flawless, if multiple people are working on scanning you may lose some progress but scenarios are saved every 30 seconds, just fear they are only read on login._

_You can do this while the server runs, but progress loss may occur,
it's recommended to only link offline players while it runs_