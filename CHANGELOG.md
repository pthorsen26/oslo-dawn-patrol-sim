# Change log

The version is shown at the top right of the start screen.

## 1.0.0-beta.4

- **Ingierstrandveien:** the smooth grey rock walls beside the road now look like broken rock, with blocks, ledges and a little moss.
- **Solveien:** the ragged green strip beside the road at 30.0 km is now a bank with bushes and an even asphalt edge.

## 1.0.0-beta.3

- **The road captains ride at the speed of the real groups.** Before, they were too slow. Group 1 now averages 28.9 km/h (was 27.2) and Group 2 26.7 km/h (was 24.6). It takes more watts to follow them: for a 75 kg rider about 180 W in Group 1 (was 160) and about 150 W in Group 2 (was 130). If a group has become too hard, try Group 2 or Individual.
- **They brake and speed up in the right places.** Before, their speed came about three seconds late, so they carried too much or too little speed into bends and climbs. In a climb right after a bend, they no longer speed up again in the climb.
- **Lighter pedalling on the wheel.** While the captains hold you back, extra watts give no extra speed. The trainer now gets a little lighter then, like about 1 percentage point less gradient at most. It goes back to normal within a few seconds when you need your watts to stay with them, or when the gap opens. The gradient and the watts on the screen, your speed and the saved file are not changed by it. It is on from the start, and you can switch it off under “Ride settings”.

These changes have been tested with simulated trainers and simulated riders, not yet on real equipment.

## 1.0.0-beta.2

- **Trainers with standard FTMS: the simulator only says that it controls the resistance when the trainer has accepted it.** The start screen shows three things: connected, receiving power, and controlling resistance. If the trainer refuses, the simulator says so and what to do. You can ride anyway.
- Trainers that never answer still work, marked “resistance not confirmed”.
- A trainer that rejects a steep gradient gets the steepest one it accepts, and follows the road again as soon as it is less steep. If another app takes the trainer, the simulator asks for control again. If you stopped the trainer yourself, it is started again.
- After a lost connection, a trainer with standard FTMS gets the climb back over about four seconds instead of as a jump. The same happens when a trainer accepts commands again after refusing them.
- The dot for the trainer is green only when power is arriving and the resistance is controlled, or when the trainer only sends power.
- **FIT files:** the distance starts at 0 also when the ride starts somewhere else on the loop. Pauses are marked, also short ones, and do not count as riding time. Each lap is listed. The numbers on the screen, in the file and in a recovered ride are the same.
- **Strava:** connecting only asks to upload rides. Reading your segment times is asked for the first time you press “Fetch best times from Strava”. If you are already connected, everything works as before.
- Saving the FIT file is presented as the simple way. Strava is optional.

These changes have been tested with simulated devices and a simulated Strava, not yet on real equipment.

## 1.0.0-beta.1

First public version. A preview that was online before it had simpler trees and hedges and brighter greens.

- The whole 35.8 km Oslo Dawn Patrol loop in 3D, in one web page.
- Houses, hedges and fences along the road, with colours and property boundaries partly read from open street images (Vegbilder and Mapillary).
- Trees, shrubs and hedges with leaves and branches, in calmer greens set by comparing with photographs of the real roads.
- Smart trainers over Bluetooth (FTMS, the Zwift protocol, or power only), heart-rate straps and Zwift Ride controllers.
- Virtual gears, or the ordinary gears on the bike.
- Three modes: Individual with ghosts of your own best times, Group 1 and Group 2 behind two road captains, with a free sprint at Svartskog.
- Rides saved as FIT files, with optional upload to Strava through your own key.
- Reports of problems and ideas, filled in by the simulator.
- User manual.
- Full list of sources, now also the photographs and facts behind the landmarks, and the sculpture the start statue is modelled on.

Tested on real equipment (Chrome on Windows): the original Wahoo KICKR CORE, Zwift Ride controllers, a Bluetooth heart-rate strap, upload to Strava, and reconnecting by itself after the trainer lost power. Other trainers with FTMS, power-only trainers and power meters, the ordinary gears on the bike, and fetching best times from Strava should work, but are not tested on real equipment yet.
