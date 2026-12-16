+++
title = "Gaia Sky 4.0.2"
description = "Constellation art, sky coordinate search, minimap navigation, JSON export, configurable connections and bug fixes"
date = 2026-12-16T10:30:00
tags = ["release"]
author = "tsagrista"
categories = ["release", "version"]
draft = false
+++

**Gaia Sky 4.0.2** is here. This release adds constellation art, sky coordinate search, minimap navigation, JSON export, and configurable connections with tests. It also brings improvements to rendering, VR and the interface, and fixes a number of bugs.

Here is a summary:

- Constellation art, with separate toggles for lines, boundaries and art.
- Search for sky coordinates in the search box.
- Click on the minimap to move the camera to that position.
- Configurable external URLs and data mirrors in the new Connections tab, with connection tests.
- Export object data as JSON from the data info window.
- Reworked automatic exposure, dynamic resolution based on GPU time, and light shafts for systems with up to three light sources.
- New ARM64 Linux natives for OpenXR.

<!--more-->

{{< notice "Important" >}}
Gaia Sky 4.0.2 comes with a new base data pack that includes the constellation art. You will be notified at startup when the update is available. Please update.
{{</ notice >}}

<!-- image placeholder: welcome screen of Gaia Sky 4.0.2, or a general screenshot showing the new interface skin -->

## Features

### Search and navigation

You can now search for sky coordinates in the search box, in RA/Dec using degrees or hours, minutes and seconds. Gaia Sky switches to free camera mode and points at the coordinates ([#960](https://codeberg.org/gaiasky/gaiasky/issues/960)). Additionally, the minimap is now interactive. Click on any of the minimap views to move the camera to that position ([#959](https://codeberg.org/gaiasky/gaiasky/issues/959)).

{{< fig src="img/2026/12/402-search.jpg" link="/img/2026/12/402-search.jpg" class="fig-center fig-post" title="Searching equatorial coordinates." width="30%" loading="lazy" >}}

### Objects and data

Procedurally generated planets and galaxies are now clearly marked as such in the camera info panel and in the object info window ([#956](https://codeberg.org/gaiasky/gaiasky/issues/956)).

The data info window can export the data of the current object as JSON, to the clipboard or to a file. The procedural planet generation window can also copy the surface, cloud and atmosphere setup to the clipboard as JSON.

{{< fig src="img/2026/12/402-infoexport-thumb.jpg" link="/img/2026/12/402-infoexport.jpg" class="fig-center fig-post" title="New buttons at the bottom to export the contents of the local data table." width="50%" loading="lazy" >}}

### Constellations

We have added constellation art, originally created for Stellarium by Johan Meuris. It ships with the base data pack, so update it first. Take a look at our [preview post](/news/2026/constellation-art/) for some images.

We have also reworked a bit how constellation-related component types work. Constellation lines, boundaries and art can now be toggled separately in the visibility pane. Boundaries are hidden unless constellations are enabled, and <kbd>Shift</kbd>+<kbd>B</kbd> is now mapped to constellation art by default.

{{< fig src="img/2026/12/art-equi-constel-thumb.jpg" link="/img/2026/12/art-equi-constel.jpg" class="fig-center fig-post" title="Constellation art in an equirectangular projection, with constellation lines." width="80%" loading="lazy" >}}

### Connections

The REST server tab in the preferences window is now called <kbd>**Connections**</kbd>. All external URLs are configurable there: data mirrors, the Gaia archive (TAP), the Gaia single source viewer, SIMBAD and Sesame.
Data mirrors uses a text area. Each line has an entry, in order of preference. Connectivity is also tested from the window. **Sesame name discovery** can be enabled or disabled from the same tab, and the default Sesame URL has been updated.

If you edit the configuration file by hand, the `program::url` settings now use `dataMirrors`, `dataDescriptorFiles`, `tap`, `singleSource` and `simbad`. The old `dataMirror` and `dataDescriptor` keys are no longer read. Update to the new format happens automatically and transparently.

{{< fig src="img/2026/12/402-connections-thumb.jpg" link="/img/2026/12/402-connections.jpg" class="fig-center fig-post" title="The new connections tab with its three groups." width="60%" loading="lazy" >}}

### Rendering and performance

**Dynamic resolution** and **buffer settings** have moved to the <kdb>**Performance**</kbd> tab. The **low-resolution buffer scale** and **maximum height** can now be adjusted there and in the configuration file (they were previously hardcoded).

**Dynamic resolution** has seen some improvements, and now uses GPU time instead of frame time for its resolution switch decisions. **Automatic exposure** has also been reworked. Target brightness, range, and adaptation times can be adjusted in the preferences window and in the configuration file.

Additionally, **light shafts** now support up to three light sources, for systems with two or three stars. The star streak effect has been reworked to remove seams and make fades and resets smoother. We also added a skybox overlay group for skyboxes drawn over the background.

{{< fig src="img/2026/12/402-shafts-thumb.jpg" link="/img/2026/12/402-shafts.jpg" class="fig-center fig-post" title="Light shafts from more than one light source." loading="lazy" >}}

Finally, the OpenGL version selection at startup has been rewritten, with fallback to older versions. A new `--opengl-version` option forces a specific version. In VR, the OpenGL version range is now queried from the active OpenXR runtime. We also improved shader cache reliability and added a per-driver cache directory.

### VR, interface and translations

We added OpenXR ARM64 Linux natives, for Steam Frame. The UI skin has been reworked so icons and controls stay sharp when scaled, and checkboxes and radio buttons have a new look.

The camera info panel now uses icon-only buttons for the old <kbd>+ Info</kbd>, <kbd>Archive</kbd> and Simbad buttons/links. Bookmarks in the camera info panel and the context menu use the bookmark icon, and the top links in the archive view window have an external link icon.

After some iterations, **controller navigation has been fixed**: tab switching and stick scrolling now work in windows and in the welcome screen.

Finally, the **Bulgarian translation** has been updated by its main contributor.

## Bug Fixes

### Connections and data

- Archive connection errors now show the HTTP status code.
- The Sesame resolver now follows redirects ([#957](https://codeberg.org/gaiasky/gaiasky/issues/957)).
- Fixed a crash in the UCD parser with some datasets ([#962](https://codeberg.org/gaiasky/gaiasky/issues/962)).
- Stars with an out-of-range B-V color index no longer render black ([#953](https://codeberg.org/gaiasky/gaiasky/issues/953)).
- Fixed a crash in SAMP and a dependency conflict with the Eclipse SAX package.

### Interface

- The procedural galaxy window now opens at the top-left, like the procedural planet window.
- Fixed a regression with the constellation title in the visibility pane.
