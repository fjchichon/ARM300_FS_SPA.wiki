Created by Emanuel K./ Fumiaki M.(05/31/2022)
and edited fjchichon (13/11/23)
***

## Overview <a id="START"></a>  
 
1.  Start the session
2.  Load sample
3.  Open DM and SerialEM
4.  Take ATLAS
5.  Align FOV FLAlign
6.  Take squares (for data collection and Low Dose Mode Standard)
7.  Align FOV of square and View mode Mags
8.  Align Low Dose Mode (Beam centering and coma at Record mode)
9.  Screening squares
10.  Find vectors for multi-hole acquisition
11.  Refine vectors for SerialEM
12.  Take GAIN reference in DM
13.  Select Holes and Combine for AFIS
14.  Determine exposure and frames
15.  Set Parameters for Data Collection
16.  Confirm beam center for all Low Dose Mode
17.  Start Data Collection (Check Frames)


## 1.  Start the session

> [!WARNING] 
> Do not forget to create the session on Galileo LIMS

### 1.1. Flashing
Flashing can remove gas molecules that were adsorbed on the surface of the gun tip.
> * Go to TEM GUI and move your mouse cursor onto the “Emission” on TEM figure

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/e0819439-29ca-4104-a984-6f19f2d350c7)

The window for **_Flashing_ **and **_Emission_ **Setting will appear when you hover your mouse cursor over the “Emission”. 
> * Turn it off if necessary
> * Click Flashing “High” for long emission off states and “Low” during the day

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/5269ce50-24ff-493f-8ba3-bc62c1f4cc20)
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/4617da5b-0e26-4ded-945f-51cac63009b0)

The flashing procedure is represented as a blue blinking tip. It takes only a few seconds

### 1.2. Emission
The emission current is set to 10 [µA] normally. 
Too high emission current causes worse energy spread and decreases the resolution.
Too low emission current (>7.5) courses on non-linear electron dose and should be avoided.
Automatic SPA acquisition normally will take care of this issue and will stop and flash.
> * Move your mouse cursor onto the “Emission” on TEM figure.
> * Click Auto Emission “On” as in the figure above.

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/36468621-3f14-4ef6-9a9c-80ffaaae0a2e)
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/03ed0315-7dbb-4f38-91cc-bfec37d639c6)

The figure shows the beam emitted by the tip in orange after the Emission process 

> [!WARNING] 
> It is convenient to Degauss the filter every session

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/280c73d8-9008-484d-8d83-9e9020de127d)

[Go to the top](#START)

## 2.  [Load sample on CryoARM](https://github.com/fjchichon/ARM300_FS_SPA/wiki/Start-session-&-Loading-samples)
> *  Open “CryoSPECPORTER” Window. In the menu line, CryoSPECPORTER, Load/Unload

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/5dfa809a-4b21-4945-98a3-3934ed2e1fc9)

POP-UP window with the sample list: 
**GREEN **- Grid-IDs - The most important Feature.
**ORANGE **- Sample identification text

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/d0a9131f-246e-4e04-86c8-58cae4142f61)

> * Select the grid you want to introduce on the column (upper box --stage--)
> * Click on Load to introduce it on the Stage. If a grid is on the stage, it will automatically move it to the storage
> * Withdraw to Magazine will prepare the sample to be ejected. A magazine must be inside

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/a7786fcb-c48c-4fcf-83f4-4fb57c67892e)
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/edf66d98-d612-4875-b0d6-c69670b9819a)

> [!NOTE] 
> Once a grid is loaded. It appeared on the _Stage _table and an orange rectangle appeared also in the column


## 3. Open DM and SerialEM On K3 server:

### 3.1. Open Digital Micrograph ![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/2f0aa752-02ca-489e-bb0f-cd4008708b42) 

> [!WARNING]
> The software should be open. If not you will need to wait for K3 temperature stabilization at -20 ºC

Check-in Microscope chart (left bar):
> [!TIP]
> Move MAG in the microscope and DM shows real MAG
> Check K3 status and temperature

Check in TEM (right-up blue icon):
> [!TIP]
> In counting not in linear mode
> Click on the black gear to see if CDS mode is active


### 3.2. Open SerialEM with OSAKA framework ![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/44c7f410-c848-44ab-bced-28b23802782f)
> [!TIP] 
> Also on the Taskbar

> [!NOTE] 
> The software could be open from the last session.

