# Vive HMDs
In order to use a Vive Head Mounted Display (HMD), the installation of the SteamVR runtime is required. This should always be on the latest version, so that no unwanted side effects occur when using OpenXR.

## General Unity settings
After the necessary packages (OpenXR etc.) have been installed, the following settings must be made in Unity under _"Project Settings"_:
- XR Plug-in Management
    - Interaction Profiles
        - _"Eye Gaze Interaction Profile"_
        - _"HTC Vive Controller Profile"_
    - OpenXR Feature Groups
        - Runtime Debugger = _"True"_

![image](https://user-images.githubusercontent.com/57088396/164176840-f53c8e03-e5fa-4287-9704-50040ac7c7d6.png)
*A snapshot of the OpenXR plugin settings for Vive HMDs*

## General SteamVR runtime settings
In general, the _"Current OpenXR runtime environment"_ setting in the SteamVR runtime developer settings does not need to be done. Unless you are using multiple different HMDs on one system, such as Ocolus 2 or Vive Pro 2, etc. If a HMD other than Vive has been used, when using a Vive HMD, this setting must be reset to _"SteamVR"_.

![image](https://user-images.githubusercontent.com/57088396/164177048-9d90148b-22e6-41db-a337-8ddc69a28efa.png)
*SteamVR Developer Settings with SteamVR as OpenXR Runtime Environment*

## Vive Pro and Vive Pro 2
Once the General Settings and Special Settings have been performed in Unity and SteamVR, these HMDs can be used with the OpenXR without any further effort.

## Vive Pro Eye
The Vive Pro Eye also requires another installation and some special settings. To use the eye tracking feature, the SRanipal runtime is required. This can be downloaded from the following link:
- https://developer-express.vive.com/resources/vive-sense/eye-and-facial-tracking-sdk/

Then the special settings can be made if they are not automatically activated. These are the following settings:
- SRanipal runtime must be started
- Enable EyeTracking (in SteamVR dashboard).
- Perform calibration (in SteamVR dashboard).

Calibration must be performed per user to enable Precise Tracking. See the following link for a more detailed description:
- https://developer.vive.com/us/support/sdk/category_howto/how-to-calibrate-eye-tracking.html

# Oculus HMDs
Oculus HMDs required the installation of the Oculus app. This should always be on the latest version, so that no unwanted side effects occur when using OpenXR.

## General Unity settings
After the necessary packages (OpenXR etc.) have been installed, the following settings must be made in Unity under "Project Settings":
- XR Plug-in Management
    - Interaction Profiles (Mono-Runtime)
        - _"Eye Gaze Interaction Profile"_
        - _"Oculus Touch Controller Profile"_
    - OpenXR Feature Groups (Mono-Runtime)
        - Runtime Debugger = _"True"_
    - Interaction Profiles (Android-Runtime)
        - _"Oculus Touch Controller Profile"_
    - OpenXR Feature Groups (Android-Runtime)
        - Oculus Quest Support = _"True"_
        - Runtime Debugger = _"True"_

![image](https://user-images.githubusercontent.com/57088396/164177815-3f9fe38a-7205-4cad-9c90-2bccf14db1c7.png)
*Mono Runtime settings*

![image](https://user-images.githubusercontent.com/57088396/164177919-a1eb4d2d-8b52-42c6-8e2d-0a47076e7f00.png)
*Android Runtime settings*

If debugging with Unity is required, the HMD must be paired with a USB link cable.

## Oculus quest 2
To use an Oculus HMD, the OpenXR runtime must be set to _“Set Oculus as active“_ in the _"General"_ Settings of the Oculus app. This also decouples any connections to other VR HMD runtimes, such as Steam VR.

![image](https://user-images.githubusercontent.com/57088396/164178078-d0256920-050a-4826-88d4-f9c17df597ff.png)
*Set Oculus as active*