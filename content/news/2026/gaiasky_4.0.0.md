+++
title = "Gaia Sky 4.0.0"
description = "New release coinciding with the publication of Gaia DR4"
date = 2026-12-02T09:00:00
tags = ["release"]
author = "tsagrista"
categories = ["release", "version"]
math = true
draft = false
+++

**Gaia Sky 4 is here**. This new major version of Gaia Sky celebrates the release of the extraordinary **Gaia Data Release 4** [^1]. Naturally, a major part of this release consists of the publication of new datasets based on DR4: the [star catalogs](/news/2026/gaia-dr4-catalogs/), the asteroids/SSO dataset, and the black holes dataset. They are all available in Gaia Sky 4.0 via the dataset manager, as usual.

{{< fig src1="img/2026/11/gaiasky-4-welome.jxl" type1="img/jxl" src2="img/2026/11/gaiasky-4-welcome.avif" type2="img/avif" src="img/2026/11/gaiasky-4-welcome.jpg" link="/img/2026/11/gaiasky-4-welcome.jxl" width="70%" class="fig-center fig-post" title="The welcome screen of Gaia Sky 4 commemorates the launch of the Gaia satellite by borrowing part of its [fairing logo](https://www.cosmos.esa.int/web/gaia/media-gallery/images/ig_fairing)." loading="lazy" >}}

But Gaia Sky 4.0 also comes packed with new features and bug fixes. Here is a summary:

- The procedural galaxy generator now works with volumetric gas, dust, and bulge components.
- Nearby stars are drawn in a single consistent way.
- Reimplementation of light shafts effect (god rays).
- Reimplementation of the motion particles effect.
- The camera gets a smoother speed curve.
- The scene description files learn a few new tricks.
- Some work on the atmospheres.
- A good number of long-standing bugs are fixed, especially in the VR mode.

This post contains a description of what is in the release.

<!--more-->

{{< notice "Important" >}}
Gaia Sky 4.0.0 requires an (automatic) update in the configuration file. Also, please update the base data pack when notified at startup.
{{</ notice >}}

## Features

### Three-dimensional galaxies

[Gaia Sky 3.9.0](/news/2026/gaiasky_3.9.0/) introduced a new volumetric Milky Way model. Now, the procedural galaxy generator has been updated to work with volumes. Gas, dust, and the central bulge can be procedurally generated as 3D volumes instead of a collection of billboards.

{{< fig src1="img/2026/11/andromeda.jxl" type1="img/jxl"  src="img/2026/11/andromeda.jpg" link="/img/2026/11/andromeda.jxl" width="40%" class="fig-center fig-post" title="The Andromeda galaxy (M31) recreated with the new procedural system." loading="lazy" >}}


### Stars

We have redone how nearby stars are rendered. As you approach a star, its glow and corona blend smoothly from a point of light into a disc. The old "render stars as spheres" option has been removed, together with the code behind it.

{{< fig src1="img/2026/11/star.jxl" type1="img/jxl"  src="img/2026/11/star.jpg" link="/img/2026/11/star.jxl" width="40%" class="fig-center fig-post" title="Close up stars have been reworked from the ground up." loading="lazy" >}}

### Effects

Two effects have also been rebuilt from scratch. The **light shafts** (god rays) fan out around a nearby star that is in view, and they are blocked by anything standing in front of them. They are off by default and come with a strength setting and a few quality controls. They replace the old light scattering effect. **Motion particles** (visual effects) also get a facelift. The old CPU code has been replaced by a more performing GPU alternative, which performs and looks better.

{{< yt id="4IQ2_SbQ9GE" title="Particle effects in Gaia Sky 4.0" >}}

### Camera
The camera speed now follows a smooth curve across the whole range of distances, from walking on a planet to crossing the Galaxy, so it no longer steps up in jumps or stalls at the far end. It also behaves the same with or without a distance scale in VR. A new toggle in the gamepad and VR camera settings turns the star distance speed scaling on or off.

### Objects and orbits
We have added some important features to the way body rotations and orbits can be defined. Bodies can now be oriented from their rotation pole, the way the IAU publishes it, and retrograde bodies simply get a negative rotation period. Orbits can specify the plane their elements are measured in: the plane inherited from the parent, the parent's equator, the parent's orbital plane, the ecliptic, or the Laplace plane. The JPL conventions are supported.

