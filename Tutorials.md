
# Tutorials

Everything you need to know!
If anything is missing, please report it on the [Issues-Tab](https://github.com/Niko-Becker-B12/B12-Showroom-System-Documentation/issues), thanks.

There's also a video-based tutorial series in the works.
Video tutorials are coming soon™.

## Events, events, events...

Yes, we're using events to handle basically everything.
They work fairly quickly, are (mostly) easy to use, and are easily understood.
They're also greatly optimized, generating (almost) no overhead.

If you're creating events yourself, please note that events you assign inside the editor can only hold one delegate,
events assigned inside a script can have as many delegates as you want/need.

One huge drawback is, that re-naming a function or changing its delegate type will break the event function (only applies to events set inside the editor, not inside a function).

## Creating your first Sub-Level

### Creating the Scene

Start by going to the toolbar and selecting 'File' and then 'New Scene'.
In the 'Create New Scene'-window select the 'Sub-Level Template'-scene.
This will then open the explorer. In there create a name, following the Sub-Level naming convention, and press 'Save'.
Wait until your newly created level is loaded and selected as the active scene.

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System-Documentation/main/Documentation%7E/img/New/NewSceneDialog.gif)

### Working inside the Showroom-Manager

The Showroom Manager is a huge tool and might look frightening at first.
It's fairly easy to use though. It's also the only Larger System you need to actively use, all others are controlled by the Showroom-Manager.

#### Sub-Level Features

This is where you should start.
Start by changing the 'Sub-Level Name', 'Sub-Level Sub-Title', and the 'Sub-Level ID'.
You'll also need a 'Sub-Level Home Camera' this marks the position, rotation, and FOV for the player to move to and return to.
You're also able to create 'Function-Blocks', which define what should happen, once the level gets loaded.

The 'Project Settings'-tab allows you to toggle certain debugging features, as well as features used in certain use cases.

- 'Only Level in Build' 
	- This enables the loading screen, it also downloads data from Fairtouch
- 'Show Debug Messages'
	- This enables all Showroom-System-related debug messages. (a lot is going on, it's normal to have 100+ messages in a Sub-Level)
- 'Open Sidebar Menu'
	- This is used, if a Sub-Level uses a different form of sidebar interaction (i.e Ipad)
	- The Sidebar is technically still there, just hidden.
	- If you want to press one of the hidden Use-Case buttons, use this function: 
	```c#
	//The given Index needs to be larger than -1
	PressUseCaseButtonWithoutNotice(int index)
	 ```

All settings for the Sub-Level are only active if no Use-Case is selected.

Some UI-related functions are not accessible through the Showroom-Manager.
This will change in the near future with the rework of the UI System.
The UI-Rework will probably become version 4.0.0.
It will also receive a new UI System for additional UI Elements/Panels.
Those will use a docking-like system.
Details will be announced here soon™.

#### Use-Case Features

Every Use-Case can change the player's settings.
Switching Use-Cases is easily done with the function:

```c#
SwitchUseCase(int index)
```

whereas using 

```c#
SwitchUseCase(-1)
``` 

will return you to the Sub-Level home.


#### Using the General Menu

The General Menu gets updated every time the Use-Case is switched.
It will also update in real-time.

The General Menu holds all globally used buttons like play, pause, restart, return home, etc.
All buttons have separate events on a per Use-Case basis.

Please keep in mind, that there are two events for the return home button.
The first one is used to return to the Use-Case-Home-Position, but only if the player moved away from the Use-Case-Home-Position.
The second one is globally defined inside the 'Sub-Level-Settings/General-Menu-Contents'-tab and gets used if the player is at the Use-Case-Home-Position and wants to leave the current active Use-Case.

##### Creating Custom General Menu Modules


#### Using Bullet Points

Bullet Points are 'Scriptable Objects' stored in a list on a per Use-Case basis.
Bullet Points have a title, subtitle, and contain a larger textbox, that is able to generate bullet point lists depending on the input.

With the current architecture, it's possible to have multiple Bullet Points per Use-Case, and with the 
function
```c#
ShowroomUI/UpdateBulletPointContainer(int index)
``` 
you're able to update/open the desired Bullet Points.
Even though it's possible to have multiple Bullet Points per Use-Case, 
Fairtouch currently only allows for one set of Bullet Points per Use-Case,
keep that in mind.

Function to close the active Bullet Points:
```c#
ShowroomUI/CloseBulletPointContainer()
``` 

#### Using the Focus Menu

The Focus Menu is used if the player is able to 'pick up' an object, rotate it, and then place it back.
It contains a back button and a reset rotation button.
All buttons use events.

Function for opening the Focus Menu:

```c#
FocusOntoObject(GameObject focusObj)
``` 

Function for closing the Focus Menu:

```c#
UnfocusObject()
``` 

Function for resetting the object's rotation:

```c#
ResetCurrentObjRotation()
``` 

For the best experience, the object should have a collider + the 'ShowroomRotateable'-script.
You also need to define a transform, this is used for the position and rotation, once the player starts focusing on an object.

#### Using the Timeline Stepper
#### Using the MLVP

#### Using the Button Behavior

The Button Behavior script is used for buttons and object interactions in general.
it's possible to use it on UI elements, but also on normal game objects.

#### Using the Toggle Behavior



## Naming Conventions are your Friends

Naming Conventions follow an easy prefix-snake-case-based style.
Prefixes are locked to 3 letters and need to be all uppercase.

### Assets

```<OBJ>_<Object-Name>_<Additional-Name>.<filetype>```

### Meshes

```<MSH>_<Object-Name>_<Additional-Name>_<Mesh-Name>```

### Textures

```<TEX>_<Object-Name>_<Additional-Name>_<Material-Name>_<Texture-Map-Identifier>.<Filetype>```

### Materials

```<MAT>_<Material-Name>_<Additional-Name>```

### Render-Textures

```<RTX>_<Render-Texture-Name>```

### Videos

```<VID>_<Video-Name>.<Filetype>```

### Examples

TEX_Sinumill500_Gearing_BaseColor.png

MSH_Sinumill500_Display

MAT_Sinumill500_GlossyWhitePaint

RTX_Sinumill500_UI_Overlay

VID_Sinumill500_UI_Video


## I've done goofed, what now?

Strictly speaking, there's no way to actually break the entire system and to start back and square one.
The only known 'game-breaking'-bugs are related to updating projects to newer Showroom-system versions (i.e Legacy 2.0 -> 3.0 and beyond).

If you're able to find any smaller bugs or 'game-breaking'-bugs, then please report them and post them onto the [Issues-Tab](https://github.com/Niko-Becker-B12/B12-Showroom-System-Documentation/issues).
