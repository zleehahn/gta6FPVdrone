FPV DRONE FOR GTA VI - TEST VERSION 2
=====================================
Fly an FPV drone with real-style handling around the city, seen through its own camera.
It is an early version: expect rough edges, and please report them.

NEW IN THIS VERSION
  - Start it from an FPV Drone app on the in-game phone.
  - PS5 controller controls. No radio needed.
  - F5 now changes between the PS5 controller and a radio. It no longer brings you back: B does.
  - Better built-in sounds. The one file has everything it needs.


YOU NEED
  - GTA VI on PC, in story mode, offline. Do not use it online.
  - A mod loader that runs ViceHook plugins (.asi).
    The version before this one ran on LarpMoreBetter 0.8.1 and on Tequila with VISE switched on,
    with game build 1.0.2.1. Others may not work.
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
  3. It levels itself. D-pad right turns that off, to fly like a real FPV drone (acro).
  4. Hold circle for a second to go back to your character.

FIRST FLIGHT WITH A RADIO
  Plug it in by USB, in joystick mode, before you open the app. It is then used by itself.
  Follow the messages on the screen: move each stick, then the toggles for the drone speed, for
  carrying on after a crash, and for the display. T skips the toggles.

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
  R1                 H            Show or hide the drone's display and the minimap
  D-pad left         N            Drone noise on or off
  D-pad right        M            Self-levelling (angle) or acro
  D-pad up, down     Up, Down     Camera tilt
                     F5           Change between PS5 controller and radio
                     O            Set up the radio's sticks again
                     T            Set up the radio's toggles again, or skip that
Your character stands frozen and protected while you fly. The keyboard does not reach the game,
Esc included: press B first.


GOOD TO KNOW
  - Display and noise stay as you left them, also the next day. If either is missing, try H and N.
  - With a PS5 controller, keep the VISE menu closed while you fly: its buttons work the drone too.
  - Glass is solid until something breaks it. The drone does not break it.
  - Hitting people at speed knocks them out and can bring the police. In a mission it could
    make you fail. To switch it off, set knockouts=0 as below.
  - Settings are kept in FpvDrone.ini, beside FpvDrone.asi. It appears when you first change
    something, or you can make it yourself:
        [settings]
        knockouts=0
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
  Most useful to know: does the phone app open the drone, do the PS5 buttons do anything else in the
  game while you fly, does the game stutter, and does the drone fly through anything solid?
