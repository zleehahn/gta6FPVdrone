FPV DRONE FOR GTA VI - TEST VERSION 11
======================================
Fly an FPV drone with real-style handling around the city, seen through its own camera.
It is an early version: expect rough edges, and please report them.

NEW IN THIS VERSION
  - Camera filters: CCTV, thermal, night vision, infrared, black and white, old film, VHS tape, analog
    FPV (it breaks up with distance), neon and cold. Page Up and Page Down in flight, or R2 and L2.
    The picture goes back to normal when you return to your character.


YOU NEED
  - GTA VI on PC, in story mode, offline. Do not use it online.
  - A mod loader that runs ViceHook plugins (.asi).
    Earlier versions ran on LarpMoreBetter 0.8.1 and on Tequila with VISE switched on, with game build
    1.0.2.1. Others may not work.
  - A PS5 controller (other gamepads should work too), or an RC radio that connects by USB as a
    joystick. Only one BETAFPV radio has been tested.


INSTALL
  1. Close the game.
  2. Copy FpvDrone.asi into your plugins folder.
     LarpMoreBetter:  bin\plugins
     Tequila:         mods   (or add it in the launcher's mod manager)
     Other loaders:   the folder their .asi mods go in
  3. Start the game.
Save your game first. Story missions are best avoided while testing.


FIRST FLIGHT WITH A PS5 CONTROLLER
  1. On foot, open the phone and choose FPV Drone (the orange drone icon, after the game's apps).
     The phone goes away and you see through the drone.
  2. Pull the left stick all the way down once, then push it up to take off.
     In the middle, the drone roughly holds its height.
  3. It levels itself. D-pad right changes the flight mode: angle (as it starts), acro (like a real
     FPV drone), hover (easiest: let go and it stays where it is).
  4. Hold circle for a second to go back to your character.

FIRST FLIGHT WITH A RADIO
  Plug it in by USB, in joystick mode, before you open the app. It is then used by itself.
  Follow the messages on the screen: move each stick, then the toggles for the drone speed, for
  carrying on after a crash, and for the target lock. T skips the toggles.

If there is no app on the phone, press F5 on foot to launch, and please tell us.


CONTROLS IN FLIGHT
  PS5 controller     Keyboard
  Left stick                      Throttle (up, down) and turn
  Right stick                     Tilt forward, back and sideways
  Hold circle        B            Back to your character
  Circle             C            Carry on from where you crashed
  Cross              R            Back to the launch point, with a fresh battery
  Square             1  2  3      Slow, medium or fast drone
  Triangle           Space        Move your character to the reticle
  L1                 L            Lock on to a target, or let go
  R1                 H            Show or hide the drone's display and the minimap
  D-pad left         N            Drone noise on or off
  D-pad right        M            Flight mode: acro, hover, angle
  D-pad up, down     Up, Down     Camera tilt
                     K            Drone body on or off, to see it in windows
  R2, L2             Page Up, Page Down
                                  Next or previous camera filter
                     F5           Change between PS5 controller and radio
                     O            Set up the radio's sticks again
                     T            Set up the radio's toggles again, or skip that
Your character stands frozen and protected while you fly. The keyboard does not reach the game,
Esc included: press B first.


GOOD TO KNOW
  - Display and noise stay as you left them, also the next day. If either is missing, try H and N.
  - With a PS5 controller, keep the VISE menu closed while you fly: its buttons work the drone too.
  - People sitting or leaning don't stop to watch, they only run. Story characters and police don't react.
    To switch reactions off, set reactions=0 as below.
  - If the target slips out of the small picture when you turn, change small_picture_delay (50 to start
    with, 0 to 200). lock_turns_camera=1 turns the camera to the target instead. hit_shake=0 stops the shake.
  - In hover mode the drone lifts off by itself once the throttle has been all the way down. To land, change
    to angle mode. It rises over steps and low walls, but doesn't avoid high walls, people or cars.
  - hover_height=100 is how low hover mode goes, in cm. person_reach=40 is how near a pass counts as a hit
    on a person, in cm; 0 means only a real touch.
  - Glass is solid until something breaks it. The drone only breaks car windows.
  - Hitting people at speed knocks them out and can bring the police. In a mission it could
    make you fail. To switch it off, set knockouts=0 as below.
  - filter=0 is the camera filter, 0 (off) to 10. H also hides the lettering of CCTV and VHS tape.
  - people_push=100 is how far knocked out people fly, 0 to 200. 0: they drop where they stand.
  - Each of these turns one thing off: reactions=0 (people and drivers), car_damage=0 (dents, windows,
    alarms), hit_markers=0, hold_phone=0 (looking at the phone).
  - Settings are kept in FpvDrone.ini, beside FpvDrone.asi. It appears when you first change
    something, or you can make it yourself:
        [settings]
        knockouts=0
        reactions=0
        volume=40


REMOVE
  Close the game and delete FpvDrone.asi and FpvDrone.ini.


REPORTING A PROBLEM
  Please say:
  - what you did and what happened, with a picture or clip if you can
  - your mod loader and its version, and your controller or radio
  - the lines with [FpvDrone] in the loader's log (LarpMoreBetter: bin\vise.log, Tequila:
    native\vise.log). The log is replaced each time the game starts, so copy it first. Send only
    those lines: the rest can show your Windows user name.
  Most useful to know: do all ten filters show, is any too strong or too weak, is the picture normal
  again after returning with one on, do people fly the right way and about as far as you would expect, does the
  drone's body show in windows and mirrors and stay out of your view, do you see the display, does hover mode hold its height and stay clear of the
  ground, do near passes on people count as they should, does the small picture show the locked
  target and its arrow, do cars dent, do riders fall off, does the target lock hold, does the drone
  clip into cars, does your character look at the phone and put it away afterwards, does the phone
  app open the drone, do the PS5 buttons do anything else in the game while you fly, does the game
  stutter, and does the drone fly through anything solid?
