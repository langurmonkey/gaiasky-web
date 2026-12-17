---
title: "Patch required for 4.0.2"
description: "A small regression in build script with catastrophic effects has been fixed."
date: 2026-12-17
author: "tsagrista"
tags: ["patch", "gaia sky", "release", "regression", "psa"]
category: "Release"
---

Yesterday we released [Gaia Sky 4.0.2](/news/2026/gaiasky_4.0.2). The build scripts had a **small one-line regression** that caused two different versions of the same library to be shipped, resulting in a bad crash on startup. This has been fixed and the packages have been patched. If you downloaded a bad package (i.e. crashes on startup), please download it again and it should work.

- [Gaia Sky 4.0.2 downloads](/downloads)
