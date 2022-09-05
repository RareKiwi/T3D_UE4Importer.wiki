This is a walkthrough of how to utilize the widgets. The process and widgets were originally made for Rainbow Six 3: Raven Shield but also work with SWAT 4 and probably other games of the same era with an unreal editor.

> The program `UE Viewer` name is often used interchangeably with `Umodel`

## Process
* [Old Game Editor Export](#old-game-editor-export)
* [UE Viewer Static Mesh Export](#ue-viewer-static-mesh-export)
* [Blender FBX Conversion](#blender-fbx-conversion)
* [UE4 FBX Import](#ue4-fbx-import)
* [UE4 Actor Import](#ue4-actor-import)
* [UE4-T3DConverter](#ue4-t3dconverter)
* [UE4 + UE Viewer BSP Materials](#ue4--ue-viewer-bsp-materials)
* [UE4 BSP Import](#ue4-bsp-import)
* [Terrain to Landscape](#Terrain-to-Landscape)
* TIPS

## Old Game Editor Export
1. Go to your old game's `.../system/` folder and open the editor; SwatEd.exe or UnrealEd.exe etc.
2. Use File > Open and find your desired map in the (usually) `.../maps/` folder of the old game

> Note: Running these editors in an OS newer than Windows 7 will have issues. Notably selecting objects by clicking will freeze the program for some time, often depending on how much of the level is in view.

3. Focus an orthographic view (hold right-click and drag around for a second). Then select everything in the level with `Edit > Select All Actors`.

![](https://imgur.com/gRiRBJC.png)

4. Reset the pivots of the brushes using `Brush > Reset > Reset Pivot`

> This is for UE4-T3DConverter to work correctly later. Brushes will not be located correctly without this.

> You should be able to save the file now if you want, without breaking any built geometry or lighting.

![](https://imgur.com/N5TJhOu.png)

5. Export the level to a **.t3d** file using `File > Export`

> If working on the C drive, I recommend using an upper folder that you've created such as `C:\Files\YOURMAP` etc so programs like UE Viewer wont have issues with permissions during later steps.

![](https://imgur.com/J2HZA2I.png)

## UE Viewer Static Mesh Export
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

| Rainbow Six 3: Ravenshield | SWAT 4 |
| ----- | ----- |
| ![Rainbow Six 3](https://user-images.githubusercontent.com/26446469/186834905-2a0e077a-8ffe-48e6-8892-1d6086154477.png) | ![SWAT 4](https://user-images.githubusercontent.com/26446469/186834908-3ddf4aa0-ba3f-42d8-a20f-ea5d929108b2.png) |

6. Set your export settings in `Tools > Options` 
> I recommend a subfolder such as .../umodel/ in your work folder (**NOT your UE4  project**)
>> Models and textures will be exported to this same folder

![](https://user-images.githubusercontent.com/26446469/186835755-2d3aeec8-d817-44c0-853a-b36f5b1ad116.png)

7. Read your noted `Parsed SM Objects` from earlier, find each related .usx under .../staticmeshes/ in your old game folder within umodel. Then for each one; `Right-click > Export`

## Blender FBX Conversion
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
To resolve; Open the `UV Editing` workspace (ensure your object is selected). Next from the menu up top use `UV > Unwrap > Unwrap`.  
Finally export this model manually with `File > Export > FBX` ensuring it uses the same name and folder as the imported file, but now as an .fbx extension.  
Return to the `Scripting` workspace and press the `Run` button again.

![](https://imgur.com/I4ubaxh.png)

## UE4 FBX Import

> Directory structure is optional with the exception of `/Texture` subfolder and Material Parameter \'`Diffuse`\'  
The following setup is up to you, just an example of my structure, so you can follow along.

* In UE4 make a folder somewhere to store your assets. For some of the photo examples, I'll use `/Game/Foodwall/` which contains my starting blank level Foodwall.  
You should make your level now and save it.
> UE4's `/Content` directory used to be called `/Game` and still is when referencing. Be sure to change `/Content` to `/Game` when copying paths.


* Make a copy (in UE4) of the included materials `MM_Invisible` and `MM_T3D` to your level folder. Rename both to include your level name to find them easy.  
> `MM_Invisible_Foodwall` and `MM_T3D_Foodwall` for example.


 * Create a subfolder `/Mesh/` in your level folder.
> `/Game/Foodwall/Mesh/` as an example.

***

1. To use `EUW_ImportFBX` you need to set the default fbx import settings.  
Import a random fbx to bring up the dialog. Use one of your exported and blender converted assets from your `/Umodel/` folder for example.

| Rainbow Six 3: Ravenshield | SWAT 4 |
| ----- | ----- |
| ![](https://imgur.com/VcEwBVp.png) | ![](https://imgur.com/gQLspbR.png) |

2. At the top-right, reset defaults and try to match the photo examples. Notably:  
   - Generate Missing Collision = ON
   - Generate Lightmap UVs = ON
   - Combine Meshes = ON
   - Normal Import Method = Import Normals
   - Search Location = Under Parent
   - Material Import Method = Create New Instanced Materials
   - Base Material Name = YOUR_COPIED_MATERIAL
   > `/Game/Foodwall/MM_T3D_Foodwall` as an example.

3. Press `Import` and delete anything that was created. The settings should now be correct.

4. For each .usx group of FBX files, create a named folder under `/Content/YOURMAPNAME/Mesh/`
> `.../Mesh/Arms_sm/` `.../Mesh/Bar_sm/` etc

5. Pick a following method to import your FBX files.  
Option A; EUW_ImportFBX requires Victory Plugin but can be very fast if importing a batch of files.  
Option B; is default UE4 importing and should be used to import those few assets from the partially used .usx  
Use the `Parsed Static Meshes` noted from earlier to decide. 
> Alternatively you can just select the entire dirctory to import with EUW_ImportFBX. The subfolders will be automatically created and imported.

***

6. ### Option A.
   * `Right-Click > Run` on `EUW_ImportFBX`

![UE4Editor_u3A15rxIjA](https://user-images.githubusercontent.com/26446469/188361599-549fdf6a-e0d2-4fe8-a478-88c81fd2e797.png)

   * For `Folder`; Enter the disk path to your `/Umodel` folder that contains your .FBX. **Append the .usx object folder you created if you want to selectively import per folder.**
   * For `Replacement path`; Enter your level folder's `.../Mesh/` folder. **Append the .usx object folder you created if you want to selectively import per folder.**

> Be sure to replace `/Content` with `/Game` !

   * Press Import to begin.

> Keep UE4 in focus while scripts run to ensure they run at full speed.

***

6. ### Option B.

   * For each subfolder of `/Mesh/` that you created, locate the corresponding `.../Umodel/OBJECT/StaticMesh/` in your work folder and import the contained .fbx's by dragging them from windows to the UE4 content browser for example. Use the `Import All` button.

***

7. Press Save-All to save the created Material Instances  
![](https://imgur.com/FPxYji3.png)

8. For each folder of imported Static Meshes create a `/MaterialInstances/` subfolder within.  
Move all of the Material Instances within. Use the respective filter to make this easy. 

![](https://imgur.com/S4g9rSj.png) ![](https://imgur.com/dETqwyF.png)

9. When importing the .FBX, due to the old Unreal Engine packaging it was possible for the material to have the same name as the mesh.  
If the material was created by a different .FBX import before the .FBX of that name was imported, that later Static Mesh will not have been imported.  
`Repeat steps 5 > 7` until you resolve the conflicts and all Static Meshes are imported.

10. Located each `.../Umodel/OBJECT_SM/` folder find the corresponding `/OBJECT_tex/` or `/OBJECT_t/` or `/OBJECT_TSM/` etc that contains the textures within it's `.../Texture/` folder in the work folder's `.../Umodel/`. This should have been exported automatically by UE Viewer earlier as the Static Meshes referenced them.

11. In UE4 create a `/Texture` subfolder (NOT `/Textures` or any other name) within each `.../Mesh/OBJECT_SM/` directory of imported static meshes.  
`Import the textures located for each.`

<img src="https://imgur.com/SJ7k9BY.png" alt="drawing" width="700"/>  

11. `Run EUW_T3D_ActorImporter` if it's not already.  
In UE4 go to your `.../Mesh/` directory, filter by `Static Mesh` and select EVERYTHING.  
In `EUW_T3D_ActorImporter` press `Assign Textures`  

> If you imported your textures in the right subfolders, your Materials and corresponding Static Meshes should now have colour!  
This process relies entirely on the texture being the same name of the material or mesh. Thank the original game devs for their naming discipline if it works!

![](https://imgur.com/Tr2g81n.png)

## UE4 Actor Import

1. Open your level to import into.

2. In your UE4.27 project run `EUW_T3D_ActorImporter` by right-clicking to show the dropdown menu > `Run Editor Utility Widget`

3. If not already done; Fill out the Auto-Load T3D. Ensure it is loaded under 'Paste box'  
Run `Parse Actors` if not already done.

4. Add your level's mesh folder from earlier to `Mesh Parent Dir`.

5. Next you'll run `Place Actors`  
Pick what you want to import, usually `SMA` `Lights` and `Generic` are all wanted.  
For Lights you have the `Fake` option to try emulate the old non-inverse squared fall-off look of the older Unreal Engine lighting.

   Press the `Place Actors` button. 
> Keep UE4 focused. UE4 will be very unresponsive while this runs.

![](https://imgur.com/8rEydTA.png)

6. You should see your actors in the level. If your import didn't include a directional light you can turn on the unlit view-mode to verify.  
See the [#TIPS](#tips) section for further methods of initial cleanup.

![UE4Editor_Z7IgUia51n](https://user-images.githubusercontent.com/26446469/187014109-34511b09-bb78-4801-9bae-6bab732a2d4f.png)

* If you used the 'Fake' light option;  
Select all point lights and spot lights using the world outliner.

![](https://imgur.com/yheM3Ei.png)

* In the details panel under Light, untick `Use Inverse Squared Falloff`

> You may need to toggle the advanced arrow ![](https://imgur.com/XC6k6W2.png)

![](https://imgur.com/3Thj6cr.png)

## UE4-T3DConverter

> If your game includes planar BSP, you will need to filter them out before continuing.  
One method is covered in the [#UE Viewer Static Mesh Export](#ue-viewer-static-mesh-export) section; `Steps 1 > 4`. Notably step 4.

1. Open `UE4-T3DConverter.exe`

2. For `Input T3D File:` browse and select your exported .T3D file (with the filtered out planar brushes)

3. For `UE4 Material Path:` Set the relative reference to your levels folder within your UE4 project. Append a `/Materials/` directory we will make soon.

> The folder `/Materials/` is up to you, but will need to be matched in the next section's steps.

4. Press `Convert` and confirm a new copy of your .T3D appeared in your work folder with suffix `_UE4` added to the name.

![UE4-T3DConverter](https://user-images.githubusercontent.com/26446469/187014457-d0b14fa1-3904-4374-abc0-d099f9ccbd16.png)
![](https://user-images.githubusercontent.com/26446469/187014534-afc92fac-e2ee-4ad4-9a56-192ea9f527b1.png)

## UE4 + UE Viewer BSP Materials

1. In UE4, create a `/Materials/` subfolder within your level folder

[](https://imgur.com/1dnLJnt.png)

2. If it's not open already; In your UE4.27 project run `EUW_T3D_ActorImporter` by right-clicking to show the dropdown menu > `Run Editor Utility Widget`

3. We will now use the bottom section of this widget.  
For `BSP _UE4.T3D:` add the path to the exported levels _UE4.T3D that you just created in the previous section.

> Ensure the file is loaded by releasing focus on the text field (such as pressing the empty buttons). The line count of the file should be visible just under the second `Paste box:`

4. Press `Read Materials`

![](https://imgur.com/uqGqL3B.png)

6. Copy the `Parsed BSP Materials` to a notepad for your reference.

![](https://imgur.com/nZN3tkt.png)

7. Using the `noted Parsed BSP Materials` as reference, use Umodel to export the .usx object containing the texture from the old game's directory to your working folder's `/umodel/` directory.  
The object to extract will be the name's of the subfolder just after `.../Materials/` in each path in your list.

> Return to the steps in [#UE Viewer Static Mesh Export](#ue-viewer-static-mesh-export) for UE Viewer help if needed.

![](https://imgur.com/DdQdlaa.png)

8. Fill out the rest of the widget's fields  
   - `Textures on disk:` should be the `.../Umodel/` you just extracted the textures to.
   - `Create Materials:` should be the `/Materials/` subfolder within your UE4 level folder.
   - `Parent material:` should be your copy of the included `MM_T3D`.
   > To get a reference to the parent material use `Right-Click > Copy Reference` in the content browser, then paste the result into the widget field.

9. Press `Make Material Instances`

![](https://imgur.com/TVOZElT.png)

10. Open the `/Materials/` folder, filter by `Material Instances` and confirm the Material instances and textures have been created/imported.  
`Save All`

![](https://imgur.com/ZqOheNQ.png)

## UE4 BSP Import

1. Open your UE4 level if not already.

2. In the `Place Actors` tab add a BSP box to the level.  
Set the position to `0,0,0` and the scale to `200,200,200`

> This brush needs to encompass the entire imported level of brushes so they can subtractive cut into it.

![](https://imgur.com/pjaR3qF.png)![](https://imgur.com/V9JUXOg.png)

3. If it's not open already; In your UE4.27 project run `EUW_T3D_ActorImporter`  
For `BSP _UE4.T3D:` add the path to the exported levels _UE4.T3D if it's not already filled out.
Run `Read Materials` if not done earlier or the widget was re-opened.

4. In the `Fixed materials T3D:` section select-all (CTRL+A) then copy the text to your clipboard.

![](https://imgur.com/G8PIcu8.png)

5. Bring your level's viewport into focus, then Edit > Paste (CTRL+V) the BSP into your map.

6. If you've followed along correctly your level should now be imported with actors and brush geometry with materials assigned.

> You'll note texture alignment on BSP is misaligned.  
For Rainbow Six maps at least, a good starting point is to select everything in your map with `CTRL + A`  
Then under the details window, go to the Surface Properties and enter in `U 2.56 V 2.56` to the Scale, then press `Apply`

![](https://imgur.com/Bao3mpz.png)

## Terrain to Landscape

> Prerequisites: 
- [TerreSculptor 2.0](http://www.demenzunmedia.com/home/support-archive/) (2.0 is free, found on the support page.)  
- Photoshop for scaling. Or another image editor that supports 16-bit.

1. Go to your old game's `.../system/` folder and open the editor; SwatEd.exe or UnrealEd.exe etc.
2. Use File > Open and find your desired map in the (usually) `.../maps/` folder of the old game

> Note: Running these editors in an OS newer than Windows 7 will have issues. Notably selecting objects by clicking will freeze the program for some time, often depending on how much of the level is in view.

3. `Edit > Search for Actors...`

4. Find the terrain info. Double click to select it from the list.  
Open `Edit > Actor Properties` if not open.

5. Under `- Terrain Info` take note of the info, notably;
- TerrainMap
- TerrainScale

6. Under `- Display` note the combined value of `DrawScale` and `DrawScale3D`

7. Under `- Movement` note the `Location` (and rotation if not 0)

8. Open `View > Show Texture Browser`.

9. Using the drop downs find the texture from `step 5` `TerrrainMap`.

10. Right-Click the heightmap (TerrrainMap) and export it to your work folder.  
Also export any weight painted textures here if there are any.

11. Open TerreSculptor 2.0 and `Import Terrain` the heightmap you just saved
> `File > Import Terrain` if you skipped the load dialog.

> Change the file type to .bmp

![UnrealEd_iVPAlmUwm2](https://user-images.githubusercontent.com/26446469/188374144-9471c03a-e765-42fd-93fb-9b412c87c307.png)

12. `File > Export` select `PNG image` and use 16-bit grayscale. Put it in your work folder.

![UnrealEd_0R11lk8FIf](https://user-images.githubusercontent.com/26446469/188374825-7fa5febf-8fa3-4952-9309-5c5565bb3e5b.png)
![UnrealEd_FCh09Jv1wv](https://user-images.githubusercontent.com/26446469/188374867-dc9e08c0-ced9-4b32-a000-05a172f3f234.png)

13. If the X and Y from TerrainScale in `step 5` are not equal; open Photoshop. UE4 wont support different X and Y values.

14. Scaling is going to produce artifacts so you may wish to double your resolution. You'll need to account for that later.
> Use Bicubic when resampling or the default sharpening will break your heightmap.

15. From the `TerrainScale` work out the multiplication decrease needed to get from the large number to the small one.
> IE Your X,Y,Z is 120,150,35 so 120 / 150 = 0.8

16. Use `Image > Image Size...`, ensure the the paper-clip link is deactivated to enable non-uniform scaling and Resample is set to Bicubic. The Width/Height value should be pixels.  
Multiply the smaller X or Y axis Width or Height by the above muliplier ratio. Press OK.

17. Open `Image > Canvas Size...`. The Width/Height value should be pixels. Change the smaller value to match the large one. Press OK.
> Optionally you can use the free Flaming Pear plugin `Filter > Flaming Pear > Solidify` to fill in the blank areas. (Double click the Background layer under the Layers window to unlock it before expanding the canvas, then use the filter. Right-click and flatten the layer after)

18. Save your image as a .png
> If the option isn't there, flatten your layers first.

19. Use a similar process to scale weight paint masks.

20. In UE4 open your level and switch to landscape mode (Shift + 2)

21. Under Manage, open `New` if not already then select `Import from File`.

22. Specify your .png either exported from TerreSculptor (if no XY scaling needed or Photoshop.)  
Use the values from steps `5 > 7` as a start. 
`Import`

> You can do math in the value boxes if needed. EG; `Z scale``/2`

22. You'll need to figure the corrective scaling and positioning out on your own but that should have been a good starting point.

23. Once you have your material and layers setup using UE4 you can import weight masks to your paint layers by right-clicking them under the landscape `Paint` tab and importing them.