
# Tutorials

Everything you need to know!
If anything is missing, please report it on the 'Issues'-tab, thanks.

There's also a video-based tutorial series in the works.
it's coming soon™

### Events, events, events...

Yes, we're using events to handle basically everything.
They work fairly quick, are (mostly) easy to use and are easily understood.
They're also greatly optimized, generating (almost) no overhead.

## Creating your 1st Sub-Level

### Creating the Scene

Start by going to the toolbar and selecting 'File' and then 'New Scene'.
In the 'Create New Scene'-window select the 'Sub-Level Template'-scene.
This will then open the explorer. In there create a name, following the Sub-Level naming convention and press 'Save'.
Wait until your newly created level is loaded and selected as the active scene.

### Working inside the Showroom-Manager

The Showroom Manager is a huge tool and might look frightening at first.
It's fairly easy to use though. It's also the only Larger System you need to activly use, all othere's are controlled by the Showroom-Manager.

#### Sub-Level Features

This is where you should start.
Start by changing the 'Sub-Level Name', 'Sub-Level Sub-Title', and the 'Sub-Level ID'.
You'll also need a 'Sub-Level Home Camera' this marks the position, rotation, and FOV for the player to move to and to return to.
You're also able to create 'Function-Blocks', which define what should happen, once the level gets loaded.

The 'Project Settings'-tab allows you to toggle certain debugging features, as well as features used in certain use cases.

- 'Only Level in Build' 
	- This enables the loading screen, it also downloads data from Fairtouch
- 'Show Debug Messages'
	- This enables all Showroom-System related debug messages. (there's a lot going on, it's normal to have 100+ messages in a Sub-Level)
- 'Open Sidebar Menu'
	- This is used, if a Sub-Level uses a different form of sidebar interaction (i.e Ipad)
	- The Sidebar is technically still there, just hidden.






#### Use-Case Features
#### Using the General Menu
#### Using Bullet Points
#### Using the Focus Menu
#### Using the Timeline Stepper
#### Using the MLVP

## Naming Conventions are your Friends

Naming Conventions follow an easy prefix-snake-case-based style.
Prefixes are locked to 3 letters and need to be all uppercase.

#### Assets:

```<OBJ>_<Object-Name>_<Additional-Name>.<filetype>```

#### Meshes:

```<MSH>_<Object-Name>_<Additional-Name>_<Mesh-Name>```

#### Textures:

```<TEX>_<Object-Name>_<Additional-Name>_<Material-Name>_<Texture-Map-Identifier>.<Filetype>```

#### Materials:

```<MAT>_<Material-Name>_<Additional-Name>```

#### Render-Textures:

```<RTX>_<Render-Texture-Name>```

#### Videos:

```<VID>_<Video-Name>.<Filetype>```

#### Examples:

TEX_Sinumill500_Gearing_BaseColor.png

MSH_Sinumill500_HDIDisplay

MAT_Sinumill500_GlossyWhitePaint

RTX_Sinumill500_UI_Overlay

VID_Sinumill500_UI_Video


## I've done goofed, what now?

Strictly speaking, there's no way to actually break the entire system and to start back and square one.
The only known 'game-breaking'-bugs are related to updating projects to newer Showroom-system versions (i.e Legacy 2.0 -> 3.0 and beyond).

If you're able to find any smaller bugs or 'game-breaking'-bugs, then please report them and post them onto the 'Issues'-tab.
