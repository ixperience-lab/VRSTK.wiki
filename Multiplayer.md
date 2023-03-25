## Setup
> In V1.0.0, the VRSTK supports only 2 in-VR participants. Multiple participants will be available in V1.1.0. 1.

1. install the required multiplayer packages:
    - [Networking with Mirror](https://assetstore.unity.com/packages/tools/network/mirror-129321)
    - [Avatars via ReadyPlayerMe](https://docs.readyplayer.me/ready-player-me/integration-guides/unity-sdk/unity-sdk-download)
2. import the extension **/VRSTK/Plugins/VRSTK_Multiplayer.unitypackage**.
3. open the **MultiplayerTracking** scene
6. create a build for the 2nd player.

### Server
4. open **Port 7777** on the computer where you run Unity with the VRSTK. This computer will act as the server, make sure that it is reachable from the network.
5. enter your computer's IP in the gameobject **NetworkManagerVRSTK**. 7.
7. start player 1 with the PlayMode in the UnityEditor

### Client
8. start the build for player 2 on another computer. This will automatically try to connect to the IP entered in the NetworkManagerVRSTK on start of the application.


## Change avatars
**_Caution:_** In the example scene, the experimenters and participants have the same avatar. An easy way to load custom avatars will be available in V1.1.0.
- Activate "Use Hands" in the _Ready Player Me_ - _Settings_ menu tab.
- Load a new avatar into Unity via the _Ready Player Me_ - _Avatar Loader_ - _Load Avatar into the Current Scene_ menu tab.
- The new avatar is now located in _/Assets/Avatars/Name/Name.glb_.
- The prefab _/VRSTK/Plugins/VRSTK_Multiplayer/MultiplayerPrefabs/Player.prefab_ contains a GameObject "Renderer_Avatar". Insert the mesh and the material of the new avatar here.
- Also exchange mesh and material in the GameObjects _Player1Tracker/ReplayAvatar1/Renderer_Avatar_ and _Player2Tracker/ReplayAvatar2/Renderer_Avatar_ scenes.
