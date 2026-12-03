# Grand Riviera Princess Explorer – GPS map position, clusters and zoom (v2.3)

Upload all seven files in this folder to the root of the existing GitHub Pages repository, replacing files with the same names, then commit. The website address stays the same.

## GPS position fix (v2.3)
- The YOU character can now appear with two well-spaced GPS-tagged locations instead of requiring three.
- Three or more non-collinear reference locations use the more accurate multi-point map fit.
- If three or more references are nearly in a straight line, the app falls back to a two-point alignment rather than failing.
- GPS status reports the number of references used and the alignment method, or explains what is missing.

## What's new
- **Live YOU character:** when GPS is active, the app estimates your position on the resort map using saved locations that have both GPS coordinates and correctly placed map pins.
- **Automatic map alignment:** at least three GPS-tagged reference locations spread around the resort are needed. The app fits a map-to-GPS transform from their saved latitude/longitude and map X/Y positions. This avoids asking each guest to walk around and manually calibrate the map.
- **Cluster badges:** nearby pins combine into a count badge such as ×2 or ×3. Tap the badge to choose the exact venue. Zooming in reduces clustering so nearby locations separate.
- **Zoom and pan controls:** +, − and reset buttons; zoom is limited to 350%. Drag empty map space to pan while zoomed in.
- **Edit-mode protection remains:** pins cannot be dragged in Browse mode. Turn on “Edit map pins” to move them. Clusters are expanded into individual pins in Edit mode.
- **Existing destination navigation, arrival alerts, location editing and local backup features remain.**

## Important accuracy notes
- The YOU marker is an estimate based on the GPS quality of the current phone and the accuracy of the saved reference pins. If the reference locations are poorly positioned or too close together, the app will explain why it cannot plot the marker.
- For best results, save GPS coordinates at three or more recognizable locations spread across the resort, and place each corresponding map pin exactly on the printed map location. Two points use a simpler scale-and-rotation alignment; three or more non-collinear points use a multi-point map fit. If three points line up, the app automatically falls back to the two-point method.
- The app's current storage is local to each browser/device. A different guest needs the same location dataset and pin positions (for example, through an exported/imported backup or a future shared-data backend) to benefit from the same references. GPS itself does not require manual calibration per guest once that shared data is available.

## Updating
1. Extract this ZIP.
2. Upload all seven files to the repository root, replacing the existing files.
3. Commit changes.
4. Open the same GitHub Pages URL and refresh. The service-worker cache name has been changed to force the new app assets to load.

The app keeps the existing localStorage key (`grand-riviera-explorer-v1`) and existing location fields, so existing local edits should remain in place. Export a backup before updating as a precaution.
