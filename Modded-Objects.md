Modded Objects are a new mod type added in 2.1.6. These allow you to make fully custom objects that you can place and configure in the level editor like any other!
To install modded objects, make sure they are placed within the ``SBDX_mods/objects/`` directory.
To access modded objects in the level editor, you can simply click on the 'Modded' tab at the bottom next to the other objects!

To create a modded object, simply create a new folder in the objects mod directory. The name of your folder is used as the Unique Identifier for the object, so make sure you don't plan to change it after it's done! (aka. don't add version numbers to the folder name)
In your new object folder, create an ``object.gml`` file and a ``lemon.ini`` file. (the latter of which, only if you want it to be placeable in lemon! it's optional.)

Modded Objects work very similarly to Level Scripts, but with alot more possibilities. In the ``object.gml`` file, you can use #define to run new events that are ran both outside and inside the game. And the ``lemon.ini`` is used for registering your modded object to the Modded tab in the level editor, and configuring how your object should appear when selecting it from the Modded tab!

Modded Objects also have a ``myobjdir`` variable by default that automatically points to their object folder! Very handy for easily registering new assets.

# Modded Object Events
## Data
``#define data``

Ran when the modded object is first registered on bootup, used for potentially registering any outside global resources you may require. Though otherwise, very niche.
## Object Type
``#define object_type``

Used for configuring the base behavior of this modded object, This define should only contain a simple short string being anything from this list:
- enemy
   - Inherits generic enemy logic and player interaction, like an Enemy Dummy object. Custom Enemies gain access to the ``#define on_carry`` and ``#define carry_release`` events if the ``carryable`` variable is ``true``.
- collider
   - Becomes solid like a block. Players, Enemies, Projectiles, and other entities will collide with this.
- phaser
   - Becomes solid like a block, but only from the bottom. Players, Enemies, Projectiles, and other entities will collide with this.
- barrier
   - Similar to collider, but players cannot use climbing moves/teleport on it.
- moving
   - Same as collider, but should be used instead ideally if your modded object can move. Entities will be carried accordingly when moved.
- movingphaser
   - Same as phaser, but should be used instead ideally if your modded object can move. Entities will be carried accordingly when moved.
- hittable
   - Acts like a generic bumpable block (i.e Brick or Item Box). Custom Hittables gain access to the ``#define hitblock`` event.

If the given string is not any of these, or the event simply is not registered. The modded object will have no custom properties, like a Static Dummy.
## Create
``define create``

Ran when the modded object is first created. (or the reloadobject console command is used!)

## Step, End Step, Begin Step
``#define step`` ``#define step_end`` ``#define step_begin``

Ran during every frame in the level.
Begin Step is ran before Step events for all objects, and End Step is ran after Step events for all objects.

## Draw
``#define draw``

Ran during every frame in the level. 
Used for rendering graphics in the level.

## Draw GUI
``#define draw_gui``

Ran during every frame in the level. 
Used for rendering graphics on the screen's HUD during the level.

## Cleanup
``#define cleanup``

Ran when either the object is destroyed or the level ends.
Used for properly freeing up data from memory that is no longer needed (i.e, added sprites or created data structures).

## Deloaded
``#define deloaded``
Ran when Custom Objects are reloaded with the console.
Used for properly freeing up data from memory that is no longer needed (usually stuff initialized during the ``#define data`` event).

## Lemon Display
``#define lemon_display``

Ran when the object is drawn on the level editor canvas.
Do note: For performance reasons, this event is not triggered every frame. Instead, it's only activated when a canvas update happens. (i.e updating an object's property or placing a new object)

Also, the ``x`` and ``y`` position should be multiplied by 16 when drawn, to be snapped to the proper position as the object on the canvas.

## Lemon Preview
``#define lemon_preview``

Ran when the object is currently selected and the pencil tool is held out.
Do note: the ``x`` and ``y`` position should be ``(curx*16)+off`` and ``(cury*16)+off`` respectively when drawn.
Also, the color of the drawn sprite should ideally use the ``selcol`` variable, and drawn with an alpha of ``0.5``, to better match other object in the level editor.

## Update Deities
``#define updatedeities``

This is very similar to the Lemon Display Event, though ran slightly more often. should be used for stuff like updating sprites/frames depending on properties and not drawing.

## Edit Object Data Names
``#define editobjdataname``

Ran when the object is right clicked, to open the property dropdown.
Used for properly setting the displayed options.

Use ``argument0`` to get the slot on the dropdown that is being updated (0-11)
Use ``argument1`` to get the data values assigned to that data slot.
Assign the ``global.cobjectreturn`` variable to set the proper display name for the slot, ideally using ``exit`` to quit the event after doing so.

Example:
***
```gml
#define editobjdataname
i = string(argument1)
type = argument0

if (type==2) {
	global.cobjectreturn = "Offset X: " + i;
	exit;
} else if (type==3) {
	global.cobjectreturn = "Offset Y: " + i;
	exit;
} else if (type==1) {
	if i=="1" global.cobjectreturn = "Color: Red";
	if i=="2" global.cobjectreturn = "Color: Blue";
	if i=="3" global.cobjectreturn = "Color: Green";
	if i=="4" global.cobjectreturn = "Color: Yellow";
	if i=="5" global.cobjectreturn = "Color: Purple";
	else global.cobjectreturn = "Black";
	exit;
}
```

***
## Edit Object Menu
``editobjmenu``

Ran when any property on the object's property dropdown is pressed.
Used for setting data variables to desired options.

Use ``argument0`` to get the slot on the dropdown that is being updated (0-11)
Use ``argument1`` to get the data value currently assigned to the data slot (before being modified).
Assign the ``global.cobjectreturn`` variable to set the proper display name for the slot, ideally using ``exit`` to quit the event after doing so.
***
Example:
```gml
val=argument1
type=argument0

if (type==2) {
	global.cobjectreturn = get_string("Object's X Offset",val)
	exit;
} else if (type==3) {
    global.cobjectreturn = get_string("Object's Y Offset",val)
    exit;
} else if (type==1) {
    i=show_contextmenu("Color Chosen:|-|Red|Blue|Green|Yellow|Purple|Black",0)

    if (!i) global.cobjectreturn = val
    else global.cobjectreturn = string(i-1)

    exit;
}

//Other data slots are unused, so set it to nothing important.
global.cobjectreturn = "----"
```

***

## Lemon Data
#define lemon_data

Ran when the object is first registered in lemon (only if there's a lemon.ini), or when Custom Objects get reloaded with the console.
Used for setting the default data values for each data slot you want to use.

Use ``argument0`` to retrieve the slot that is being passed (0-12), ideally using a switch statement to add each slot you want. Unused slots that are not defined are set to a blank string ``""`` by default.

***
Example:
```gml
#define lemon_data
switch(argument0) {
	case 1: global.cobjectreturn = "0" break;
	case 2: global.cobjectreturn = 0 break;
	case 3: global.cobjectreturn = true break;
}
```
***

## Hit Block
``#define hitblock``

Ran when the block is bumped.
Only usable if the modded object's object type is set to ``hittable`` in ``#define object_type``. (refer to the Object Type event near the top)

***

## On Carry
``#define on_carry``

Ran when the enemy is picked up (if applicable)
Only usable if the modded object's object type is set to ``enemy`` in ``#define object_type`` and the ``carryable`` variable is ``true``. (refer to the Object Type event near the top)

***

## Carry Release
``#define carry_release``

Ran when the enemy is thrown after being carried (if applicable)
Only usable if the modded object's object type is set to ``enemy`` in ``#define object_type`` and the ``carryable`` variable is ``true``. (refer to the Object Type event near the top)

***

# Registering a Modded Object in Lemon
If your custom object's folder contains a ``lemon.ini`` file, it will be registered in the level editor's Modded object tab. Allowing you to place it in the editor.

This requires a bit of setup though:
You must create a ``[lemon]`` section at the top of the INI file. 
From there, you can add multiple variables relating to configuration of how the object should appear in Lemon.
- ``displayname``
 - The name that displays when you have the object selected.
- ``description`` (optional)
 - The description that displays when you hover the object. If not set, it will be completely blank.
- ``palspritename``
 - The file name of the 32x32 PNG image that should be used for the modded object's button in the tab and hotbar. If the image is not 32x32, it will be stretched to fit.
- ``parent`` (optional)
 - The Unique Identifier (folder name) of a Custom Object previously registered, they will show up as a family together in the editor's hotbar.

Example ``lemon.ini``:
```gml
[lemon]
displayname=Custom Object Test
description=Testing the Description text
palspritename=box
```

# Functions related to Modded Objects
There are some functions available for using and creating modded objects easier. These can be ran outside and inside of modded objects.

## Create Custom Object
``create_custom_object(x,y,objid)``
This function can create a custom object of a specific type at the specified location.
It acts very similarly to ``instance_create(x,y,obj)`` but instead of an object index, the Unique Identifier for the Modded Object (folder name) should be passed as a string instead.

Returns:
> Object ID of the created object.

Example:
```gml
myprojectile = create_custom_object(x+8,y+8,"CustomObjectsCustomProjectile")
myprojectile.hspeed = 4*xsc
```

## Add Custom Sprite
``add_custom_sprite(fname,spritename,imgnumb,removeback,xorig,yorig)``

This function works exactly like the ``sprite_add()`` function with the inclusion of a unique String Identifier as the second argument associated for the sprite that is added.

Custom Sprites allow you to easily register sprites without needing a bunch of global variables and having to worry about memory leaks!

To prevent memory issues, Custom Sprites that are registered will be automatically cleaned up behind the scenes when the room ends.
Custom Sprites can also be fetched with other functions, so you dont always need a variable associated with the registered custom sprite, and this allows objects to fetch the same sprite as long as they have the correct Identifier associated with it!

If you add a Custom Sprite with an identifier that already exists, the old sprite will be removed from memory and replaced appropriately.

Returns:
> Sprite ID of the registered sprite

Example:
```gml
if !(custom_sprite_exists("box")) {
    sprite_index=add_custom_sprite(myobjdir+"box.png","box",0,0,0,0);
} else {
    sprite_index=get_custom_sprite("box")
}
```

## Delete Custom Sprite
``delete_custom_sprite(spritename)``
Deletes the sprite associated with the identifier given, and removes it from the Custom Sprite registry.

Returns: 
> Boolean (Whether or not deletion was successful)

## Get Custom Sprite
``get_custom_sprite(spritename)``
Fetches the Sprite ID associated with the identifier given.

Returns:
> Sprite ID, or spr_unknown if it fails to find a sprite

## Custom Sprite Exists
``custom_sprite_exists(spritename)``
This function returns whether or not a sprite associated with the identifier has already been registered.

Returns:
> Boolean

# Variables related to Modded Objects
- ``myobjdir``
  - Locates the modded object's path in the mods folder, allowing you to easily import assets in the object's folder.
- ``dont_deactivate``
  - If ``true``, the modded object will not be deactivated offscreen.
- ``carryable``
  - Defines whether or not the modded enemy can be carried. Only applicable if the modded object's type is ``enemy``.
- ``nostomp``
  - The modded enemy cannot be killed by stomping, but will still bounce the player. Only applicable if the modded object's type is ``enemy``.
- ``doesnthurt``
  - The modded enemy does not deal damage when collided with. Only applicable if the modded object's type is ``enemy``.