### Installation
Before installing the toolkit, make sure that the SteamVR plugin is installed and set the "Scripting Runtime Version" variable in the Player Settings to ".NET 4.x Equivalent".
Then import the Unity Package by selecting "Import Package" in the Asset Browser and choosing the Toolkit here. You will now find the "VrScientificToolkit" folder in your project, which contains scripts and prefabs that you can use for various functions. For a demonstration of the toolkit's capabilities, you can view the "ExampleScene", which contains an example application.

### Defining the settings
After you have installed the plugin, you should first adjust the settings of the toolkit to your needs. The settings can be found in the Resources folder under the name "STKSettings". Here you can select various settings, such as the location for the generated JSON files. Many interface elements are equipped with tooltips that provide further information about their function. To do this, you can simply hold the mouse over the corresponding element.

### Test controller
The test controller is used to control the experiment. It can be used to enter data and execute functions during the experiment. It is not visible to the test person in VR, but is only displayed on the screen to the test administrator. To create the test controller, drag it from the Prefabs menu into the scene. Then click Add Stage in the Inspector to add an initial experiment stage. Sections or stages define the structure of the experiment, also in the automatically generated JSON file. For this section you can add properties, again via the inspector. These are input fields that can be used at the time of the experiment to enter data, such as the name of a subject. In addition, buttons can be created in the inspector, which can execute any functions.

