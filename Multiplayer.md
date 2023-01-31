## Setup
> **_Achtung:_** In V1.0.0 unterstützt das VRSTK nur 2 in-VR Teilnehmende. Mehrere Teilnehmende kommen in V1.1.0

1. Installieren Sie die erforderlichen Multiplayer Pakete:
    - [Networking with Mirror](https://assetstore.unity.com/packages/tools/network/mirror-129321)
    - [Avatars via ReadyPlayerMe](https://docs.readyplayer.me/ready-player-me/integration-guides/unity-sdk/unity-sdk-download)
        - Falls Newtonsoft.Json.dll Fehler auftreten (nur bei manchen Versionen): Entfernen Sie die Datei \Assets\Plugins\Newtonsoft Json\Newtonsoft.Json.dll
2. Importieren Sie die Erweiterung **/VRSTK/Plugins/VRSTK_Multiplayer.unitypackage**
3. Öffnen Sie die Szene **MultiplayerTracking**
6. Erstellen Sie einen Build für den 2. Spieler.

### Server
4. Öffnen Sie **Port 7777** und stellen Sie sicher dass Ihr Computer aus dem Netzwerk erreichbar ist.
5. Tragen Sie Ihre IP im Gameobject **NetworkManagerVRSTK** ein.
7. Starten Sie Spieler 1 mit dem PlayMode im UnityEditor

### Client
8. Starten Sie den Build für Spieler 2 auf einem anderen Computer. Dieser versucht automatisch eine Verbindung zu der im NetworkManagerVRSTK eingetragenen IP herzustellen.


## Avatare wechseln
> **_Achtung:_** In V1.0.0 haben Versuchleitende und Teilnehmende den gleichen Avatar. Unterschiedliche Avatare kommen in V1.1.0
- Im Menüreiter _Ready Player Me_ - _Settings_ "Use Hands" aktivieren
- Neuen Avatar in Unity laden via Menüreiter _Ready Player Me_ - _Avatar Loader_ - _Load Avatar into the Current Scene_
- Der neue Avatar befindet sich jetzt in _/Assets/Avatars/Name/Name.glb_
- Das Prefab _/VRSTK/Plugins/VRSTK_Multiplayer/MultiplayerPrefabs/Player.prefab_ beinhaltet ein GameObject "Renderer_Avatar". Hier das Mesh und das Material des neuen Avatars einfügen.
- Auch Mesh und Material in den Szenen GameObjects _Player1Tracker/ReplayAvatar1/Renderer_Avatar_ und _Player2Tracker/ReplayAvatar2/Renderer_Avatar_ austauschen.
