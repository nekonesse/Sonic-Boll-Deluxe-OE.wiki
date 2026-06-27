**Extensions** are a new mod type added in 2.1.6. They allow modders to run code natively throughout the entire game, giving them full control over what they can modify, while also being able to apply multiple extension mods at once.

Extensions can be easily created by making a single .gml file in the ``SBDX_mods/extensions/`` folder.
They work pretty similarly to charms by the fact they both use #defines for different events, though said events work very differently from charms.

Most extensions are enabled by default, but you can easily disable them in the Mod Loader menu. Do note that the game needs to be restarted in order for the changes to be applied.

# Extension Events

## Data
``#define data``

This is used to set the display name and description of the extension inside of the Mod Loader menu.
To set the display name, you must set a variable called ``name`` to a string.
To set the description you must set a variable called ``desc`` to a string.
***
Example:
```gml
#define data
name = "Example Extension"
desc = "This is the description of this Example Extension!"
```
***

## Start
``#define start`` or ``#define create`` (both work!)

This event gets triggered on bootup of the game.
_Keep in mind this event gets ran in the ``globalmanager`` object, so you can easily set and read variables between events without using globals!_

## Step 
``#define step``

This event get triggered every frame during the entire game, including the level editor!
_Keep in mind this event gets ran in the ``globalmanager`` object, so you can easily set and read variables between events without using globals!_

## Draw
``#define draw``

This event allows you to draw graphics on the screen, and gets ran every frame during the entire game, including the level editor!
_Keep in mind this event gets ran in the ``globalmanager`` object, and before the ``screen_draw()`` function gets called._