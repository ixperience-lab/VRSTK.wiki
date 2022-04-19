# Vive HMDs
Um ein Vive HeadMountedDisplay (HMD) zu verwenden wird als Voraussetzung die Installation der SteamVR-Runtime benötigt. Diese sollte immer auf der neuesten/aktuellen Version sein, damit auch keine unerwünschten Nebeneffekte bei der Verwendung mit OpenXR auftreten. 

## Allgemeine Unity-Einstellungen
Nach dem die notwendigen Pakete (OpenXR usw.) installiert worden sind, müssen in Unity unter _"Project Settings"_ die folgenden Einstellungen vorgenommen werden:
- XR Plug-in Management
    - Interaction Profiles
        - _"Eye Gaze Interaction Profile"_
        - _"HTC Vive Controller Profile"_
    - OpenXR Feature Groups
        - Runtime Debugger = _"True"_

![image](https://user-images.githubusercontent.com/57088396/163229090-68c151b3-98de-4d63-9ab2-4e43f9eb7cfe.png)
*Ein Ausschnitt aus den OpenXR-Plugin-Einstellungen für Vive HMDs* 

## Allgemeine SteamVR-Runtime-Einstellungen
Im Allgemeinen muss die Einstellung der _"Aktuelle OpenXR-Laufzeitumgebung"_ in den Entwickler-Einstellungen der SteamVR-Runtime nicht durchgeführt werden. Es sei denn, man verwendet mehrere unterschiedliche HMDs auf einem System, wie z.B. Ocolus 2 oder Vive Pro 2 usw. Sollte ein anderes HMD außer als Vive verwendet worden sein, so muss bei der Verwendung eines Vive HMDs diese Einstellung zurückgesetzt werden auf _"SteamVR"_.

![image](https://user-images.githubusercontent.com/57088396/163230264-c77a56c1-ac2c-4116-b43d-ffa962f39019.png)
*SteamVR-Entwickler-Einstellungen mit SteamVR als OpenXR-Laufzeitumgebung*

## Vive Pro und Vive Pro 2
Wenn die Allgemeinen Einstellungen und Speziellen Einstellungen in Unity und SteamVR durchgeführt wurden, können diese HMDs ohne weiteren Aufwand mit der OpenXR verwendet werden.

## Vive Pro Eye
Die Vive Pro Eye benötigt noch zusätzlich eine weitere Installation und einige spezielle Einstellungen. Um die Eye-Tracking-Funktion zu verwenden, wird die SRanipal-Runtime benötigt. Diese kann unter dem folgenden Link runtergeladen werden:
- https://developer-express.vive.com/resources/vive-sense/eye-and-facial-tracking-sdk/

Anschließend können die speziellen Einstellungen vorgenommen werden, wenn diese nicht automatisch aktiviert werden. Diese sind die folgenden Einstellungen:
- SRanipal-Runtime muss gestartet werden
- EyeTracking aktivieren (in SteamVR-Dashboard)
- Kalibrierung durchführen (in SteamVR-Dashboard)

Die Kalibrierung muss pro Anwender durchgeführt werden, damit ein Präzises Tracking ermöglicht werden kann. Auf dem folgenden Link wird dies detaillierter Beschrieben:
- https://developer.vive.com/us/support/sdk/category_howto/how-to-calibrate-eye-tracking.html

# Oculus HMDs
Oculus HMDs benötigten die Installation der Oculus-App. Diese sollte immer auf der neuesten/aktuellen Version sein, damit auch keine unerwünschten Nebeneffekte bei der Verwendung mit OpenXR auftreten. 

## Allgemeine Unity-Einstellungen
Nach dem die notwendigen Pakete (OpenXR usw.) installiert worden sind, müssen in Unity unter _"Project Settings"_ die folgenden Einstellungen vorgenommen werden:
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

![image](https://user-images.githubusercontent.com/57088396/163973940-33d411cc-c038-4923-b00c-3210c5e8c400.png)
*Mono-Runtime Einstellungen*

![image](https://user-images.githubusercontent.com/57088396/163974005-b286b691-408f-4339-9466-9132a18e5c83.png)
*Android-Runtime Einstellungen*

Falls Debugging mit Unity benötigt wird muss das HMD mit einem USB-Link-Kabel gekoppelt werden.

## Oculus quest 2
Für das verwenden eines Oculus HMDs muss in der Oculus-App in den _"Allgemein"_-Einstellugnen, die OpenXR-Runtime auf _"Oculus als "Aktive" festlegen"_ gesetzt werden. Dies entkoppelt auch jeweilige Verbindungen zu anderen VR-HMD-Runtimes, wie z.B. Steam-VR.

![image](https://user-images.githubusercontent.com/57088396/163974348-ec68d545-9ab0-4670-8956-80990a0a8201.png)
*Oculus-App Allgemein-Einstellungen*

![image](https://user-images.githubusercontent.com/57088396/163974411-9f87238a-20b2-4e7d-a355-1359c8d64128.png)
*Oculus als "Aktiv" festgelegt*