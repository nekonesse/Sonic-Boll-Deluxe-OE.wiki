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

## Level Initialization
``#define level_init``

Gets ran when the level first starts, but before important data gets initialized.
(Runs before Start)

## Level End
``#define level_end``

Gets ran when the level ends.

IMPORTANT DISTINCTION:
This does NOT get ran when the *room* ends (i.e quitting), only when the level is "completed" and the player moves onto the next level.

## Trigger
``#define trigger``

Script Blocks have an optional Channel ID variable that can be changed in lemon, when the configured Channel ID is activated via other means (say, a Signal Communicator or Button), this event will trigger during the duration that the Channel ID is active.

# Examples
## Custom Jumping Enemy
This level script creates an enemy that jumps at the same time as the player.
```gml
#define create
child = instance_create(x,y,enemydummy)
did_jump = false;
do_delay = false;
delay = 10;

#define step
var p;
p = nearestplayer();
if (p) {
    if (p.jump) && (p.vsp < 0) && (child.grounded) && !(do_delay) {
        delay = 10;
        do_delay = true;
        did_jump = false;
        going_down = false;
    }
    
    if (did_jump) && !(p.akey) && (child.vspeed < -2.6) {
        child.vspeed = -2.6;
    }
}

if (do_delay) {
    delay = max(delay-1, 0);
    if !(delay) && !(did_jump) {
        delay = 5;
        did_jump = true;
        do_delay = false;
        child.vspeed = -6;
        child.grounded = false;
    }
}

if !(child.grounded) && !(p.jump) {
    did_jump = false;
    do_delay = false;
    going_down = false;
    delay = 10;
}

x = child.x;
y = child.y;
```
