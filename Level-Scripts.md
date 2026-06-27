Level Scripts are a new way to create more complex levels, while requiring no extra mod dependencies!
You can make a level script by creating a folder called ``Level Pack Scripts`` (caps sensitive!) in the level pack of your choice, and creating a .gml file.

To use a level script, you must place a Script Block in the level editor, and change its Script Name variable to the filename of the .gml file.
(For example, if you had a ``test.gml`` script, you would simply put ``test`` as the Script Name)

To code a level script is pretty easy, as it works pretty similarly to Extensions, using a few predetermined events that get triggered and can execute any code.

# Level Script Events
## Start
``#define start`` or ``#define create`` (either works!)

Gets ran when the level first starts.

## Step
``#define step``

Gets ran every frame during the level.

## Draw
``#define draw``

Gets ran every frame during the level, and allows you to draw graphics on screen.

## Trigger
``#define trigger``

Script Blocks have an optional Channel ID variable that can be changed in lemon, when the configured Channel ID is activated via other means (say, a Signal Communicator or Button), this event will trigger during the duration that the Channel ID is active.

