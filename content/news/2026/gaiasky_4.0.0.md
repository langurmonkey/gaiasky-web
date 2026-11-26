+++
title = "Gaia Sky 4.0.0"
description = "New release coinciding with the publication of Gaia DR4"
date = 2026-11-02
tags = ["release"]
author = "tsagrista"
categories = ["release", "version"]
math = true
draft = false
+++

**Gaia Sky 4 is here**. This new major version of Gaia Sky celebrates the release of the extraordinary **Gaia Data Release 4** [^1]. Naturally, a major part of this release consists of the publication of new datasets based on DR4: the [star catalogs](news/2026/gaia-dr4-catalogs), the asteroids/SSO dataset, and the black holes dataset. They are all available in Gaia Sky 4.0 via the dataset manager, as usual.

{{< fig src1="img/2026/11/gaiasky-4-welome.jxl" type1="img/jxl" src2="img/2026/11/gaiasky-4-welcome.avif" type2="img/avif" src="img/2026/11/gaiasky-4-welcome.jpg" link="img/2026/11/gaiasky-4-welcome.jxl" width="70%" class="fig-center fig-post" title="The welcome screen of Gaia Sky 4 commemorates the launch of the Gaia satellite by borrowing part of its [fairing logo](https://www.cosmos.esa.int/web/gaia/media-gallery/images/ig_fairing)." loading="lazy" >}}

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

## Features

### Three-dimensional galaxies

The procedural galaxy generator can now build galaxies as volumes. Stars, gas, dust and the central bulge are each described on their own, and the result is exported as a single object that you can fly through. Earlier galaxies were flat images wrapped around a shape.

The dust is now a real volume, so a single toggle can make it hide whatever lies behind it. The lanes have also gained structure: kinks, spurs and clumps along the arms, arms that no longer follow perfect curves, and lanes that change width along their length. A noise mask can break any component into clumps and filaments, which gives a galaxy a patchy, uneven look. Galaxies are drawn in the right order with respect to planets and to one another, so a galaxy never appears in front of something it should be behind. The Milky Way produced by the volume script comes out with a dimmer and more believable bulge and gas.

{{< fig src1="img/2026/11/andromeda.jxl" type1="img/jxl"  src="img/2026/11/andromeda.jpg" link="img/2026/11/andromeda.jxl" width="40%" class="fig-center fig-post" title="The Andromeda galaxy (M31) recreated with the new procedural system." loading="lazy" >}}


### Stars

Nearby stars are all drawn the same way. As you approach a star, its glow and corona blend smoothly from a point of light into a disc. The old "render stars as spheres" option has been removed, together with the code behind it.

### Effects
{{< yt id="4IQ2_SbQ9GE" title="Particle effects in Gaia Sky 4.0" >}}
Two effects have been rebuilt from scratch. The light shafts (god rays) fan out around a nearby star that is in view, and they are blocked by anything standing in front of them. They are off by default and come with a strength setting and a few quality controls. They replace the old light scattering effect. Moving bodies now leave proper streaks drawn from their actual geometry, and these cost far less than the old particle trails, which have been removed.

### Camera
The camera speed now follows a smooth curve across the whole range of distances, from walking on a planet to crossing the Galaxy, so it no longer steps up in jumps or stalls at the far end. It also behaves the same with or without a distance scale in VR. In VR with a distance scale, satellites and spacecraft are scaled more gently, so a spacecraft no longer grows out of all proportion. A new toggle in the gamepad and VR camera settings turns the star distance speed scaling on or off.

### Objects and orbits
Bodies can now be oriented from their rotation pole, the way the IAU publishes it, and retrograde bodies simply get a negative rotation period. Orbits can specify the plane their elements are measured in: the plane inherited from the parent, the parent's equator, the parent's orbital plane, the ecliptic, or the Laplace plane. The JPL conventions are supported.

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
Shadows on planets are decoded correctly again. This fixes the opacity of the shadowed areas and the black band that appeared past the edge of the shadow map. Stars and particles no longer draw a stale or wrong number of items after being rebuilt, and some particle and element datasets no longer draw the wrong amount of geometry. Volumes no longer erase the passes drawn after them, which fixes the aurora, and they no longer vanish entirely at very large distance scales. Colour correction (levels) no longer applies gamma twice.

### Distance scales and VR
With a distance scale other than 1, planets are no longer left untiled and the atmospheric fog no longer blows out. Particles and element sets keep their apparent size. Annotation labels reappear, labels of billboard groups come out at the right size, and Saturn's shadows no longer break in VR.

{{< yt id="p7iqRZrlRao" title="Exploring the Universe with Gaia Sky 4.0 VR." >}}

### Camera and interface
Camera speed is no longer pinned to a crawl by bodies that have already faded out. Tab no longer moves the keyboard focus out of the dialog or window you are in. The keyboard focus goes straight to the filter field when the dataset manager opens, and pressing `f` in the dataset manager focuses the filter. The dataset visibility icons work again in the scene context menu, and the elevation scale slider is only shown when it applies. The version listing of `-v` is aligned, and the welcome and loading backgrounds use linear filtering.

### Orbits and time
Orbits built from two-line elements (TLE), such as the ISS and the GPS satellites, were one day off in their epoch. They are now where they should be. Fixes [#826](https://codeberg.org/gaiasky/gaiasky/issues/826). Starting the time no longer crashes when an object's coordinates are missing. Part of [#941](https://codeberg.org/gaiasky/gaiasky/issues/941).

### Datasets
Some datasets were read with wrong offsets and bounds, which could misplace their contents. This is fixed. Part of [#944](https://codeberg.org/gaiasky/gaiasky/issues/944). A malformed or empty body no longer crashes the program, and Charon has been added to the Italian translation of object names. Fixes [#949](https://codeberg.org/gaiasky/gaiasky/issues/949).

## Notes on upgrading

The configuration file is updated automatically on first run. On macOS, the URL protocol handler is off by default and must be enabled in the configuration to be used. The old light scattering effect and the old particle effects are gone.

## Build

Gaia Sky 4.0 builds with Gradle 9.9.1 and bundles the Java runtime 26.0.2.

[^1]: Release summary: https://www.cosmos.esa.int/web/gaia/data-release-4.

      DR4 data available at:
      - https://gaia.ari.uni-heidelberg.de (ARI mirror).
      - https://gea.esac.esa.int (ESA archive).
