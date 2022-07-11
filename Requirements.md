## Utilised Programs
> These are the required versions of software to run this repository.

### Wwise version 2019.2.1.7250 
> https://www.audiokinetic.com/en/ <p>
The Audio Middleware tool we will utilise to spatialise sounds in the level. 
The HVCC does not support Wwise versions after 2019.2.11. However, we had issues with this version so used the same version as AudioKinetic in the 1 minute Wwise series. (https://www.audiokinetic.com/learn/videos/ftucjYF5QX8/?course=wwise301&lesson=2&ref=Ambient_Soundscape)

### Unity Editor version 2020.3.18f1 
> https://unity.com <p>
This was to standardise versions between working locations, more modern versions of Unity should also open the project, however may encounter bugs. 

### Pure Data version 0.52-1 
> http://puredata.info <p>
An open source Visual Scripting language often used for sound. Sounds are created in PD before being converted in the HVCC.

### HVCC by Enzien Audio 
> https://github.com/enzienaudio/hvcc <p>
This is a program that allows the conversion of Pure Data Patches to Wwise plugins. It does not function with modern Wwise versions.
This requires Python 2. It must also be retargeted to the chosen Wwise SDK, refer to the HVCC docs for more information.

### Unity 3D Game Kit 
> https://github.com/Unity-Technologies/Gamekit3D <p>
A free asset on the Asset store however to allow for easier git integration we are working from the available GitHub repository for the project. 

### GitHub Desktop 
> https://desktop.github.com <p>
This allows easy editing of the repository.

### Git & Git LFS 
> https://git-scm.com <p>
Some lighting assets are larger than the 100MB GitHub limit therefore Git LFS must be installed to clone or push to repository. 

## Plugin Locations
The Plugins in this game level have been provided in both .pd format and in the built Wwise plugin format. The plugins need to be placed within specific folders in order to function within the Wwise Editor and Unity if adding your own) on your machine. The paths for these locations are provided below. (These examples are for a 64-bit Windows device, to do this for mac please refer to the HVCC documentation as this requires a couple extra steps. https://github.com/enzienaudio/hvcc/blob/master/docs/06.wwise.md)

### Wwise Authoring Plugins
> (EG C:/programfiles(x86))/Audiokinetic/wwise 2019.2.1.7250/Authoring/x64/Release/bin/plugins
You need the Wwise SDK in order to produce the plugins, they must then be placed within it.

### Wwise Source Plugins (In Unity)
> (EG C:/github)/Sound_Design_Internship_21_22/Assets/Wwise/Deployment/Plugins/Windows/x86_64/DSP/
These plugins should be placed within the Project Folder in this case the repository folder for unity to generate the sounds at runtime.