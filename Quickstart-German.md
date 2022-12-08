### Installation
Stellen Sie vor der Installation des Toolkits sicher, dass die folgenden Unity-Packages installiert sind:
- OpenXR Plugin min. Version 1.3.1
- Input System min. Version 1.3.0
- XR Plugin Management min. Version 4.2.x
- XR Interaction Toolkit min. Version 2.2.0

Daraufhin setzen Sie in den Project-Settings, die folgenden Eigenschaften:
- Player
    - Other Settings
        - Api Compatibility Level* = _„.NET 4.x“_
    - XR Plug-in Management
        - OpenXR = _„True“_
            - Interaction Profiles
                - _Eye Gaze Interaction Profile_
                - _{Verwendetes-HMD} Controller Profile_
            - OpenXR Feature Groups
                - Runtime Debugger = _„True“_

![image](https://user-images.githubusercontent.com/57088396/163157653-5ff6ad8c-36e8-4514-a170-d6fffbc79bb5.png)
*Beispiel einer möglichen OpenXR-Plugin Einstellung*

Anschließend importieren Sie das VRSTK-Unity-Package, indem Sie im Asset-Browser _„Import Package“_ wählen und hier das VRSTK-Unity-Package auswählen. Das VRSTK-Unity-Package enthält nur die Basisimplementierungen wie z.B. Tracking, Playback usw. Um andere Funktionalitäten zu verwenden wie EyeTracking, EMotiv-Cortex oder Multiplayer müssen die Subpackages importiert werden. Somit besteht das VRSTK und seinen Plugins aus den folgenden Packages:

- VRSTK
    - Plugins
        - EyeTracking
        - EMotivCortex
        - VRSTK_Multiplayer

### VRSTK-Einstellungen
Nach dem Package-Import finden Sie in Ihrem Projekt den _„VRSTK“_ Ordner, in welchem sich Skripte, Presets, ActionAssets und Prefabs befinden, die Sie für verschiedene Funktionen nutzen können. Um die Controller eines HMDs mit OpenXR zu verwenden, wurden eigens dafür Preset angelegt, diese müssen nach dem Import aktiviert werden. Zu finden sind Sie in dem folgendem Assets-Ordner _„VRSTK/Scripts/VRIntegreation“_. Es wurde sowohl für den Rechten- als auch für den Linken-Controller eins angelegt, mit den folgenden Bezeichnungen:

- LeftController
- RightController

Hinzugefügt und aktiviert werden Sie, indem man im Inspektor auf _„Add to ActionBasedController default“_ klickt.

![image](https://user-images.githubusercontent.com/57088396/163158432-ddbcec5e-be7f-4431-adaa-291dbb80e2bc.png)
*Ausschnitt des LeftContorller-Presets*

Danach werden die Presets in dem _„Preset Manager“_ unter _„Project Settings“_ aktiviert, in dem die Namen der Preset eingetragen werden.

![image](https://user-images.githubusercontent.com/57088396/163158894-7154b075-d1db-491e-a148-d7a3bcae144f.png)
*Ausschnitt des Preset Manager*

Für eine Demonstration der Fähigkeiten des Toolkits können Sie den Ordner _„Scenes“_ betrachten, in welcher sich beispielhafte Anwendung befinden. 

![image](https://user-images.githubusercontent.com/57088396/163159174-a84da3d5-7491-4daf-8f66-1d1d6619bf84.png)
*VRSTK-Verzeichnisstruktur*

Das Basispacket beinhaltet die folgenden Szenen:
- Basic
    - Für den Einstig ins OpenXR
- GazeTracking
    - Als Beispiel für Tracking von Blickrichtung
- LocomotionTracking
    - Als Beispiel für Bewegungen und Tracking von Bewegungen

### Einstellungen für das Persistieren der Trackingdaten
Nachdem Sie das Package importiert haben und alle nötigen Voraussetzungen vorgenommen haben, sollten Sie zunächst die Einstellungen des Toolkits an Ihre Bedürfnisse anpassen. Die Einstellungen sind im Resources-Ordner unter dem Namen _„Settings“_ zu finden. Hier können Sie verschiedene Einstellungen, wie den Speicherort für die generierten JSON-Dateien, auswählen. Falls keine Änderungen der Einstellung vorgenommen werden, so haben die Einstellungen wie zum Beispiel, _„Json Path“_ einen Default wert. Viele Interface Elemente sind mit Tooltips ausgestattet, die weitere Informationen zu deren Funktion bieten. Hierzu können Sie einfach die Maus über das entsprechende Element halten.

![image](https://user-images.githubusercontent.com/57088396/163159489-6c0ac807-7102-4ca2-bd7f-e7fb04111dc4.png)
*Settings mit Standardeinstellungen*

### Testcontroller
Der Testcontroller dient der Steuerung des Experiments. Über ihn lassen sich während des Experiments Daten eingeben und Funktionen ausführen. Er ist für den Probanden in VR nicht sichtbar, sondern wird nur dem Testleiter auf dem Bildschirm angezeigt. Um den Testcontroller zu erstellen, ziehen Sie ihn aus dem Prefabs-Menü in die Szene. Klicken Sie anschließend im Inspektor auf _„Add Stage“_, um einen ersten Experimentabschnitt hinzuzufügen.

![Testcontrollers-Inspektor-View](https://user-images.githubusercontent.com/57088396/163159632-a9698281-ee43-42e0-8bd7-d1ada112d7a4.png)
*Ein Ausschnitt einer Test-Controller-Inspektor-View*

![Testcontrollers](https://user-images.githubusercontent.com/59827885/125065922-b3300000-e0b2-11eb-97b1-a7bbde06b5f7.jpg)
*Beispiel eines Testcontrollers*

### Teststages
Über Abschnitte bzw. Stages definiert sich der Aufbau des Experiments, auch in der automatisch generierten JSON-Datei. Für diesen Abschnitt können Sie, erneut über den Inspektor, Properties hinzufügen. Dabei handelt es sich um Eingabefelder, die zum Zeitpunkt des Experiments dazu genutzt werden können, Daten, wie zum Beispiel den Namen eines Probanden, einzugeben. Es gibt zwei Arten von Properties, einmal Start-Properties, die vor dem Start einer Stage verwendet werden und einmal Running-Properties, die währen der Ausführung des Stages verwendet werden können. Außerdem können im Inspektor Buttons erstellt werden, welche beliebige Funktionen ausführen können.

![image](https://user-images.githubusercontent.com/57088396/163160495-03da8f17-973a-4864-9e36-9bd4ac411113.png)
*Ein Ausschnitt eines Teststages*

### Tracking
Über die Tracking Funktion können beliebige Variablen von Objekten aufgezeichnet und in einer JSON-Datei gespeichert werden. Bevor Sie die Tracking-Funktion verwenden, ziehen Sie bitte das _„TrackedObjects“_ Prefab in die Szene. Um Variablen eines Objektes aufzuzeichnen, öffnen Sie zunächst das Tracking-Interface über _„Window/VRSTK/Track Object“_. Das Tracking Interface zeigt immer die Komponenten des aktuell in der Szene angewählten Objektes an. Wird eine Komponente ausgewählt, können zu dieser Komponente gehörende, öffentliche Variablen ausgewählt werden.

![image](https://user-images.githubusercontent.com/57088396/163160844-7618b254-4861-4b8a-b8bc-084e94a31437.png)
*Das Tracking Interface*

Nach einem Klick auf _„Create Tracker“_ erhält das Objekt ein Skript, welches die gewählten Variablen aufzeichnet. Im Inspektor kann ein Intervall eingestellt werden, in dem die Aufzeichnung erfolgt. Damit das Event im definierten Intervall abgesendet wird, setzen Sie außerdem _„Timed Interval“_ auf True. Das Event kann ebenfalls manuell über einen Aufruf der Deploy-Funktion des Eventsender Skriptes abgesendet werden.

### Definition eigener Events
Neben automatisch generierten Tracker-Events können Sie auch eigene Events erstellen, welche zum Beispiel ausgelöst werden können, wenn ein bestimmter Gegenstand in der Szene aufgehoben wird. Diese Events können beliebige Attribute enthalten. Ein eigenes Event können Sie über das Kontextmenü im _„Project“_ Fenster von Unity über die Punkte _„Create/VRSTK/Event“_ definieren. Wählen Sie dieses Event aus, um Parameter zu definieren. Bei jedem Parameter können Sie den Namen sowie einen Datentyp aus einer Liste von kompatiblen Datentypen auswählen.

![image](https://user-images.githubusercontent.com/57088396/163161776-ce6771cf-d907-4ae9-b98d-3dab13d30c8d.png)
*Definition eines Events*

Um dieses Event zu versenden, wird eine _„EventSender“_ Komponente auf einem GameObject benötigt. Legen Sie hier das erstellte Event als _„EventBase“_ fest. Um einem Eventattribut während des Testablaufs einen Wert zuzuteilen, können Sie _„SetEventValue“_ aufrufen. Die Funktion wird anschließend über _„Deploy“_ dem _"EventReceiver"_ zur Speicherung übergeben.

### Wiedergabe eines Experimentes
Es ist möglich, den Ablauf eines Experimentes wiederherzustellen, um ihn erneut in der Unity Szene betrachten zu können. Hierfür werden die Daten von Tracker-Events genutzt, um sämtliche getrackten Variablen wieder auf den Wert eines bestimmten Zeitpunktes zu setzen. Um das Wiedergabe-Interface zu öffnen, wählen Sie den Menüpunkt _„Window/VRSTK/JSON Playback“_. Wenn das Playback-Fenster geöffnet ist und im Vordergrund liegt, startet der Wiedergabemodus, sobald Sie die Unity-Szene starten. Hier müssen Sie zunächst eine JSON-Datei auswählen, aus der Sie einen Ablauf wiederherstellen möchten. Haben Sie eine Datei ausgewählt, können Sie über die Steuerungselemente die Stage und den Zeitpunkt auswählen, den sie wiederherstellen möchten. Es ist ebenfalls möglich, den Ablauf einer Stage in Echtzeit abzuspielen.

![image](https://user-images.githubusercontent.com/57088396/163162979-e15feac1-6865-44e8-80fc-b47bd200bcff.png)
*PlaybackEditor mit einer Beispielaufnahme, die eine Aufnahmelänge von ~37 Sekunden beträgt*

### Einbau externer Geräte
Das Toolkit bietet die Klasse _„ReceiveSerial“_, welche es ermöglicht, Daten über eine serielle Schnittstelle von einem externen Gerät auszulesen. Hierfür legen Sie das Skript auf ein beliebiges GameObject und geben den gewünschten Port und die BAUD-Rate an. In _„CurrentValue“_ befindet sich dann die zuletzt ausgelesene Line, welche z.B. über ein Tracker-Event aufgezeichnet werden kann.

![image](https://user-images.githubusercontent.com/57088396/163163568-afee38f8-539c-4eee-8cb0-f6fe16f2299d.png)
*ReceiveSerial Beispielausschnitt*

### Datenverarbeitung und Visualisierungen
Das Toolkit erstellt automatisch JSON-Dateien, welche alle aufgezeichneten Informationen enthalten. Diese können in verschiedener Statistiksoftware verwendet werden, um die Daten zu analysieren. Im Toolkit enthalten sind einige Funktionen, die die Weiterverarbeitung der Daten mit der Statistiksprache R vereinfachen sollen. Das R-Projekt befindet sich im Verzeichnis _"VRSTK\RTools"_. Mit Hilfe der Funktionen

**SaveFilesToWorkspace** lässt sich ein ganzer Ordner von JSON-Dateien in R importieren. Die Dateien werden zu einer Listenvariable konvertiert. Beispielhaft befinden sich außerdem zwei Visualisierungsskripte im Ordner.

**CreatePositionalHeatmap** erstellt eine Top-Down Heatmap von einem getrackten Objekt, welche anzeigt, an welchen Positionen sich ein Objekt wie lange in der Szene befunden hat. 

![Img__4_](https://user-images.githubusercontent.com/59827885/125066207-03a75d80-e0b3-11eb-801e-f8cc8fc53abc.png)
*Beispiel einer generierten Heatmap*

**CreateObjectLookGraph** verwendet Daten des _„ObjectLook“_ Standardevents, um ein Balkendiagramm zu erstellen, welches zeigt, wie lange welche Objekte vom Probanden betrachtet wurden.

![Img__5_](https://user-images.githubusercontent.com/59827885/125066224-086c1180-e0b3-11eb-9af8-246cd6967e49.png)
*Beispiel eines generierten Balkendiagramms*


### Eye Tracking
Das VRSTK unterstützt das Eye-Tracking der HTC Vive Pro Eye. Diese benötigt die SRanipal Runtime (siehe Abschnitt "Installation") sowie eine individuelle Kalibrierung über das Hauptmenü des HMD (SteamVR Dashboard)
Anleitung für die Kalibrierung: 
https://developer.vive.com/us/support/sdk/category_howto/how-to-calibrate-eye-tracking.html

Die Projekt-Option _„QueriesHitBackfaces“_ muss wie im folgenden Bild dargestellt, aktiviert werden.

![QueriesHitBackfacesOption](https://user-images.githubusercontent.com/59827885/125066246-0efa8900-e0b3-11eb-928d-a2fbd8abdcaf.png)
*QueriesHitBackfaces-Option*

#### XROriginEye-Prefab
Das XROriginEye-Prefab beinhaltet sowohl das Eye-Tracking als auch das Tracking der angeschauten Objekte. 

![image](https://user-images.githubusercontent.com/57088396/163163863-c59e77d3-2635-4151-9d9b-3b0362f715bc.png)

![image](https://user-images.githubusercontent.com/57088396/163163893-06479546-7995-4f5f-902b-e0938db633ba.png)

Weitere Optionen sind:
- LookEvent
    - EyeLookAtObject-Event für das Senden der getrackten Informationen (wird für Collider- und Objekt-Tracking verwendet).
- Debug Eye Tracking Position
    - Zeichnet eine Geradensegment in die Richtung, in die ein Auge gerade schaut.
- Eye Hitpoint
    - Gibt die aktuelle Position vom getracktem Blick, der mittels eines Strahls einen Collider berührt. Ist also die Berührungspositions eines Colliders. 
- Eye Direction
    - Die getrackte Blickrichtung eines Auges
- Valid Tracking
    - Gibt an, ob ein Tracking funktioniert hat "true" oder "false".


#### Gaze Tracking
Für HMDs ohne Eye-Tracking Funktionalität ist eine Gaze Tracking Option vorhanden. Dazu muss die Standardkamera durch das XROrigin-Prefab ersetzt werden. 

![image](https://user-images.githubusercontent.com/57088396/163164075-d0e3c534-434b-469d-89f5-2c8aa2d3ef70.png)

![image](https://user-images.githubusercontent.com/57088396/163164104-f5e36611-2c82-47ec-b25d-11f9d22bea2f.png)

#### Hinweis: Installation/SDK/Plugin

- Die Installation und das SDK von SRanipal werden im Unterverzeichnis ".\\Software\\EyeTrackingExtension\\" hinterlegt
    - ".\\" Root-Verzeichnis vom VRSTK-Repository
    - Version 1.3.1.0
    - URL zum Download (HTC Account muss vorhanden sein): https://hub.vive.com/en-US/download

### Multiplayer

1. Installieren Sie die erforderlichen Multiplayer Pakete:
    - [Networking with Mirror](https://assetstore.unity.com/packages/tools/network/mirror-129321)
    - [Avatars via ReadyPlayerMe](https://docs.readyplayer.me/ready-player-me/integration-guides/unity-sdk/unity-sdk-download)
        - Entfernen Sie die Datei \Assets\Plugins\Newtonsoft Json\Newtonsoft.Json.dll
2. Importieren Sie das Paket VRSTK_Multiplayer.unitypackage aus dem Ordner VRSTK/Plugins/
3. Öffnen Sie die Szene "MultiplayerTracking"
4. Öffnen Sie Port 7777 und stellen Sie sicher dass Ihr Computer aus dem Netzwerk erreichbar ist.
5. Tragen Sie Ihre IP im Gameobject "NetworkManagerVRSTK" ein.
6. Erstellen Sie einen Build für den 2. Spieler.
7. Starten Sie Spieler 1 mit dem PlayMode im UnityEditor
8. Starten Sie den Build für Spieler 2 auf einem anderen Computer. Dieser versucht automatisch eine Verbindung zu der im NetworkManagerVRSTK eingetragenen IP herzustellen.