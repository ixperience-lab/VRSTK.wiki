
# Prerequisites
- Unity 2020.3.x
- XR Unity Packages
	- OpenXR min. version 1.3.1
	- XR Plugin Management min. version 4.2.x
	- XR Interaction Toolkit min. version 2.2.0
- New Unity Input System min. version 1.3.0

# VRSTK Unity package
The provided packages, which are marked as extensions, are build on the Basic package and using it as a platform to extending it. 

# Basic
Contains basic features of the Virtual Reality Scientific Toolkit that are needed to create, conduct and track experiments in an immersive virtual environment. 

These are the following basic features:
- Setup and Control
	- Structuring study phases and conditions
	- Live input and control for the operator with custom interfaces
- Tracking of various elements
	- Participant movement
	- Gaze 
	- GameObjects
- Scene Replay
- Import & Export of JSON data
- Analysis
	- Templates with R

# Extensions
The extension packages can be used to access specific implemented tracking extensions as needed.

## AutomaticDataAnalysis

## BitalinoTracking

Features:
- Tracking of various elements
	- EDA 
	- ECG 
- Analysis
	- Templates with R
	- Templates with Python

## EMOTIVCortexTracking

Features:
- Tracking of various elements
	- EEG 
- Analysis
	- Templates with R
	- Templates with Python

## EyeTracking

Features:
- Tracking of various elements
	- Eye
		- Position
- Analysis
	- Templates with R

## EyeTrackingScanPath

Features:
- Tracking of various elements
	- Eye
		- Position
		- Pupillometry
		- Saccades
		- Fixations
- Analysis
	- Templates with R
	- Templates with Python

## VRQuestionnaireToolkit

## EyeTrackingLocomotionTracking

## VRSTK_Multiplayer