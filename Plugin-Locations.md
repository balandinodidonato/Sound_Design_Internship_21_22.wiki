## Plugin Activation
The Plugins in this game level have been provided in both .pd format and in the built Wwise plugin format. The plugins need to be placed within specific folders in order to function within the Wwise Editor and Unity if adding your own) on your machine. The paths for these locations are provided below. (These examples are for a 64-bit Windows device, to do this for mac please refer to the HVCC documentation as this requires a couple extra steps. https://github.com/enzienaudio/hvcc/blob/master/docs/06.wwise.md)

### Wwise Authoring Plugins
You need the Wwise SDK in order to produce the plugins, they must then be placed within it.
> (EG C:/programfiles(x86))/Audiokinetic/wwise 2019.2.1.7250/Authoring/x64/Release/bin/plugins


### Wwise Source Plugins (In Unity)
These plugins should be placed within the Project Folder in this case the repository folder for unity to generate the sounds at runtime.
> (EG C:/github)/Sound_Design_Internship_21_22/Assets/Wwise/Deployment/Plugins/Windows/x86_64/DSP/
