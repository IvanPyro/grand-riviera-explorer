# Grand Riviera Princess Explorer – draggable pins and GPS destinations

Upload every file in this folder to the root of the existing GitHub Pages repository, replacing files with the same names, then commit.

The existing site URL stays the same. The app keeps the same localStorage key and location data format, so existing saved locations and edits in the same browser are preserved. Export a backup before updates as a precaution.

## New features
- Press and drag a map marker to reposition it. The visual pin position saves automatically.
- Each location's latitude/longitude is independent from its visual map position.
- Start GPS and select a location with coordinates to see live distance and compass direction, plus a walking-directions link.
- When GPS is active, adding a location pre-fills the current coordinates; the Edit screen also has a button to capture the current GPS fix.
- No three-point calibration is required for distance/direction/arrival alerts.

Note: displaying a live YOU dot directly on the resort drawing still requires a georeferenced map or a map-to-GPS alignment. GPS coordinates alone can calculate distance and direction to destinations, but cannot infer where a point belongs on an unreferenced image.


## Map marker safety
The map opens in Browse mode. Dragging a pin is disabled by default. Turn on 'Edit map pins' to reposition markers; turn it off to browse normally.