![Testcontrollers](https://user-images.githubusercontent.com/59827885/125065922-b3300000-e0b2-11eb-97b1-a7bbde06b5f7.jpg)
*Example of a test controller

### Tracking
The tracking function can be used to record arbitrary variables of objects and store them in a JSON file. Before using the tracking function, please drag the "STKTrackedObjects" prefab into the scene. To record variables of an object, first open the tracking interface
via Window/VR Scientific Toolkit/Track Object. The tracking interface always shows the components of the object currently selected in the scene. If a component is selected, public variables belonging to this component can be selected. 

After clicking on "Create Tracker" the object receives a script that records the selected variables. In the inspector an interval can be set, in which the recording takes place. To ensure that the event is sent at the defined interval, also set "Timed Interval" to True. The event can also be sent manually by calling the Deploy function of the Eventsender script.

![Tracking](https://user-images.githubusercontent.com/59827885/125066086-e5416200-e0b2-11eb-8b82-6afd14fed09c.png)
*The Tracking Interface

### Definition of own events
In addition to automatically generated tracker events, you can also create your own events, which can be triggered, for example, when a certain object is picked up in the scene. These events can contain any attributes. You can define your own event via the context menu in Unity's "Project" window by selecting Create/VR Scientific Toolkit/STKEvent. Select this event to define parameters. For each parameter, you can select the name as well as a data type from a list of compatible data types.

To send this event, a "STKEventSender" component is needed on a GameObject. Set the created event as "eventBase" here. To assign a value to an event attribute during the test run, you can call "SetEventValue". The function is then passed to the event receiver for storage via "Deploy".
event receiver for storage. 

![Img__3_](https://user-images.githubusercontent.com/59827885/125066124-eecaca00-e0b2-11eb-9c0a-741136a22dc5.png)
*Definition of an event

### Playback of an experiment
It is possible to replay the sequence of an experiment in order to be able to view it again in the Unity scene. For this purpose, the data from tracker events is used to set all tracked variables back to the value of a specific point in time. To open the playback interface, select the menu item Window/VR Scientific Toolkit/JSON Playback. Then deactivate
VR support in the player settings.Then disable VR support in the VR support in Unity's player settings to avoid conflicts with SteamVR drivers. If the playback window is open and in the foreground, playback mode will start as soon as you launch the Unity scene. Here, you must first select a JSON file from which you want to restore a sequence. Once you have selected a file, you can use the
control elements to select the stage and time you want to restore. It is also possible to play back the sequence of a Stage in real time.

### Installing external devices
The toolkit provides the "STKReceiveSerial" class, which allows you to read data from an external device via a serial port. To do this, place the script on any script and specify the desired port and BAUD rate. CurrentValue" then contains the last line read out, which can be recorded via a tracker event, for example.

### Data processing and visualizations
The toolkit automatically creates JSON files containing all recorded information. These can be used in various statistical software to analyze the data. Included in the toolkit are some functions to simplify further processing of the data using the R statistical language. The R project is located in the directory "vrstk\RTools\".
With the help of the functions

**SaveFilesToWorkspace** a whole folder of JSON files can be imported into R
with the help of the functions **SaveFilesToWorkspace**. The files are converted to a list variable. Exemplary
there are also two visualization scripts in the folder.

**CreatePositionalHeatmap** creates a top-down heatmap from a tracked
object, which shows at which positions an object has been in the scene and for how long.
for how long. 

![Img__4_](https://user-images.githubusercontent.com/59827885/125066207-03a75d80-e0b3-11eb-801e-f8cc8fc53abc.png)
*Example of a generated heatmap

**CreateObjectLookGraph** uses data from the "ObjectLook" standard event to generate
to create a bar chart that shows how long which objects have been looked at by the
subject was looking at.

![Img__5_](https://user-images.githubusercontent.com/59827885/125066224-086c1180-e0b3-11eb-9af8-246cd6967e49.png)
*Example of a generated bar chart


### Eye Tracking
The VRSTK supports the eye tracking of the HTC Vive Pro Eye. This requires the SRanipal Runtime (see section "Installation") as well as an individual calibration via the main menu of the HMD (SteamVR Dashboard).

Instructions for the calibration:
https://developer.vive.com/us/support/sdk/category_howto/how-to-calibrate-eye-tracking.html

The project option "QueriesHitBackfaces" must be enabled as shown in the following image.
![QueriesHitBackfacesOption](https://user-images.githubusercontent.com/59827885/125066246-0efa8900-e0b3-11eb-928d-a2fbd8abdcaf.png)


#### CameraRigEye-Prefab
The CameraRigEye prefab includes both the eye tracking and the tracking of the viewed objects. 

![CameraRigPrefab_CameraTracking](https://user-images.githubusercontent.com/59827885/125066292-1faaff00-e0b3-11eb-9833-ee610f98b92f.png)

![CameraRigPrefab_OptionEnableObjectTracking](https://user-images.githubusercontent.com/59827885/125066314-246fb300-e0b3-11eb-8aa8-eb21c3df9cd8.png)

Other options are:
- LookEvent
    - EyeLookAtObject event for sending the tracked information (used for collider and object tracking).
- Debug Eye Tracking Position
    - Draws a straight line segment in the direction an eye is currently looking.
- Eye Hitpoint
    - Gives the current position of the tracked eye that touches a collider by means of a beam. This is the touch position of a collider. 
- Eye Direction
    - The tracked gaze direction of an eye
- Valid Tracking
    - Indicates whether tracking worked "true" or "false".


#### Gaze Tracking
For HMDs without eye-tracking functionality a Gaze Tracking option is available. For this the script "STKLookDirection" must be activated on the object CameraTracker.


#### Note: Installation/SDK/Plugin

- The installation and the SDK of SRanipal are stored in the subdirectory ".\Software\EyeTrackingExtension\\".
    - ".\\" Root directory of the VRSTK repository
    - Version 1.3.1.0
    - URL for download (HTC account must be available): https://hub.vive.com/en-US/download
- The JSON.Net Plug in has been deposited in the subdirectory ".\\Assets\\SteamVR\\Input\\Plugins\\JSON.NET\\".
    - FileVersion 9.0.1.19813
    - This was done using the following instructions
        - URL file fix: https://stackoverflow.com/questions/38084186/json-net-in-unity-throwing-the-type-or-namespace-newtonsoft-could-not-be-foun
        - URL file: https://github.com/ValveSoftware/steamvr_unity_plugin/tree/master/Assets/SteamVR/Input/Plugins/JSON.NET
