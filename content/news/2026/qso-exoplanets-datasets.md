---
title: "New Quasars and Exoplanets datasets"
description: "We have published new datasets based on DR4 data"
date: 2026-12-09T13:46:00
author: "tsagrista"
tags: ["dataset", "quasars", "qso", "dr4", "exoplanets"]
category: "Dataset"
math: "true"
---

During this week, we have released two new DR4-based datasets: Gaia DR4 Quasars, and Gaia DR4 Exoplanet Candidates. We didn't have time to prepare and publish them before the DR4 release itself, so they come a little later. But late is better than never! ;)

<!--more-->

- [**Gaia DR4 Quasars**](/resources/datasets#catalog-dr4-qso)

  810k quasar candidates from Gaia DR4 (Gaia Quasar Candidate Sample, QSOC) with comoving distances derived from their QSOC redshifts using a flat \\(\Lambda\\)CDM cosmology (\\(H_0=67.66\\) km/s/Mpc, \\(\Omega_m = 0.30966\\)). Contains the quasars with processing flags from QSOC 0 (no warnings), 1 (z ambiguous), and 4 (z low-score).

  {{< bsky uri="at://did:plc:lyzlck7lyaeo5g5xcu3raydh/app.bsky.feed.post/3n3tpjejsxs2h" cid="bafyreieqswpzf6anqr42hctfnbdgwalrlll2t444htsxz6vnecs5wuq2qe" >}}

- [**Gaia DR4 Exoplanet Candidates**](/resources/datasets#gaia-dr4-exoplanets)

  Host systems of the Gaia DR4 exoplanet candidate sample, built from the Gaia non-single-star tables (`nss_two_body_orbit`, `nss_multiple_orbits` and `nss_masses`, each with its supplementary table). At catalog scale one marker is drawn per host source, colored by the adopted solution type. When approaching a system the marker is replaced by the host star and, when a single solution can be associated unambiguously, one companion on its Keplerian orbit. Hosts with competing or unusable solutions stay as markers. The companion is an unresolved photocenter or spectroscopic companion: it is not a confirmed planet. Orbital elements are the published NSS fit; the semi-major axis is derived from the period and the published component masses with Kepler's third law, and radii, colours, rotation and textures are procedurally generated (planet visuals are not derived from scientific data!). Note that the host stars are also part of the star catalogs, so expect duplicate objects. Candidate systems are represented with blue-ish ringed planet icons with a G at the center, for Gaia.

  {{< bsky uri="at://did:plc:lyzlck7lyaeo5g5xcu3raydh/app.bsky.feed.post/3n3tx4fmp7c2y" cid="bafyreib62wqego7xfm7di62e5tby6zw5cxnqw4762rt2s2lsvu3koxbkhm" >}}

You can get them both from the dataset manager right now!

