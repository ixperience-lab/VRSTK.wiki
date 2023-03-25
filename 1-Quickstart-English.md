### Installation
Before installing the VRSTK, make sure that the following Unity-Packages are installed:
- OpenXR Plugin min. version 1.3.1
- Input System min. version 1.3.0
- XR Plugin Management min. version 4.2.x
- XR Interaction Toolkit min. version 2.2.0

Then, in the Project settings, set the following properties:
- Player
    - Other Settings
        - _Api Compatibility Level*_ = _„.NET 4.x“_
- XR Plug-in Management
    - _OpenXR_ = _„True“_
        - _Interaction Profiles_
            - _Eye Gaze Interaction Profile_
            - _{Used-HMD} Controller Profile_
        - _OpenXR Feature Groups_
            - _Runtime Debugger_ = _„True“_

![image](https://user-images.githubusercontent.com/57088396/164008423-c572b422-6a9d-461e-b7a1-6ad0b8d45c63.png)

The VRSTK Unity package contains only the basic functionalities like tracking, playback, etc. To use more specific functionalities like eye tracking or EEG support (Emotiv), the subpackages must be imported from the Extensions folder in the release. The release consists of the following packages:
- VRSTK_packages
    - **VRSTK.unitypackage**
    - Extensions
        - AutomaticDataAnalysis.unitypackage
        - BitalinoTracking.unitypackage
        - EmotivCortexTracking.unitypackage
        - EyeTracking.unitypackage
        - EyeTrackingLocomotionTrackingHeatmap.unitypackage
        - EyeTrackingScanPath.unitypackage
        - VRQuestionnaireToolkit.unitypackage
        - VRSTK_Multiplayer.unitypackage

### VRSTK Settings
After the package import, you will find the _"VRSTK"_ folder in your project, which contains scripts, presets, action assets and prefabs that you can use for various functions. In order to use the controllers of an HMD with OpenXR, presets have been created specifically for this purpose, these must be activated after the import. They can be found in the following assets folder _"VRSTK/Scripts/VRIntegration"_. One preset was created for the right and one for the left controller, with the following names:
- LeftController
- RightController

You can add and activate them by clicking _"Add to ActionBasedController default"_ in the inspector.

![image](https://user-images.githubusercontent.com/57088396/164008772-d9c5b830-d95d-4ff7-a3a1-e4822287645f.png)

After that, the presets must be activated in the _"Preset Manager"_ under "Project Settings" by entering a name (like _"LeftHandContorller"_) for a preset.

![image](https://user-images.githubusercontent.com/57088396/164009041-6089d233-8114-4bf0-b37f-d550129efaf6.png)

For a demonstration of the toolkit's capabilities, you can view the _"Scenes"_, which contains example applications.

![image](https://user-images.githubusercontent.com/57088396/164009100-cfb42e74-2a92-4fc4-bec6-36e35902dc22.png)
*VRSTK directory structure*

The basic package includes the following scenes:
- Basic
    - For the basic introduction of OpenXR
- GazeTracking
    - An example for gaze direction tracking
- LocomotionTracking
    - An example for movements and tracking of movements

### Settings for persisting the tracking data
After you have installed the plugin, you should first adjust the settings of the toolkit to your needs. The settings can be found in the Resources folder under the name _"Settings"_. Here you can select various settings, such as the location for the generated JSON files. Many interface elements are equipped with tooltips that provide further information about their function. To do this, you can simply hold the mouse over the corresponding element.

![image](https://user-images.githubusercontent.com/57088396/164009388-d84ab36e-0efe-44e5-b0ae-eef8f6a2414f.png)
*Default Settings*

### Test controller
The test controller is used to control the experiment. It can be used to enter data and execute functions during the experiment. It is not visible to the test person in VR, but is only displayed on the screen to the test administrator. To create the test controller, drag it from the Prefabs menu into the scene. Then click _"Add Stage"_ in the Inspector to add an initial experiment stage.

![image](https://user-images.githubusercontent.com/57088396/164009523-d619a6e6-f803-4983-8a57-544ca1b0fd5d.png)

![image](https://user-images.githubusercontent.com/57088396/164009624-fda06952-c84f-4d6f-9e19-fd216210a1d9.png)
*Example of a test controller*

### Test Stages
Sections or stages define the structure of the experiment, also in the automatically generated JSON file. For this section you can add properties, again via the inspector. These are input fields that can be used at the time of the experiment to enter data, such as the name of a subject. In addition, buttons can be created in the inspector, which can execute any functions.

![image](https://user-images.githubusercontent.com/57088396/164009791-21015363-9d54-49b7-a5ae-75c9c068f966.png)

### Tracking
The tracking function can be used to record arbitrary variables of objects and store them in a JSON file. Before using the tracking function, please drag the _"TrackedObjects"_ prefab into the scene. To record variables of an object, first open the tracking interface via _“Window/VRSTK/Track Object”_. The tracking interface always shows the components of the object currently selected in the scene. If a component is selected, public variables belonging to this component can be selected.

![image](https://user-images.githubusercontent.com/57088396/164009923-091f7af7-0d04-403f-8147-192ff0940661.png)
*The Tracking Interface*

After clicking on _"Create Tracker"_ the object receives a script that records the selected variables. In the inspector an interval can be set, in which the recording takes place. To ensure that the event is sent at the defined interval, also set _"Timed Interval"_ to True. The event can also be sent manually by calling the Deploy function of the _"EventSender"_ script.

### Definition of own events
In addition to automatically generated tracker events, you can also create your own events, which can be triggered, for example, when a certain object is picked up in the scene. These events can contain any attributes. You can define your own event via the context menu in Unity's _"Project"_ window by selecting _"Create/VRSTK/Event"_. Select this event to define parameters. For each parameter, you can select the name as well as a data type from a list of compatible data types.

![image](https://user-images.githubusercontent.com/57088396/164010280-854ac0b6-ddc4-45af-b294-d0a2045481e7.png)
*Definition of an event*

To send this event, an _"EventSender"_ component is needed on a GameObject. Set the created event as _"EventBase"_ here. To assign a value to an event attribute during the test run, you can call _"SetEventValue"_. The function is then passed to the _"EventReceiver"_ for storage via _"Deploy"_.

### Playback of an experiment
It is possible to replay the sequence of an experiment in order to be able to view it again in the Unity scene. For this purpose, the data from tracker events is used to set all tracked variables back to the value of a specific point in time. To open the playback interface, select the menu item _"Window/VRSTK/JSON Playback"_. Then deactivate VR support in the player settings. If the playback window is open and, in the foreground, playback mode will start as soon as you launch the Unity scene. Here, you must first select a JSON file from which you want to restore a sequence. Once you have selected a file, you can use the control elements to select the stage and time you want to restore. It is also possible to play back the sequence of a Stage in real time.

![image](https://user-images.githubusercontent.com/57088396/164010673-9287bc5a-ee9e-43a5-ac03-a0d9b9e461b8.png)

### Installing external devices
The toolkit provides the _"ReceiveSerial"_ class, which allows you to read data from an external device via a serial port. To do this, place the script on any script and specify the desired port and BAUD rate. _"CurrentValue"_ then contains the last line read out, which can be recorded via a tracker event, for example.

![image](https://user-images.githubusercontent.com/57088396/164010811-cbe5736b-afc4-4c58-be74-315efa24067b.png)

### Data processing and visualizations
The toolkit automatically creates JSON files containing all recorded information. These can be used in various statistical software to analyze the data. Included in the toolkit are some functions to simplify further processing of the data using the R statistical language. The R project is located in the directory _"VRSTK/RTools"_. With the help of the functions

**SaveFilesToWorkspace** a whole folder of JSON files can be imported into R
with the help of the functions **SaveFilesToWorkspace**. The files are converted to a list variable. Exemplary
there are also two visualization scripts in the folder.

**CreatePositionalHeatmap** creates a top-down heatmap from a tracked
object, which shows at which positions an object has been in the scene and for how long.
for how long. 

![Img__4_](https://user-images.githubusercontent.com/59827885/125066207-03a75d80-e0b3-11eb-801e-f8cc8fc53abc.png)
*Example of a generated heatmap*

**CreateObjectLookGraph** uses data from the _"ObjectLook"_ standard event to generate
to create a bar chart that shows how long which objects have been looked at by the
subject was looking at.

![Img__5_](https://user-images.githubusercontent.com/59827885/125066224-086c1180-e0b3-11eb-9af8-246cd6967e49.png)
*Example of a generated bar chart*

### Eye Tracking
The VRSTK supports the eye tracking of the HTC Vive Pro Eye. This requires the SRanipal Runtime (see section _"Installation"_) as well as an individual calibration via the main menu of the HMD (SteamVR Dashboard).
Instructions for the calibration: 
https://developer.vive.com/us/support/sdk/category_howto/how-to-calibrate-eye-tracking.html

The project option _"QueriesHitBackfaces"_ must be enabled as shown in the following image.

![QueriesHitBackfacesOption](https://user-images.githubusercontent.com/59827885/125066246-0efa8900-e0b3-11eb-928d-a2fbd8abdcaf.png)
*QueriesHitBackfaces option*

#### XROriginEye prefab
The XROriginEye prefab includes both the eye tracking and the tracking of the viewed objects.

![image](https://user-images.githubusercontent.com/57088396/164011116-9337eb65-d285-4e6b-9659-18e6be3b940a.png)

![image](https://user-images.githubusercontent.com/57088396/164011148-ea3b1cd8-6bfe-4568-9402-c10371d8ee4e.png)

Other options are:
- LookEvent
    - EyeLookAtObject event for sending the tracked information (used for collider and object tracking).
- Debug Eye Tracking Position
    - Draws a straight-line segment in the direction an eye is currently looking.
- Eye Hitpoint
    - Gives the current position of the tracked eye that touches a collider by means of a beam. This is the touch position of a collider. 
- Eye Direction
    - The tracked gaze direction of an eye
- Valid Tracking
    - Indicates whether tracking worked _"true"_ or _"false"_.


#### Gaze Tracking
For HMDs without eye tracking functionality a Gaze Tracking option is available. To do this, the standard camera must be replaced with the XROrigin prefab.

![image](https://user-images.githubusercontent.com/57088396/164011300-749d55ad-0d73-4759-a86b-047977641ea7.png)

![image](https://user-images.githubusercontent.com/57088396/164011321-05416279-955f-43bf-9e78-8c09cd93e45f.png)

#### Note: Installation/SDK/Plugin
- The installation and the SDK of SRanipal are stored in the subdirectory ".\Software\EyeTrackingExtension\\".
    - ".\\" Root directory of the VRSTK repository
    - Version 1.3.1.0
    - URL for download (HTC account must be available): https://hub.vive.com/en-US/download