This is a walkthrough of how to utilize the widgets. The process and widgets were originally made for Rainbow Six 3: Raven Shield but also work with SWAT 4 and probably other games of the same era with an unreal editor.

## Process
* [Game Editor](https://github.com/RareKiwi/T3D_UE4Importer/wiki/Usage-Tutorial/_edit#game-editor)
* [UE Viewer FBX](https://github.com/RareKiwi/T3D_UE4Importer/wiki/Usage-Tutorial/_edit#ue-viewer-fbx)
* Blender FBX
* UE4 FBX Import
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