### 3.3. Select SerialEM settings 

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/1df3aefe-b735-41b5-ab37-00b38ea54be7)

It should be set to **_SerialEMsettings.txt_**

> [!NOTE] 
> ToolBar should appear

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/21796bd4-acef-4ecb-aa29-8d41bdc17906)

> [!NOTE] 
> If not, check _scrips_ menu and activate _toolbar_.


## 4.  Take ATLAS
When you reach this stage, you may choose either the ATLAS of a single grid or a BATCH-ATLAS if you prefer screening.
Based on our experience, inserting and removing the grid from the column may result in a potential deviation of up to 10 microns. 
### 4.1.  Single ATLAS

> [!TIP]  
> Be sure you see the grid on FLUO-screen

* Click on `Take Atlas` and follow the instructions about where to save the files.

### 4.2.  BATCH ATLAS
> [!TIP]  
> Be sure you see the grid on FLUO-screen

* Edit script number 2 on the _scripts _menu. 

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/16df4b3b-fb64-4e4c-ae05-898ce2b851fa)

* modify script number 2 list and press OK. Grids ID to check must be separated by spaces and between parentheses.
* Click on `BATCH ATLAS` and follow the instructions about where to save the files.

> [!NOTE] 
> It will generate a navigator file per grid selected, each in a different folder.
> [!TIP]  
> Save the navigator file is **Not necessary**.
> Check that autosave is active.

## 5.  Align FOV FLAlign 1
Every session/day it would be great to align FLAlign 1 from Exposure-Square-Atlas
> [!NOTE] 
> Set up View or Preview in continuous mode. You will need to manually calibrate the Lense 
> The objective of this step is to redefine the steps by saving new lens values for each MAG-SET.

* On the Atlas select and go to an easily recognizable area from all magnifications. 
* To navigate from High to Lower Magnifications you must use Scripts in the toolbar

 ![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/ef29c1a5-7d18-4f96-9756-f5d21088c973)

* Click on `CallRecordMode`
> [!NOTE] 
> The activation of this script will automatically activate LowDoseMode. 
> Set Exposure 

* Center the feature on the red cross in SerialEM display using _preview_
* Open script _SaveRecordMode_ (44) and `Run` 
> [!NOTE] 
> Next time `CallRecordMode` will call it will use this lens's values.

* Stop _preview_ to avoid camera issues
* Run `CallSquareMag`
* In the camera menu click `Preview`
* Center the feature again **using Knobs** from JEOL TEMCenter

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/5eba3220-4703-48a1-8ccb-6b5e6b6713b7)


* Open script _SaveSquareMode_ (45) and `Run` 
> [!NOTE] 
> Next time `CallSquareMode` will use this lens's values.

* Stop _preview_ to avoid camera issues
* Run `CallAtlasMag`
* In the camera menu click `Preview`
* Center the feature again **using Knobs** from JEOL TEMCenter.
> [!WARNING] 
> ONLY FLAlign 1 UPPER knobs
* Open script _SaveAtlasMode_ (46) and `Run` 
> [!NOTE] 
> Next time `CallAtlasMode` will use this lens's values.

* Stop _preview_ to avoid camera issues
* Deactivate _Asign to knobs_ to prevent accidental misalignment 
* Deactivate Continous mode from Camera Setup

## 6. Take squares 
For data collection and Low Dose Mode Standard

### 6.1 Add points on full montage
* Click on `Add points` in the **navigator ** menu
* Add Points by clicking on the full montage map
* Click “Stop adding” when you finish adding points


![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/118e8200-c3e3-4598-ad4e-60f4958a7b46)
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/6a6bf8da-1823-4ead-8552-ddd76e546267)

> [!TIPS] 
> Check “Collapse groups” for grouping the selected points. 

* Select square points group or square point 
* Check “Acquire”.
> [!NOTE] 
> All points will be marked with an **A**

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/0b27a9b2-c444-419f-9f60-6a60c78af0fd)

* Click “Acquire at items” (Navigator > Acquire at Items…)
* Select `Mapping`
* in _run primary script_ select TakeSquares
* Run
> [!NOTE] 
> New map items of squares are added in the Navigator window.
> Square areas are drawn on the full montage map with blue color.

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/70ebdeb2-0b8c-4ae6-89a9-8a03b900f103)

> [!NOTE] 
> New maps also appeared in the Navigator window

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/e8fe5ff6-071f-4f14-a9ab-b21214a95529)

