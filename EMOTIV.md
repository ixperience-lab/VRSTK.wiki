The Virtual Reality Scientific Toolkit offers with the [Emotiv Epoc X 14-Channel EEG Head](https://www.emotiv.com/epoc-x/) another possibility to collect biofeedback data. This requires the software [EMOTIV Launcher](https://www.emotiv.com/emotiv-launcher/) provided by [Emotiv](https://www.emotiv.com/) as well as the corresponding Cortex service. Access to the data is then given with the [Emotiv Unity Plugin](https://github.com/Emotiv/unity-plugin).

# Emotiv Unity plugin
Some steps have to be followed for the installation of the plugin:
- The plugin must be downloaded from [Github](https://github.com/Emotiv/unity-plugin)
- The "./Src" folder must be copied into the "./Assets/Emotiv/" folder
- The attached ZIP file in the Emotiv folder must then be unpacked and override some files
- ClientId and ClientSecret must be specified in the file "./Assets/VRSTK/Scripts/VRIntegration/CortexAppConfig.cs"

After these steps, the EmotivBrainComputerInterfaceTracker.prefab can be used. But not only the prefab, also the corresponding example scene.

## Emotiv Account
To use the headset and the applications, an account from Emotiv is required, which can then be used to create a ClientId and a ClientSecret.

## First Run
When using the plug-in for the first time, please note that access to the Cortex service should be granted by the EMOTIV launcher.

## Note
It makes sense to use the [Emotiv documentation](https://emotiv.gitbook.io/cortex-api/) when problems arise.

# Electroencephalography (EEG)
With the use of the prefab, different streams can be activated with the use checkboxes in the Inpector view, which then send evaluated and, if available, raw EEG data. It is also possible to query the status of the headset. The individual streams are sent in different cycles, because some of tem must first be evaluated or preprocessed.

# VRSTK Emotiv Package
In order to use the described features in VRSTK, the Unity package provided by VRSTK must be installed, as with all other plugins and extensions. This can be found in the [VRSTK package file](https://github.com/ixperience-lab/VRSTK/releases) under the "./Extensions" folder and is called EMotivCortexTracking.unitypackage. This can be added in the Unity Editor under the "Assats" menu with the "Import Package" submenu in the "CustomPackage" dialogue.