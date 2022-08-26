This is a walkthrough of how to utilize the widgets. The process and widgets were originally made for Rainbow Six 3: Raven Shield but also work with SWAT 4 and probably other games of the same era with an unreal editor.

> The program `UE Viewer` name is often used interchangeably with `Umodel`

## Process
* [Game Editor](https://github.com/RareKiwi/T3D_UE4Importer/wiki/Usage-Tutorial#game-editor)
* [UE Viewer FBX](https://github.com/RareKiwi/T3D_UE4Importer/wiki/Usage-Tutorial#ue-viewer-fbx)
* [Blender FBX](https://github.com/RareKiwi/T3D_UE4Importer/wiki/Usage-Tutorial#blender-fbx)
* [UE4 FBX Import](https://github.com/RareKiwi/T3D_UE4Importer/wiki/Usage-Tutorial#ue4-fbx-import)
* UE4 Actor Import
* UE4-T3DConverter
* UE4 + UE Viewer BSP Materials
* UE4 BSP Import
* TIPS

## Game Editor
1. Go to your old game's `.../system/` folder and open the editor; SwatEd.exe or UnrealEd.exe etc.
2. Use File > Open and find your desired map in the (usually) `.../maps/` folder of the old game

> Note: Running these editors in an OS newer than Windows 7 will have issues. Notably selecting objects by clicking will freeze the program for some time, often depending on how much of the level is in view.

3. Focus an orthographic view (hold right-click and drag around for a second). Then select everything in the level with `Edit > Select All Actors`.

![](https://imgur.com/gRiRBJC.png)

4. Reset the pivots of the brushes using `Brush > Reset > Reset Pivot`

> This is for UE4-T3DConverter to work correctly later. Brushes will not be located correctly without this.

> You should should be able to save the file now if you want, without breaking any built geometry or lighting.

![](https://imgur.com/N5TJhOu.png)

5. Export the level to a **.t3d** file using `File > Export`

> If working on the C drive, I recommend using an upper folder that you've created such as `C:\Files\YOURMAP` etc so programs like UE Viewer wont have issues with permissions during later steps.

![](https://imgur.com/J2HZA2I.png)

## UE Viewer FBX
> Ensure you have finished setting up your UE4 project with the downloaded widgets.

1. In your UE4.27 project run `EUW_T3D_ActorImporter` by right-clicking to show the dropdown menu > `Run Editor Utility Widget`

2. Enter the path to your exported map **.T3D** file into the `Auto-Load T3D` field.
> Ensure the file is loaded by releasing focus on the text field (such as pressing the empty buttons). The line count of the file should be visible just under `Paste box:`

![](https://user-images.githubusercontent.com/26446469/186830976-db5c27d9-c396-402b-8877-e3865a82ff37.png)

3. Press the Parse Actors button to sort through the file.
> Keep UE4 in focus while scripts run to ensure they run at full speed.

> If any action seems to stop before finishing you may need to `Edit > Project Settings > Engine : General Settings > Maximum Loop Iteration Count`
>> Mine is set to `10000000`

![](https://user-images.githubusercontent.com/26446469/186832174-cf0d58d1-46fc-4dc2-94a9-a67b09b5817b.jpg)

3. Copy the contents of `Parsed SM Objects` and `Parsed Static Meshes` to a notepad for your reference.

>SM Objects is the list of referenced .usx objects the static meshes in the map use. These are the ones you will need to extract using UE viewer

>Often, besides the main map .usx, only a few assets are referenced from each object. This is where you'd use the Parsed Static Meshes to decide what to import later.

4. Copy the contents of `No Planes`, open your map .T3D, and replace the contents with what you just copied.
>Needed if your old game uses anti-portals, portals or other planar brushes. Importing these to UE4 will completely break the BSP geo.

![](https://user-images.githubusercontent.com/26446469/186834217-806918c5-9ae4-4994-b51a-d71c4902d9cb.png)

5. Open UE Viewer and enter in your game path and version. Press Ok.

![Rainbow Six 3](https://user-images.githubusercontent.com/26446469/186834905-2a0e077a-8ffe-48e6-8892-1d6086154477.png) ![SWAT 4](https://user-images.githubusercontent.com/26446469/186834908-3ddf4aa0-ba3f-42d8-a20f-ea5d929108b2.png)

6. Set your export settings in `Tools > Options` 
> I recommend a subfolder such as .../umodel/ in your work folder (**NOT your UE4  project**)
>> Models and textures will be exported to this same folder

![](https://user-images.githubusercontent.com/26446469/186835755-2d3aeec8-d817-44c0-853a-b36f5b1ad116.png)

7. Read your noted `Parsed SM Objects` from earlier, find each related .usx under .../staticmeshes/ in your old game folder within umodel. Then for each one; `Right-click > Export`

## Blender FBX
> Required: Blender PSK PSKX import plugin

1. Open Blender and switch to the `Scripting` workspace using the tab up top.

2. In the center panel, use the `Open` button then navigate and open the downloaded [`blenderconvert.py`](https://raw.githubusercontent.com/RareKiwi/T3D_UE4Importer/main/blenderconvert.py) script.

3. Ensure the path to your umodel folder is correct and syntaxed correctly. **Do not** use windows' \ back slashes unless doubled \\\ and **DO NOT** use a slash at the end of the path.
> You may wish to permanently edit the script using notepad etc then repeat step 2

> Ensure your `File > Export > .fbx` settings are defaulted.

4. A. Press the Run (play shaped) button. Blender should freeze while working, you can follow the progress by searching through the folders, and seeing .fbx files appear.

![](https://user-images.githubusercontent.com/26446469/186838770-1ac68926-512e-4301-8db1-468838527b50.png)

4. B. When finished, you should be left with 1 model in the 3D view and in the Upper Right Scene Collections panel. Ensure that this is the last file in the last exported SM folder alphabetically.

> **If it is not the last file**, then it is likely you saw or there was an error when .fbx exporting. This is usually a UV issue. 

> To resolve; Open the `UV Editing` workspace (ensure your object is selected). Next from the menu up top use `UV > Unwrap > Unwrap`. 

> Finally export this model manually with `File > Export > FBX` ensuring it uses the same name and folder as the imported file, but now as an .fbx extension.

> Return to the `Scripting` workspace and press the `Run` button again.

![](https://user-images.githubusercontent.com/26446469/186840320-9f77bdf8-c8ba-47c4-ac0a-3e22ea945686.png)

## UE4 FBX Import
