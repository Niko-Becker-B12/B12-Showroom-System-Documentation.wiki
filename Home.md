## UPDATE IS CURRENTLY UNDERWAY


# B12 Showroom System

Welcome to the B12 Showroom System Documentation!

The currently online and useable Version is **3.5.7**!


## Showroom System Architecture
![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/6603e173622addeb0aa187db13d035104640565e/Documentation%7E/com.b12.showroom.systemArchitecture.svg)
insert explenation here.

## Showroom Manager

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/ShowroomManager_1.png)![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/ShowroomManager_2.png)
### Name Spaces

#### Showroom

This contains everything that's related to the creation of a Sub-Level.

#### Showroom.WorldSpace

This contains everything that's related to world-space UI.

#### Showroom.UI

This is currently not an actuall name space.
It's related to the new UI update coming with Showroom-System V4.0.0,
and will contain everything from the standard UI to the new dockable elements.

## User Interface

### Sidebar

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/UI_Sidebar.png)
- Sub-Level title (max. length of 25 characters, including spaces)
- Sub-Level subtitle (max. length of 35 characters, including spaces)
- Use-Case buttons (max. length of 25 characters, including spaces)
	- Use-Case indented buttons (max. length of 20 characters, including spaces)
	- Use-Case button icon (greyed out if not active)
- Toggle sidebar visibility

### General Menu

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/UI_GeneralMenu.png)![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/UI_Tooltip.png)
- Play button
- Pause button
- Restart button
- Toggle transparency mode button
- Toggle drag mode button
- Switch camera position dropdown
	- If there's more then three (3) camera position buttons inside the dropdown, the dropdown switches to a list.
- Return to Use-Case-/Sub-Level-Home position

### Focus Menu

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/UI_RightSideMenu.png)
- Return object button
- Reset object rotation button
	- This button will change it's icon once the event "OnObjectRotation" is called.

### Bullet Points

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/UI_BulletPoints.png)
- Title (max. length of 25 characters, including spaces, per line)
- Subtitle (max. length of 25 characters, including spaces, per line)
- Textbox (max. length of 40 characters, including spaces, per line)

### Timeline Stepper

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/Stepper.png)
- Timeline slider
- Step-Points

### Multi-Layer-Video-Player™ (MLVP)

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/MLVP.png)
- Play button
- Pause button
- Restart button
- Close button
- Timeline slider
- Chapter markers
- Volume slider
- Toggle 2nd layer (possible to allow for more layers through an unused menu)
	- This menu holds layers in a similar fashion as photoshop
- Toggle Side-by-Side view
- Side-by-Side slider
	- Uses a hidden slider to move the "barrier" between the two video layers.
	- Uses some quick math to stretch/offset the video planes to make it look correct.

### Button Behavior Script

![](https://raw.githubusercontent.com/Niko-Becker-B12/B12-Showroom-System/946f4b59d5b32bdbb39cd9bed5183105cbfd6485/Documentation%7E/img/ButtonBehavior.png)
## Player

## World-Space-UI

## The Future

So, what's planned for the future?

First of all, "Codename: Docking-Elements" will change the way we're doing UI.
It will integrate a System that generates entire UI-Systems on the fly with as little user engagement as possible.
Updates coming soon™.

### 4.0.0: