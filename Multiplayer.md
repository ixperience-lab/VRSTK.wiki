1. Installieren Sie die erforderlichen Multiplayer Pakete:
    - [Networking with Mirror](https://assetstore.unity.com/packages/tools/network/mirror-129321)
    - [Avatars via ReadyPlayerMe](https://docs.readyplayer.me/ready-player-me/integration-guides/unity-sdk/unity-sdk-download)
        - Falls Newtonsoft.Json.dll Fehler auftreten (nur bei manchen Versionen): Entfernen Sie die Datei \Assets\Plugins\Newtonsoft Json\Newtonsoft.Json.dll
2. Importieren Sie das Paket **VRSTK_Multiplayer.unitypackage** aus dem Ordner VRSTK/Plugins/
3. Öffnen Sie die Szene **MultiplayerTracking**
4. Öffnen Sie **Port 7777** und stellen Sie sicher dass Ihr Computer aus dem Netzwerk erreichbar ist.
5. Tragen Sie Ihre IP im Gameobject **NetworkManagerVRSTK** ein.
6. Erstellen Sie einen Build für den 2. Spieler.
7. Starten Sie Spieler 1 mit dem PlayMode im UnityEditor
8. Starten Sie den Build für Spieler 2 auf einem anderen Computer. Dieser versucht automatisch eine Verbindung zu der im NetworkManagerVRSTK eingetragenen IP herzustellen.