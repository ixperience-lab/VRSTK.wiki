### Installation
Stellen Sie vor der Installation des Toolkits sicher, dass das SteamVR-Plugin installiert ist und setzen Sie in den Player Settings die Variable _„Scripting Runtime Version“_ auf _„.NET 4.x Equivalent“_. Anschließend importieren Sie das Unity Package, indem Sie im Asset-Browser „Import Package“ wählen und hier das Toolkit auswählen. Sie finden in Ihrem Projekt nun den _„VrScientificToolkit“_ Ordner, in welchem sich Skripte und Prefabs befinden, die Sie für verschiedene Funktionen nutzen können. Für eine Demonstration der Fähigkeiten des Toolkits können Sie die _„ExampleScene“_ betrachten, in welcher sich eine beispielhafte Anwendung findet.

![image](https://user-images.githubusercontent.com/57088396/156051700-302a5d33-dd27-471d-9cd0-247625798939.png)
*VRSTK-Verzeichnisstruktur*

### Festlegen der Einstellungen
Nachdem Sie das Plugin installiert haben, sollten Sie zunächst die Einstellungen des Toolkits an Ihre Bedürfnisse anpassen. Die Einstellungen sind im Resources-Ordner unter dem Namen _„STKSettings“_ zu finden. Hier können Sie verschiedene Einstellungen, wie den Speicherort für die generierten JSON-Dateien, auswählen. Falls keine Änderungen der Einstellung vorgenommen werden, so haben die Einstellungen wie zum Beispiel, _„Json Path“_ Default wert. Viele Interface Elemente sind mit Tooltips ausgestattet, die weitere Informationen zu deren Funktion bieten. Hierzu können Sie einfach die Maus über das entsprechende Element halten.

![image](https://user-images.githubusercontent.com/57088396/156051778-fce6c869-02fb-4154-8641-14d6c9f742fa.png)
*STKSettings mit Standardeinstellungen*

### Testcontroller
Der Testcontroller dient der Steuerung des Experiments. Über ihn lassen sich während des Experiments Daten eingeben und Funktionen ausführen. Er ist für den Probanden in VR nicht sichtbar, sondern wird nur dem Testleiter auf dem Bildschirm angezeigt. Um den Testcontroller zu erstellen, ziehen Sie ihn aus dem Prefabs-Menü in die Szene. Klicken Sie anschließend im Inspektor auf _„Add Stage“_, um einen ersten Experimentabschnitt hinzuzufügen.

![image](https://user-images.githubusercontent.com/57088396/156051950-6e717c0f-bd75-4102-810e-2db4712bc561.png)
*Add-Stage-Button Position im STK-Test-Controller-Inspektor*

![Testcontrollers](https://user-images.githubusercontent.com/59827885/125065922-b3300000-e0b2-11eb-97b1-a7bbde06b5f7.jpg)
*Beispiel eines Testcontrollers*

### Teststages
Über Abschnitte bzw. Stages definiert sich der Aufbau des Experiments, auch in der automatisch generierten JSON-Datei. Für diesen Abschnitt können Sie, erneut über den Inspektor, Properties hinzufügen. Dabei handelt es sich um Eingabefelder, die zum Zeitpunkt des Experiments dazu genutzt werden können, Daten, wie zum Beispiel den Namen eines Probanden, einzugeben. Es gibt zwei Arten von Properties, einmal Start-Properties, die vor dem Start einer Stage verwendet werden und einmal Running-Properties, die währen der Ausführung des Stages verwendet werden können. Außerdem können im Inspektor Buttons erstellt werden, welche beliebige Funktionen ausführen können.

![image](https://user-images.githubusercontent.com/57088396/156052249-afc8cbb5-57ae-4a85-acd6-c9adff594a81.png)
*Ein Ausschnitt eines Teststages*

### Tracking
Über die Tracking Funktion können beliebige Variablen von Objekten aufgezeichnet und in einer JSON-Datei gespeichert werden. Bevor Sie die Tracking-Funktion verwenden, ziehen Sie bitte das _„STKTrackedObjects“_ Prefab in die Szene. Um Variablen eines Objektes aufzuzeichnen, öffnen Sie zunächst das Tracking-Interface über _„Window/VR Scientific Toolkit/Track Object“_. Das Tracking Interface zeigt immer die Komponenten des aktuell in der Szene angewählten Objektes an. Wird eine Komponente ausgewählt, können zu dieser Komponente gehörende, öffentliche Variablen ausgewählt werden. 

![image](https://user-images.githubusercontent.com/57088396/156052407-e4a8ecdd-3f7c-4398-a695-c2fed3963a77.png)
*Das Tracking Interface*

Nach einem Klick auf _„Create Tracker“_ erhält das Objekt ein Skript, welches die gewählten Variablen aufzeichnet. Im Inspektor kann ein Intervall eingestellt werden, in dem die Aufzeichnung erfolgt. Damit das Event im definierten Intervall abgesendet wird, setzen Sie außerdem _„Timed Interval“_ auf True. Das Event kann ebenfalls manuell über einen Aufruf der Deploy-Funktion des Eventsender Skriptes abgesendet werden.

### Definition eigener Events
Neben automatisch generierten Tracker-Events können Sie auch eigene Events erstellen, welche zum Beispiel ausgelöst werden können, wenn ein bestimmter Gegenstand in der Szene aufgehoben wird. Diese Events können beliebige Attribute enthalten. Ein eigenes Event können Sie über das Kontextmenü im „Project“ Fenster von Unity über die Punkte _„Create/VR Scientific Toolkit/STKEvent“_ definieren. Wählen Sie dieses Event aus, um Parameter zu definieren. Bei jedem Parameter können Sie den Namen sowie einen Datentyp aus einer Liste von kompatiblen Datentypen auswählen.

![image](https://user-images.githubusercontent.com/57088396/156052641-2595aae8-ae4f-42a8-b4d7-cf836f250694.png)
*Definition eines Events*

Um dieses Event zu versenden, wird eine _„STKEventSender“_ Komponente auf einem GameObject benötigt. Legen Sie hier das erstellte Event als _„eventBase“_ fest. Um einem Eventattribut während des Testablaufs einen Wert zuzuteilen, können Sie _„SetEventValue“_ aufrufen. Die Funktion wird anschließend über _„Deploy“_ dem Eventreceiver zur Speicherung übergeben.

### Wiedergabe eines Experimentes
Es ist möglich, den Ablauf eines Experimentes wiederherzustellen, um ihn erneut in der Unity Szene betrachten zu können. Hierfür werden die Daten von Tracker-Events genutzt, um sämtliche getrackten Variablen wieder auf den Wert eines bestimmten Zeitpunktes zu setzen. Um das Wiedergabe-Interface zu öffnen, wählen Sie den Menüpunkt _„Window/VR Scientific Toolkit/JSON Playback“_. Anschließend deaktivieren Sie die VR-Unterstützung in den Player-Einstellungen von Unity, damit keine Konflikte mit den SteamVR-Treibern entstehen. Wenn das Playback-Fenster geöffnet ist und im Vordergrund liegt, startet der Wiedergabemodus, sobald Sie die Unity Szene starten. Hier müssen Sie zunächst eine JSON-Datei auswählen, aus der Sie einen Ablauf wiederherstellen möchten. Haben Sie eine Datei ausgewählt, können Sie über die Steuerungselemente die Stage und den Zeitpunkt auswählen, den sie wiederherstellen möchten. Es ist ebenfalls möglich, den Ablauf einer Stage in Echtzeit abzuspielen.

![image](https://user-images.githubusercontent.com/57088396/156052909-fcfbe9f6-05d8-4a1c-a3ca-50b4d970c99d.png)
*STK.STKPlaybackEditor mit einer Beispielaufnahme, die eine Aufnahmelänge von 190 Sekunden beträgt*

### Einbau externer Geräte
Das Toolkit bietet die Klasse _„STKReceiveSerial“_, welche es ermöglicht, Daten über eine serielle Schnittstelle von einem externen Gerät auszulesen. Hierfür legen Sie das Skript auf ein beliebiges GameObject und geben den gewünschten Port und die BAUD-Rate an. In _„CurrentValue“_ befindet sich dann die zuletzt ausgelesene Line, welche z.B. über ein Tracker-Event aufgezeichnet werden kann.

![image](https://user-images.githubusercontent.com/57088396/156053186-33ce4cdd-100a-4be5-aecf-485913997dce.png)
*STKReceiveSerial Besipielausschnitt*

### Datenverarbeitung und Visualisierungen
Das Toolkit erstellt automatisch JSON-Dateien, welche alle aufgezeichneten Informationen enthalten. Diese können in verschiedener Statistiksoftware verwendet werden, um die Daten zu analysieren. Im Toolkit enthalten sind einige Funktionen, die die Weiterverarbeitung der Daten mit der Statistiksprache R vereinfachen sollen. Das R-Projekt befindet sich im Verzeichnis _"vrstk\RTools"_. Mit Hilfe der Funktionen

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

#### CameraRigEye-Prefab
Das CameraRigEye-Prefab beinhaltet sowohl das Eye-Tracking als auch das Tracking der angeschauten Objekte. 

![CameraRigPrefab_CameraTracking](https://user-images.githubusercontent.com/59827885/125066292-1faaff00-e0b3-11eb-9833-ee610f98b92f.png)

![CameraRigPrefab_OptionEnableObjectTracking](https://user-images.githubusercontent.com/59827885/125066314-246fb300-e0b3-11eb-8aa8-eb21c3df9cd8.png)

Weitere Optionen sind:
- LookEvent
    - EyeLookAtObject-Event für das senden der getrackten Informationen (wird für Collider- und Objekt-Tracking verwendet).
- Debug Eye Tracking Position
    - Zeichnet eine Geradensegment in die Richtung, in die ein Auge gerade schaut.
- Eye Hitpoint
    - Gibt die aktuelle Position vom getracktem Blick, der mittels eines Strahls einen Collider berührt. Ist also die Berührungspositions eines Colliders. 
- Eye Direction
    - Die getrackte Blickrichtung eines Auges
- Valid Tracking
    - Gibt an ob ein Tracking funktioniert hat "true" oder "false".


#### Gaze Tracking
Für HMDs ohne Eye-Tracking Funktionalität ist eine Gaze Tracking Option vorhanden. Dazu muss die Standardkamera durch das CameraRig-Prefab ersetzt werden.

![CameraRigPrefab_CameraTracking](https://user-images.githubusercontent.com/57088396/156054039-20fdb0c3-2eb0-40ad-b362-d550703cdbc3.png)

![CameraRigPrefab_Options](https://user-images.githubusercontent.com/57088396/156054049-474d8532-aec4-4416-a8cc-ff01bbbc0cad.png)


#### Hinweis: Installation/SDK/Plugin

- Die Installation und das SDK von SRanipal werden im Unterverzeichnis ".\\Software\\EyeTrackingExtension\\" hinterlegt
    - ".\\" Root-Verzeichnis vom VRSTK-Repository
    - Version 1.3.1.0
    - URL zum Download (HTC Account muss vorhanden sein): https://hub.vive.com/en-US/download
- Das JSON.Net Plug in wurde im Unterverzeichnis ".\\Assets\\SteamVR\\Input\\Plugins\\JSON.NET\\" hinterlegt
    - FileVersion 9.0.1.19813
    - Dies wurde mittels folgender Anleitungen durchgeführt
        - URL-Fehlerbehebung: https://stackoverflow.com/questions/38084186/json-net-in-unity-throwing-the-type-or-namespace-newtonsoft-could-not-be-foun
        - URL-Datei: https://github.com/ValveSoftware/steamvr_unity_plugin/tree/master/Assets/SteamVR/Input/Plugins/JSON.NET
