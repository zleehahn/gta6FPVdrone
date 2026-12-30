FPV DRONE FOR GTA VI - TEST VERSION 1
=====================================
Fly an FPV drone with real-style handling around the city, seen through its own camera.
It is an early version: expect rough edges, and please report them.


YOU NEED
  - GTA VI on PC, in story mode, offline. Do not use it online.
  - A mod loader that runs ViceHook plugins (.asi).
    Tested only with LarpMoreBetter 0.8.1 and game build 1.0.2.1. Others may not work.
  - An RC radio that connects by USB as a joystick, or a gamepad.
    Tested only with one BETAFPV radio.


INSTALL
  1. Close the game.
  2. Copy FpvDrone.asi into your plugins folder.
     LarpMoreBetter:  bin\plugins
     Other loaders:   the folder their .asi mods go in
  3. Start the game.
Save your game first. Story missions are best avoided while testing.


FIRST FLIGHT
  1. Plug your radio in by USB, in joystick mode, BEFORE launching.
  2. On foot, press F5.
  3. With a new radio, follow the messages on the screen: move each stick, then the
     toggles for the drone speed, for carrying on after a crash, and for the display.
     Press T to skip the toggles.
  4. Pull the throttle all the way down to arm, then raise it.
  5. F5 brings you back. Your character stands frozen and protected while you fly.
Never flown acro? Press M for angle mode, which levels itself, and 1 for the slow drone.


CONTROLS
  F5            Launch or return
  1  2  3       Slow, medium or fast drone, also in the air
  M             Acro or angle mode
  C  / pad B    Carry on from where you crashed
  R  / pad A    Back to the launch point, with a fresh battery
  Space         Move your character to the reticle
  H             Show or hide the drone's display and the minimap
  N             Drone noise on or off
  Up, Down      Camera tilt (d-pad on a gamepad)
  O             Set up the radio's sticks again
  T             Set up the radio's toggles again, or skip that
Gamepad: left stick is throttle and yaw, right stick is pitch and roll.
While you fly, the keyboard does not reach the game, Esc included. Press F5 first.


GOOD TO KNOW
  - Glass is solid until something breaks it. The drone does not break it.
  - Hitting people at speed knocks them out and can bring the police. In a mission it could
    make you fail. To switch it off, set knockouts=0 as below.
  - This package has simple made-up motor sounds and a standard font.
  - Settings are kept in FpvDrone.ini, beside FpvDrone.asi. It appears when you first change
    something, or you can make it yourself:
        [settings]
        knockouts=0
        volume=40
        use_radio=0
    use_radio=0 is for when another joystick or wheel is taken for a radio.


REMOVE
  Close the game and delete FpvDrone.asi and FpvDrone.ini.


REPORTING A PROBLEM
  Please say:
  - what you did and what happened, with a picture or clip if you can
  - your mod loader and its version, and your radio or gamepad
  - the lines with [FpvDrone] in the loader's log (LarpMoreBetter: bin\vise.log). The log
    is replaced each time the game starts, so copy it first. Send only those lines: the
    rest can show your Windows user name.
  Most useful to know: does your radio work, does the game stutter, and does the drone hit
  anything invisible or fly through anything solid?