A new `inheritOpacity` setting detaches an object from the brightness fade of its parent. Volumes need this in order to stay visible when an ancestor fades out: Andromeda in the NBG catalog is visible from Earth, while the rest of the galaxies only fade in as we leave the Milky Way. Orbital element groups now accept several names per object. Particle and star catalogs can ship a quality-specific file, so a lower graphics setting loads a lighter version of the same catalog; the Saturn rings dataset is the first to use this. Models without texture coordinates get them generated automatically and can be textured from the object description, as the DAMIT asteroid models now are. On macOS, the orbits of asteroids and other element sets no longer jitter. Work has also started on support for volumetric clouds, which are not usable yet.

### Filters
The dataset filter now understands categorical attributes as well as numerical ones, with tooltips for value ranges and categories.

{{< fig src1="img/2026/11/filters.jxl" type1="img/jxl"  src="img/2026/11/filters.jpg" link="img/2026/11/filters.jxl" width="60%" class="fig-center fig-post" title="Categorical filters in Gaia Sky 4.0." loading="lazy" >}}

### Settings and interface
The distance scale of desktop and VR mode is now a configuration setting, no longer fixed in the program. Do not change it unless you know what you are doing. On macOS, `gaiasky://` links are off by default. This brings back the native window controls (close, minimize, zoom), and they can be turned back on in the configuration at the cost of those controls. Fixes [#948](https://codeberg.org/gaiasky/gaiasky/issues/948). There is also a new splash image for Gaia Sky 4, commemorating the launch of Gaia and the Gaia DR4 release with the Gaia fairing image.

## Bug Fixes

### Sky and atmosphere
The atmospheres are no longer blended additively. Before, the Milky Way panorama, the star fields and the stars stayed visible behind a fully lit daytime sky, which made the sky too bright and washed out the whole frame. A bright sky now hides what is behind it, and a dark night sky leaves it untouched. The Sun also stays visible inside the atmosphere, and an eclipse now dims the sky and brings the stars back.

### Rendering
Shadows on planets are decoded correctly again. This fixes the opacity of the shadowed areas and the black band that appeared past the edge of the shadow map. Stars and particles no longer draw a stale or wrong number of items after being rebuilt, and some particle and element datasets no longer draw the wrong amount of geometry. Volumes no longer erase the passes drawn after them, which fixes the aurora, and they no longer vanish entirely at very large distance scales. Color correction (levels) no longer applies gamma twice.

### Distance scales and VR
With a distance scale other than 1, planets are no longer left untiled and the atmospheric fog no longer blows out. Particles and element sets keep their apparent size. Annotation labels reappear, labels of billboard groups come out at the right size, and Saturn's shadows no longer break in VR.

{{< yt id="p7iqRZrlRao" title="Exploring the Universe with Gaia Sky 4.0 VR." >}}

### Camera and interface
Camera speed is no longer pinned to a crawl by bodies that have already faded out. Tab no longer moves the keyboard focus out of the dialog or window you are in. The keyboard focus goes straight to the filter field when the dataset manager opens, and pressing `f` in the dataset manager focuses the filter. The dataset visibility icons work again in the scene context menu, and the elevation scale slider is only shown when it applies. The version listing of `-v` is aligned, and the welcome and loading backgrounds use linear filtering.

### Orbits and time
Orbits built from two-line elements (TLE), such as the ISS and the GPS satellites, were one day off in their epoch. They are now where they should be. Fixes [#826](https://codeberg.org/gaiasky/gaiasky/issues/826). Starting the time no longer crashes when an object's coordinates are missing. Part of [#941](https://codeberg.org/gaiasky/gaiasky/issues/941).

### Datasets
Some datasets were read with wrong offsets and bounds, which could misplace their contents. This is now fixed (part of [#944](https://codeberg.org/gaiasky/gaiasky/issues/944)). Additionally, a malformed or empty body no longer crashes the program.

## Build

Gaia Sky 4.0 builds with Gradle 9.9.1 and bundles the Java runtime 26.0.2 in most packages.

[^1]: Release summary: https://www.cosmos.esa.int/web/gaia/data-release-4.

      DR4 data available at:
      - https://gaia.ari.uni-heidelberg.de (ARI mirror).
      - https://gea.esac.esa.int (ESA archive).
