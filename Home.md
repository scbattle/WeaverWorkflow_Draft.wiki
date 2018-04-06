# Weaver Software: Draft Workflow for UC Berkeley Hearst Museum Cylinder Project, 2018
Draft  4/4/2018	

1. ## Open Weaver. 
2. ## Basic parts of Weaver: 
*LEFT PANEL, TOP: Use pull down menu to apply saved plugins OR to open a plugin previously used on a cylinder. You can also use this to save a plugin you just created. Saving a plugin should also be added as the las plugin in your plugin chain. If you don’t save your plugin, the last set of plugins applied to the last cylinder processed will appear when you open Weaver. 
* LEFT PANEL, BOTTOM:
Blue area to load in plugins. Each will be numbered in upper left. 
Right click in blue for pull down menu to add plugins (see basic order of plugins for Project Irene below.) 
_Note: Some of the plugins apply to 2D scanning  or for lateral cut grooves (discs) while others apply to 3D Scanning or horizontal cut grooves (cylinders). _
* RIGHT TOP: Area used to change scale and contrast of the image. 
* VERT ZOOM:Vertical Zoom. Zooms main image Vertically. 
* HORZ ZOOM: **Horizontal Zoom. Zooms main image Horizontally. 
* Z RANGE: Adjusts the contrast more within the limits set by Scale. It can be adjusted with the two number boxes or by Left-Clicking on the histogram above the main image to set the lower value or Right-clicking to set the upper value. These values are in the range of 0-255.
* SCALE: Scale of image will always be set between 2%-98% to give reasonable contrast
Coordinate window: Gives coordinates of cursor on top of main image
* RIGHT MIDDLE: Main image displaying a view of the cylinder. Can zoom out using Vertical & Horizontal pul down menus see all of the cylinder at once if all passes loaded.  Best view is generally Fit or 1:1. Scroll bars will appear if you zoom in enough to navigate through the image when zoomed in.
Features of each Plugin: (added along left side by right clicking in blue panel)
Each plugin opens in its own small box in the blue panel on the left of the screen. 
Each plugin is assigned a sequential number 1, 2, 3, 4… which is seen in the upper left hand corner You may need to refer back to this number when instructing other plugins to use the image or data from this plugin to perform a function. 
Red X= removes plugin from plugin chain
? = question mark allows you to view a wiki with information on that particular plugin
Number in upper right hand corner: By selecting a number in the dropdown menu you will be directing the plugin to use the image or information created in another plugin. If this box is blank, it will use the plugin directly before it. Leaving this blank or with a -1 will refer you back to the Plugin before (for example, Manual Tracking with a -1 will use the Track Depth information). If a plugin has two boxes in the upper right hand corner, the first box should refer to an image plugin and the second box should refer to an information plugin. 
BASIC COMMANDS REQUIRED TO PROCESS CYLINDERS IN WEAVER: 
Weaver allows you to select from a variety of Plugins to view, modify and generate an audio file for a type of grooved media. Weaver plugins have been created to process both 2D or 3D images. They also can process horizontal and lateral grooved media. At UC Berkeley, Project IRENE is focusing on processing Edison Wax Cylinders between 4-6” created between 1900-1940. Weaver will allow you to apply a chain of plugins to process your audio. A plugin chain refers to a set of plugins to analyze and process a cylinder and allow for analysis. The plugin chain can be saved to give you the basic elements needed to process a cylinder for Project Irene. A Plugin with all the basic processing plugins has been saved as “HearstWorkflow_Cyl”. 

Below are the basic elements that will help you to process a cylinder. Add additional plugins as needed. If you have a question regarding the function of a plugin, the “?” in the upper left corner of each plugin will direct you to a Wiki website that will help you apply appropriate processing.

General order in which we process a cylinder: 
* Load Image
* Create Track
* Manual Track (if required) 
* Blob clean/Refine blob clean 
* Linear Interpolation
* Write a Wav File
* Save Plugin Chain

BASIC PLUGIN CHAIN TO BE USED FOR PROJECT IRENE CYLINDERS FOR HEARST MUSEUM

