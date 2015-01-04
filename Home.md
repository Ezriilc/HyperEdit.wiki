HyperEdit Change Log

- Land button now clearly is a toggle instead of just saying "Land/Release"
- Re-enable parsing of SI suffixes, so you can use them, but don't print things in SI format (so you'll never see them if you don't type them in)
- Massive GUI overhaul, lots of things changed internally here, but not much outwardly (except things like small X button instead of big close one)
- Integrated help system (hovering over labels shows text beneath the window, instead of having a huge help window). Help window got re-purposed to be the about window.
- Overhauled the teleportation system of the lander, hopefully less explodey.
- Made resources be individual sliders instead of "refill all" button.
- Ability to save planet locations (persists across restarts).

The following is in the Beta builds

- Added a HyperEdit button to the top right (where the resources/etc stuff is), so you don't have to hit alt-h anymore (but alt-h is still enabled).
- Re-added the Copy To Kerbin planet editor button (it got lost in the giant UI overhaul).
- Save window positions after you close them, so they open in the same spot.
- Disallow multiple windows of the same type (after the UI overhaul, you could open 50 HyperEdit windows, heh).
- Call onVesselSOIChanged (internal API).
- Fix resource draining when misc editor window is open (thanks to the user who reported).