## 7. Align FOV of square and View mode Mags
The outcome of this step is to align into SerialEM the shift from SquareMaps and View (LM 250X and MAG 8000X)

* From a square map, select a recognizable item with a marker.
* `Add At Marker` on Navigator window.
> [!NOTE] 
> A new orange point will appear on Navigator Window.

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/32b623f8-af5e-4837-a075-facb3564e708)

* `Go to XY` to move the stage.
* `CallRecordMode` on Toolbar.
> [!TIP] 
> If you are not sure about the alignment: 
> - `View` on LowDose Window 
> - Down the screen and see if the feature is visible. 
> - Center it if necessary with the stage.
* Take a View image

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/6e8eab95-ece6-4ce6-9b90-38292a98ab2f)

* Put a _Marker_ (Green cross) by clicking on the recognizable object in the full montage map
* On the _Navigator_ menu select _Shift to marker_

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/40d5f6d6-8945-46c2-8607-c563ea0a701b)

* Save the alignment to be used and shift all points on 250X maps to 8000X 

## 8.  Align Low Dose Mode (Beam centering and coma at Record mode)
* On the sacrificial area, On _StandardFocus_,  activate `Z_byV` for Eucentricity.
> [!TIP] 
> `CycleLD` to eliminate hysteresis If necessary 
* In Record Mode (Use `CallRecordMode` to reach this magnification) .
* Insert fluorescent screen and Center Beam.
* Center Filter selecting the conditions you want 10 to 20 eV.
* Select C1 or C2 aperture according to the needs. and Center it.
* Save conditions activation _Continous Update_

![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/70d5ddf0-8af0-4f6d-9abf-979c40b6c0e1)

* Go to `View` and correct if necessary the beam by clicking first.
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/5513eaaf-07ee-433e-96c1-4df49ad1f872)

* Go to `Focus` and repeat the process.
* Go Back to `Record` and run `CorrectCommaAndAstigmatism` from the Framework Toolbar.
* Use `SaveRecordMode` script to keep conditions.
* Cycle 7 to 8
* Align View to Record.
    - Center with the stage a feature you can recognize in _ViewMode_. 
    - Take a Record Image
    - Take a View Image
    - Center the View image to the Record one 
    - Click on `Set` on LowDose menu to apply the shift 
![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/3d711975-a200-4cdc-88bf-93c7a83648aa)

> [!TIP] 
> To center the image, you can use both "right-click and drag" or just our a marker and click `to Marker` in Yellow Image Alignment & Focus

> ![image](https://github.com/fjchichon/ARM300_FS_SPA/assets/35064128/cf4aa16c-df68-42e8-bf57-44a848cbca14)

## 9.  ScreeningSquares
   If needed, you could check the thickness of selected squares by using _acquire at items_ and the screening script in `mapping` mode

## 10.  Find vectors for multi-hole acquisition

At the end of the Squares acquisition, the scripts will automatically acquire some images to determine rough vectors. It would be necessary to refine for a precise positioning. SerialEM tools for multishot could be used autonomously as scrips will use _acquire multishot_ argument.

### 10.1  Native SerialEM
* In view mode center a hole with the stage in the sacrificial area
* Select _New_Montage_ in the SerialEM menu. Select View mode to take the 7X9 mosaic.
* Click on `Start` in the mosaic brown menu.
* Open the Multishot menu in the Navigator taskbar.
* Select 1 shot per hole for the moment and the appropriate grid. 3X3 in R2/2, 5X5 in R 1.2/1.3 and 7X7 in 0.6 grids.
* Put a point on the four corners of the matrix (center of the corner holes) clockwise. the first should be the left-upper hole.
* Go to _Record _mode and center with the stage the hole on the flu-screen (Draw a circle if needed).
* Dragging in the SerialEM mosaic image to move the first point (hole) to the center (red cross)
* Refine the dragging by centering the hole on the flu-screen. When finished press `Save Image Shift`.
* Repeat the procedure Clockwise until the 4 point.
After this procedure is necessary to test the matrix. To that end: 
* move the stage to the northern border of the hole.  
* Go to _5 1-line script_ menu and run _multipleshot _command
All the shots should then point to the northern border of the holes. 

If all multiple-hole matrix was calibrated, multiple shots per hole would be operative. Following the Beam diameter and hole size try to maximize the number of shots. 