* Load/Save Plugin Sequence (UCB Hearst Museum project, choose “HearstWorkflow_Cyl”
* LoadTiff3D or LoadPRI (Display)
a. Do not check NPass, Flip or Sub and no GC (GarbageCollection)
* Bin Image Bin X to  1  x  Bin Y to 100 (Do not Display) 
a. From: LoadTiff3D
* Auto Sub Slope (Do not Display)
a. From: BinImage
* Subtract Top Average 2 (Do not Display)
a. From: AutoSubSlope
* (1st) Image Smooth (Display) Set X to 1 x  Set Y to 3
a. From: SubtractTopAvg2
b. First time we smooth the image (two more smooths in plugin will be required later)
* Track Depth 2 (Display while using. Then turn off display and run again so lines disappear when using Manual Tracking) 
a. From: (1st)ImageSmooth
b. Determine left start using coordinates in View
c. Right Margin 20
d. Minimum spacing 15-20
e. Groove Shift in Track Depth 2-- set it at 0 and then you can attempt to shift if needed
* TrackManual2 (Display) 
a. From: TrackDepth2
b. A window will appear asking if you want to use Saved track. First time you run TrackManual2 it will just run. Second or next time you run the TrackManual2 it will ask “Do you want to use the saved manual track?”
i. If you choose Yes, past saved manual tracking from a .trk file will load into the image. 
ii.If you choose No, it will delete past trk files and you will start manually tracking from the beginning
c. Use instructions on moving, creating, deleting and adding points in the plugin.
d. If points are overlapping then either delete or space points further apart. If you do not, it could produce a flat line area in the .wav file
(2nd)Image Smooth (no GC) (Do not Display) 
From: LoadTiff3D
Second time we smooth the image (one more smooth in plugin will be required next)
(3rd)Image Smooth (yes GC) (Do not Display)
From: (2nd)ImageSmooth
Third and last time we smooth the image (no more smooth required in this plugin)
Image Subtract (yes GC) 1 (Display)
First From: Load Tiff 3D
Second From: (3rd)ImageSmooth
Equivalent to Subflat in PRISM
Image Threshold P (-1, back to Image subtract)  (Do not Display)
From: ImageSubtract
This is the depth and size that determines how strong your blob cleaning will be. 
Max Thresh should be set to a value of X.5 and Min Thresh should be set to a value of -X (For example, Max Thresh could be set to a value of 12.5, in which case Min Thresh should be set to -12)
Using the profile window, check the vertical height of some of the largest “surface artifacts” on the cylinder to get a good idea of how to set the minimum and maximum threshold. Set the derivative to 1.5 times the Max Thresh value to begin
Go through to Step 13 to refine Blob cleaning
Find Blobs (Display)
From: ImageThreshold P
Refining Blob Clean in Weaver
View blob cleaning- this will give you the equivalent of the subflat image with blobs in red on top
Set Vertical and Horizontal Zoom to 2 so that you can see whether or not audio is being removed with blob clean
If audio is removed with blob cleaning, raise Max Thresh, Min Thresh, and Deriv in Image Threshold P (Step 11) and run plugins from Image Threshold P to Find Blobs
If no audio has been removed by blob cleaning, run plugins again from Image Threshold P down to Write Wav in order to generate your final audio file. 
Blob 2 Image (Do not display)
From: FindBlobs
Process 3D Mask (Display)
First From: LoadTiff3D
Second From: TrackManual2
Third From: Leave it blank
Linear Interpolation  (minimum points 3, 5, 8, etc) (don’t use spline) (Do not Display unless you are applying different interpolation such as rectangular/)
From: Process3D_Mask
Track Crop (Do not Display)
From: (1st) ImageSmooth
Check the Google Scan Details sheet for the Overlap that has been used on this particular scan. The most common is 600 overlap-- so you will remove 300 from the top and bottom.
300 off top and 300 off the bottom
Bin Image Bin X to  1  x  Bin Y to 100 (Display)
From: Image Subtract
This will allow you to watch the red cursor follow the grooves as you listen back to the wav file. If you try to use a different image the cursor will move too slowly and not follow along. 
WriteWav (display, red dot?) (Do not Display)
First From: TrackCrop
Second From: TrackManual2
32 bit float
Scale 1.00
Warning: Save final .wav before attempting to play. May crash when attempting to play.  
Set Vertical and Horizontal Zoom to “Fit” so you can see the entire cylinder
Write audio notes as you watch the cursor follow the grooves. Make notations regarding the of surface artifacts and the associated sound created. Note introductions, groove shape and spacing, 
Save Plugin- This will save the plug in and a .plg file in the file with the .wav file created in Weaver (Do not Display)
From: WriteWav
Check .wav file in Soundforge to make sure there are no issues with the generated file. 

**File naming Workflow options: **

For the Hearst Museum project our final .wav files will be named like this when using Weaver: 

	Hearst Project Cylinder Filename Ex.          14-1625T8_RPM160_FULL.wav

Append Type 1:
In the Writewav plugin, use the text field to write a word to append to your 
For Hearst Project Cylinders: When processing a full cylinder with full audio _FULL when you process final audio. 
Append Type 2:
To append parameters in your plugins to your filenames, hover your cursor over the parameter. Control and click the item with your mouse until it highlights the parameter in yellow. This parameter will now be appended to the back of your .wav filename. 
For Hearst Project Cylinders: When you first load your plugin highlight the top THRESH number and the RPM into your 


Optional or Suggested Plugins (or in creation):
-See Waveform/Spectrogram that appears in Weaver (like RX)
-Time/coordinate calculation? Time and coordinates of groove on a cylinder to match them with surface artifacts



