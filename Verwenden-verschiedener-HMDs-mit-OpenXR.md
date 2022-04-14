# Vive HMDs
Um ein Vive HeadMountedDisplay (HMD) zu verwenden wird als Voraussetzung die Installation der SteamVR-Runtime benötigt. Diese Sollte immer auf der neuesten/aktuellsten Version sein, damit auch keine unerwünschten Nebeneffekte bei der Verwendung mit OpenXR auftreten. 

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
Wenn die Allgemeinen Einstellungen und speziellen Einstellungen in Unity und SteamVR durchgeführt wurden, können diese HMDs ohne weiteren Aufwand mit der OpenXR verwendet werden.

## Vive Pro Eye
Die Vive Pro Eye benötigt noch zusätzlich eine weitere Installation und einige spezielle Einstellungen. Um die Eye-Tracking-Funktion zu verwenden wird die SRanipal-Runtime benötigt diese kann unter dem folgenden Link runtergeladen werden:
- https://developer-express.vive.com/resources/vive-sense/eye-and-facial-tracking-sdk/

Anschließend können die speziellen Einstellungen vorgenommen werden, wenn diese nicht automatisch aktiviert werden. Diese sind die folgenden Einstellungen:
- SRanipal-Runtime muss gestartet werden
- EyeTracking aktivieren (in SteamVR-Dashboard)
- Kalibrierung durchführen (in SteamVR-Dashboard)

Die Kalibrierung muss pro Anwender durchgeführt werden, damit ein Präzises Tracking ermöglicht werden kann. Auf dem folgenden Link wird dies detaillierter Beschrieben:
- https://developer.vive.com/us/support/sdk/category_howto/how-to-calibrate-eye-tracking.html

# Oculus HMDs
Oculus HMDs benötigten die Installation der Oculus-App. Diese Sollte immer auf der neuesten/aktuellsten Version sein, damit auch keine unerwünschten Nebeneffekte bei der Verwendung mit OpenXR auftreten. 

## Allgemeine Unity-Einstellungen
Nach dem die notwendigen Pakete (OpenXR usw.) installiert worden sind, müssen in Unity unter _"Project Settings"_ die folgenden Einstellungen vorgenommen werden:
- XR Plug-in Management
    - Interaction Profiles (Mono-Runtime)
        - _"Eye Gaze Interaction Profile"_
        - _"Oculus Touch Controller Profile"_
    - OpenXR Feature Groups (Mono-Runtime)
        - Runtime Debugger = _"True"_
    - Interaction Profiles (Android-Runtime)
        - _"Eye Gaze Interaction Profile"_
        - _"Oculus Touch Controller Profile"_
    - OpenXR Feature Groups (Android-Runtime)
        - Runtime Debugger = _"True"_

Falls Debugging mit Unity benötigt wird muss das HMD mit einem USB-Link-Kabel gekoppelt werden.

## Oculus quest 2
Für das verwenden eines Oculus HMDs muss in der Oculus-App in den -"General"_-Settings die OpenXR-Runtime auf Oculus gesetzt werden. Dies entkoppelt auch jedweilige Verbindungen zu anderen VR-HMD-Runtimes, wie z.B. Steam-VR.

![grafik](https://user-images.githubusercontent.com/57088396/163336746-0f05bfa9-916d-40f4-b649-0461d55da64f.png)
*OpenXR-Rutime auf Oculus setzen*