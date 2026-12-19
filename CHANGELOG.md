# Changelog

## [1.1.1] - 2026-12-18

- Fix the Matplotlib plot-library availability check.
- Prefix release ZIP filenames with `QGIS_`.

## [1.1.0] - 2026-12-18

- Remove the title and border around the distance readouts while keeping them centered.
- Include the `v` prefix in versioned release ZIP filenames.

## [1.0.0] - 2026-12-18

- Add configurable vertical exaggeration for PyQtGraph and Matplotlib.
- Move profile scale controls to the Profile page and group the distance readouts.

## [0.9.7]

- Fix the QGIS 4 About dialog and rename the plugin menu.

## [0.9.6]

- Add Italian interface translation.

## [0.9.5]

- Require QGIS 4.2.3 or later for planetary geodesic support.

## [0.9.0]

- Do not report planar distances for geographic CRSs.

## [0.8.5]

- Clarify profile distance wording and correct spelling errors.

## [0.8.0]

- Update plugin contact email.

## [0.7.5]

- Show the active plotted value while hovering over a profile curve.

## [0.7.0]

- Keep profile rendering available when geodesic distance cannot be calculated.

## [0.6.0]

- Improve copyable geodesic and planar distance readouts and document planetary ellipsoid support.

## [0.5.0]

- Rename plugin display, add planar/geodesic distance readouts, and document geodesic calculations.

## [0.2.0]

- Plugin cleanup, streamlined profile sampling, and refreshed plugin icon.

## [0.1.0]

- Initial geodesic_profiletool release with geodesic profile distances.

## Original Profile Tool history

### [4.3.4]

- Remaining fixes for QGIS 4 support (#108 by @Githubcopilot111).

### [4.3.3]

- QGIS 4 support (#106 by @kannes).

### [4.3.2]

- Add support for picking and saving profile points when "Link mouse position" and "Tools Settings > Save selected points..." are enabled (by Christoph Candido - github/cxcandid).
- Points are stored in layer `profile_points` with fields `d` (horizontal distance from startpoint) and `z` (raster band value).
- If layer `profile_points` does not exist, a memory layer is automatically created.

### [4.3.1]

- Nothing has changed; this was a stable version.

### [4.3.0]

- Experimental release.
- Upgrade PyQtGraph to 0.13.7.
- Add Qt 6 compatibility.
- Add an option to disable live graph update.
- Change left- and right-click behavior with the temporary polyline to match the profile core tool.

### [4.2.6]

- Fix for NumPy >= 1.24.

### [4.2.5]

- Fix for Python 3.11 (#84, thanks @JaviBecerra).

### [4.2.4]

- Add German interface translation (#80, thanks @Brigggi).

### [4.2.3]

- Fix for QGIS 3.30.

### [4.2.2]

- Fix TypeError in PyQtGraph with Python 3.10 (thanks @luca-penasa).

### [4.2.1]

- Revert PyQtGraph upgrade to 0.11.1 to keep compatibility with Qt 5.11.2; fix #62.

### [4.2.0]

- Add same axis scale button (#61, funded by Lille Metropole).
- Support PostTelemac plugin layer (#49).
- Fix issues #41, #50, #51, #57, and NumPy deprecations.
- Upgrade PyQtGraph from 0.11.0 to 0.12.1.

### [4.1.9]

- Fix issue #32.

### [4.1.8]

- Fix issue #35.

### [4.1.7]

- Fix issues #25, #27, and #30; reapply patch for issue #23.

### [4.1.6]

- Add support for QgsMeshLayer (QGIS > 3.6).

### [4.1.5]

- Fix issues #14, #15, #16, #17, and #18.

### [4.1.4]

- Fix #13 (TypeError).

### [4.1.3]

- Fix #9 (NameError).

### [4.1.2]

- Fix #4 (ModuleNotFoundError).

### [4.1.1]

- Fix #1 (crash on QGIS 3.0.2).

### [4.1.0]

- Add QGIS 3 support, slope profiles, and polyline selection.

### [4.0.3]

- Fix compatibility range; no longer claim QGIS 3 compatibility.

### [4.0.2]

- Bug fix.

### [4.0.1]

- Fix 3D polyline DXF export.

### [4.0.0]

- Update for QGIS 2 and clean up code.

### [3.7.1]

- Remove ancient code and fix compatibility with QGIS 2.16.

### [3.7.0]

- Add mouse tracking and plugin layer adaptations.

### [3.6.7]

- Add option to include coordinates in CSV output (by @martst).

### [3.6.6]

- Add adjustable Y scale and proper representation of nodata values in Qwt5 plots.

### [3.6.5]

- Refresh the plot when a layer's `dataChanged` signal is emitted (by Martin Dobias).

### [3.6.4]

- Bug fixes from radosuav.

### [3.6.3]

- Fix bugs #6870, #9002, and #9111.

### [3.6.2]

- Fix bugs #8890, #8945, and #6679.

### [3.6.1]

- Support plugin layers for QGIS API 2 (by Peter Wells).

### [3.6.0]

- Update to SIP API v2 and QGIS 2.0.

### [3.5.6]

- Fix bugs #8890, #8945, and #6679.

### [3.5.5]

- Support plugin layers for QGIS API 1 (by Peter Wells).

### [3.5.4]

- Fix color bugs #6870.

### [3.5.3]

- Fix bugs with new API 2.0.

### [3.5.2]

- Fix bugs #6679 and #6680.

### [3.5.1]

- Fix error with matplotlib 1.1.1.

### [3.5.0]

- UI improvements and bug fixes; support QGIS 1.9 and fix operation when Qwt is absent.

### [3.4.0]

- Add Matplotlib library.

### [3.3.1]

- Add polyline selection.

### [3.2.1]

- Add table.

### [3.2]

- Add docking widget and new UI.

### [3.1]

- Bug fixes.

### [3.03]

- Adjust resolution and mark polyline on graph.

### [3.02]

- Enable multiband query.

### [3.01]

- Add metadata.txt.

### [3.0]

- Enable profile along polyline.
- Enable "on the fly" working with raster.
