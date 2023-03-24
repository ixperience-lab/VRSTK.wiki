The VRSTK offers two examples of how to track motion in VR. These are teleportation and on-rail locomotion. To test and use these two tracking methods, the base package [VRSTK.unitypackage](https://github.com/ixperience-lab/VRSTK/releases) and the extension package EyeTrackingLocomotionTrackingHeatmap.unitypackage have to be installed in Unity.

# Teleportation
The LocomotionTracking.unity scene serves as an example scene for the teleportation variant of Locomotion. Several teleportation anchors were placed in the scene, but it is also possible to move freely, which is also tracked.

# On-Rail locomotion and Eye-Tracking
The EyeTrackingLocomotionTrackingHeatmap.unity sample scene is used to track two modalities. Here, an On-Rail locomotion variant is used and [Eye-Tracking](https://github.com/ixperience-lab/VRSTK/wiki/Eye-Tracking) as a second modality. By using splines, an On-Rail track is defined in the scene and continuously followed, while every gaze and movement of the participant is recorded.
