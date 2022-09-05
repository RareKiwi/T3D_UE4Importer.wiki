## Install:

Place extracted loose files somewhere in your projects __*`/Content/`*__

> Example: `/Content/T3D_UE4Importer/`

## Widget Prerequisites

* [Victory Plugin](https://forums.unrealengine.com/t/39-ramas-extra-blueprint-nodes-for-you-as-a-plugin-no-c-required/3448)  
   - Is needed but the main widget can be modified to not need it. The ImporterFBX widget requires the plugin to function. Recommended to install if your UE4 project supports running plugins. See [Editing Widget](#editing-widget) otherwise.  
   - To install, create a folder `VictoryPlugin27` in your project's `...\Plugins\` folder. Extract the downloaded zip into this folder. Start UE4 and enable the plugin (`Edit > Plugins`).  
* **Editor Scripting Utilities**  
    - Engine included plugin that may need to be enabled in UE4(`Edit > Plugins`).  

## Guide Prerequisites
* [UE4-T3DConverter](https://forums.unrealengine.com/t/tool-ue4-t3d-converter-for-bsp-brushes/4057)([Mirror](https://drive.google.com/uc?id=1JA8__aWtyCOZEmQXkwmSCT_SESt6y0At&export=download))  
* [UE Viewer](https://www.gildor.org/en/projects/umodel#files)  
* [Blender](https://www.blender.org/download/) and [Blender PSK plugin](https://github.com/matyalatte/blender3d_import_psk_psa/releases)  
   - To install the PSK plugin after downloading; Open blender, go to `Edit > Preferences : Add-ons`. Then press the `Install...` button and navigate to the downloaded zip. **Afterwards search for PSK and ensure the plugin is enabled.**



## Editing Widget
If you really can't use Victory Plugin, here's how to remove the nodes from EUW_T3D_ActorImporter.

In UE4 open EUW_T3D_ActorImporter in the content browser by double-clicking on it.

Switch to the Graph editor.
![UE4Editor_SqGD1KP9fa](https://user-images.githubusercontent.com/26446469/188359332-80c6b0cc-838f-4f73-b8c1-d0e3923c4178.png)

You should be able to follow the error messages to the nodes that need to be removed, however the sections marked in purple with "Victory" related comments can be removed.
![UE4Editor_7OUAU5tfm9](https://user-images.githubusercontent.com/26446469/188359449-38b5910c-7c70-4598-8cfd-cb1353edde5e.png)

Press compile and save. If it doesn't compile follow the error's if your able to, otherwise open an issue.
![UE4Editor_G3uq0fygN6](https://user-images.githubusercontent.com/26446469/188359516-4a3bcb3f-a489-43ad-af2c-fb4d8ba1e19a.png)
