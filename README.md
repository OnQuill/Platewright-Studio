<p align="center">
  <img src="docs/images/logo.svg" width="88" height="88" alt="Platewright Studio logo">
</p>

<h1 align="center">Platewright Studio</h1>

<p align="center"><b>Made for their printer. Ready for yours.</b></p>

<p align="center">
  Open an editable 3MF from MakerWorld, choose your printer and see how it slices.<br>
  Save a project for your slicer or export the verified G-code for each plate.
</p>

<p align="center">
  <strong><a href="https://github.com/OnQuill/Platewright-Studio/releases/download/v3.2.3/Platewright-Studio-Setup-3.2.3.exe">Download 3.2.3 for Windows</a></strong> ·
  <a href="https://github.com/OnQuill/Platewright-Studio/releases/tag/v3.2.3">Release notes</a> ·
  <a href="#works-with">Supported printers</a> ·
  <a href="#download">Install or update</a> ·
  <a href="#ideas-and-feedback">Get help</a>
</p>

![Platewright Studio 3.2.1 Workbench showing a four-color Bambu Studio vase prepared for the Flashforge Creator 5 Pro](docs/images/workbench-3.2.1.jpg)

**Platewright Studio is free.** Conversion and slicing run on your PC. For the four-color vase above, Flash Studio produced 370 layers for the Creator 5 Pro. All 11 checks passed.

**Version 3.2.3 fixes missing pauses for magnets and inserts.** Test slicing checks the plate and layer for each pause. Snapmaker U1 projects keep their separate plates, and Flash Studio keeps your settings when you switch tabs after using **Open in slicer**. [See all fixes](https://github.com/OnQuill/Platewright-Studio/releases/tag/v3.2.3).

Coming from 3.1.0? This update also includes [surface painting and color fitting](#color-tools), [printer profiles and tuning](#printer-setup), [comparisons and G-code export](#check-the-result) and [Shared Setups](#shared-setups).

## Your first conversion

1. Install [the slicer for your printer](#works-with) and [Platewright Studio](#download). Drop an editable `.3mf` into **Convert**.
2. Choose your printer and nozzle. Check **Filaments to load** against your spools. Use **Workbench** to inspect the model, choose a plate or change head assignments.
3. Leave **Test slice before saving** on and select **Convert & save…**. Your destination slicer checks the converted project. Review any warnings before you print.
4. Save a new editable 3MF and open it **as a project** in your slicer. Each saved conversion includes a searchable HTML report and a JSON copy. Your original stays intact.

![Snapmaker U1 result showing ten passed checks, 370 layers, 38.35 grams and filament use by head](docs/images/result-3.2.1.jpg)

*For this three-spool vase, Snapmaker Orca estimated 2 h 51 min and 38.35 g. The result breaks that total down by spool.*

## Color tools

### Paint by surface

Open **Paint by surface…** under the project preview. Click a raised letter, a face or a separate part in 3D, or pick it from the region list. Adjust the edge angle to find smaller details. Paint a single copy, replace one color across all plates or add a spool using an existing material. Undo an edit or save a new painted project with updated previews.

![Ember vase with two regions painted navy, six spool colors and the edge-angle control](docs/images/paint-3.2.1.jpg)

Painting requires an editable Bambu Studio project with up to 600,000 triangles, 40 MiB of uncompressed model XML and 16 spools. Smooth curves can have too few edges to separate details.

### Six colors, four heads

**Fit the colors…** weighs how much surface each shade covers and how different the replacement will look. Preview each change in 3D. Choose a compatible substitute, use your loaded spool rack or, on supported printers, alternate layers of two spools to approximate a shade. Check small details and sloping surfaces before accepting a blend.

![Fit the colors preview for six colors on four heads, showing ivory and red substitutions and their surface coverage](docs/images/fit-colors-3.2.1.jpg)

*On this vase, ivory covers 7% of the surface. The preview shows what you give up by printing that band in yellow. You can change either substitution before applying it.*

If the colors are spread across plates, **Change scope** lets you convert an eligible plate on its own. For whole-layer bands on the AD5X, **Plan spool changes…** can keep the colors by scheduling manual reloads. The saved `.spool-changes.html` guide shows starting spools, channels, layers and heights on your phone. When the slicer times every pause, enter a start time and tick off changes to update the remaining clock times.

## Printer setup

| What you want to do | Where to start |
| --- | --- |
| Fit a smaller bed | **Re-plate for this bed…** previews a new layout. Plates that fit stay in place. Whole parts move to additional plates without rotation, scaling or cutting. Each new plate gets its own test slice. |
| Use your calibration | **Print and material profiles** lets you choose stock or personal presets by material and see the flow limit. The project keeps its layer height and explicit print edits. |
| Change one setting | In **Settings**, open an eligible row, choose **Use this value**, then **Reslice with your values**. Compare the result with the original conversion or remove the override. |
| Save time, filament or cost | **Tune for this printer** can try a leaner prime tower, flushing into infill or the cheapest compatible infill spool. Each option starts off. A separate test slice has to pass and show a saving for the change to stick. |
| Check your supply | **Spool rack** tracks material, color, grams and price per kilogram. See cost and remaining filament by spool. **Match loaded spools** can suggest Creator head assignments. |

The printer’s machine profile caps speed, acceleration and jerk. An explicit project speed can exceed the print preset’s default. The material preset caps automatic flow. **You can exceed that limit with a manual override.** Platewright checks entered temperatures, limits retraction and return speeds, and checks motion commands in the sliced layers. Those checks have limited coverage of startup routines, wipes and purge towers.

## Check the result

**Versus the original** compares time and filament using saved source estimates or a local slice of the original project when possible. The card tells you which estimates it used and flags adjustments or partial coverage. Save or copy the picture. To skip the extra slice, use **Preferences → After a test slice**.

<details>
<summary><b>See a comparison that still needs review</b></summary>

![A Flashforge Creator 5 Pro project compared with the Snapmaker U1, with settings flagged for review](docs/images/comparison-3.2.1.jpg)

Snapmaker Orca adjusted three settings to estimate the original print. The converted project also has author edits to review, so the app offers an editable draft.

</details>

In **Workbench → Layers**, step through the actual toolpaths by filament or feature. In **Report**, inspect the checks for each plate. If the slicer changes independent support layers or reports too little space between objects, you can review the issue and retest with independent support layers disabled or with all plates printing by layer.

<details>
<summary><b>See layer 185 of the four-color vase</b></summary>

![Flash Studio toolpaths at 37 mm showing the purge tower and three colors along the vase wall](docs/images/layers-3.2.1.jpg)

</details>

**Save print file…** exports the exact G-code from a verified slice, one file per plate. Platewright rechecks the source, project and toolpaths before saving. Resolve pending edits and blocking reviews first. If the files changed or the test session expired, slice again.

> [!IMPORTANT]
> A successful slice confirms that the slicer produced toolpaths. Check the printer, nozzle, materials, support branches, pause locations and appearance of mixed shades before relying on a physical print.

## What carries over

Platewright transfers compatible supports, layer heights, walls, infill, speeds, materials, mesh painting, static color mixes, transforms, modifiers and local overrides. It can trim geometry below the bed plane and move a purge tower to free space. The destination profile supplies machine limits and startup commands.

Search **Settings** by a slicer label such as **Small perimeters** or a key such as `outer_wall_speed`. Each row explains what was kept, translated, adjusted, taken from a printer default or left out. **Not applied** includes inactive options, hardware-specific controls and metadata. **No verified translation** means Platewright couldn’t establish that the destination setting has the same meaning. Check author edits and **Local overrides** for decisions that affect a particular plate, part, object or height range.

<details>
<summary><b>See the report for the Creator 5 Pro</b></summary>

![Verified Creator 5 Pro conversion report with 561 tracked settings, temperature checks, head assignments and print-file export](docs/images/report-3.2.1.jpg)

The report also lets you export a process preset and share an eligible setup.

</details>

## Shared Setups

**Shared setups…** looks for the same model and printer in the [community catalog](recipes/). Platewright downloads the list and matches it locally, showing setups marked as printed first. **Use this setup** can restore color choices, head assignments and re-plating. You can undo it. Suggested tunings stay off until you enable them, and you run your own conversion.

Choose **Share this setup…** on a verified, whole-project result. Personal presets, manual overrides, selected material profiles, rack-specific fits, reload plans and pending reviews can prevent sharing. Review the exact contents, save a `.platewright-recipe.json` file for a friend or open the [GitHub submission form](https://github.com/OnQuill/Platewright-Studio/issues/new?template=recipe.yml). The recipe can include the project title, public IDs, a shape fingerprint, printer details, settings, measurements and optional notes. It excludes the mesh. **Submitted issues are public.** Setups appear in the catalog after review.

## Works with

| Destination | Install separately |
| --- | --- |
| Snapmaker U1 | Snapmaker Orca |
| Flashforge Creator 5 Pro, Creator 5, AD5X, Adventurer 5M and Adventurer 5M Pro | Flash Studio Desktop |
| Other eligible non-Bambu printers | OrcaSlicer, then **Printer setup → Add a printer…** |

Printer and nozzle choices come from installed profiles. After a slicer update, choose **Preferences → Look again**. For an added OrcaSlicer printer, set how many spools it loads. Platewright test slices these projects and marks them as untested on hardware. Color substitutions are available. Blends and printer tuning are limited to dedicated profiles.

**Inputs** include editable Bambu Studio, OrcaSlicer, Snapmaker Orca and Flash Studio projects, single-bed PrusaSlicer 2.x filament projects and single-document core 3MF models with solid material or face colors. A geometry-only model has no slicer settings to recover. G-code-only downloads, texture maps, interpolated face colors and unsupported mixes such as variable-thickness Bambu blends need a different source or manual work.

<details>
<summary><b>Creator 5 and Creator 5 Pro material and nozzle tips</b></summary>

Load spools in slot order where possible. A custom head assignment can switch Flash Studio into manual mode and trigger a “right nozzle” material warning. Check the presets for each head, or try converting again in slot order. Flash Studio 1.7.23 can replace spool materials with stock presets after sign-in, so check each slot before slicing.

</details>

## Everyday tools

- **Compare** two destination printers or nozzles. **Batch queue** tests multiple projects and destinations and lets you save the results together.
- **Library** reopens projects, tracks exports and rebuilds older files with **Reconvert original**. **Folder intake** can watch completed downloads and optionally save conversions that pass its checks.
- Open downloads from Chrome or Edge with the optional browser companion, or use **Convert with Platewright Studio** in Explorer. Use keyboard shortcuts, light and dark themes, finish alerts, cancellation and the option to open saved projects in your slicer.

## Download

**[Get Platewright Studio 3.2.3 for Windows](https://github.com/OnQuill/Platewright-Studio/releases/download/v3.2.3/Platewright-Studio-Setup-3.2.3.exe)** · [Release notes and SHA-256 checksum](https://github.com/OnQuill/Platewright-Studio/releases/tag/v3.2.3) · [Latest release](https://github.com/OnQuill/Platewright-Studio/releases/latest)

- **New install or portable copy** — Run the installer for your Windows account. No administrator rights are required. The app uses Microsoft Edge WebView2 and your [installed slicer](#works-with). It was tested on Windows 11. Windows 10 remains untested.
- **Updating from 3.1.0, 3.2.1 or 3.2.2** — Choose **Update** in the sidebar when it appears. Automatic checks can be up to 20 hours apart. To check immediately, open **Preferences → Updates → Check now**, then choose **Update now**. The updater verifies the installer’s size and SHA-256 before installation. Older builds without the updater can use the installer above.
- **Windows warnings** — The installer is unsigned. Windows may warn about an unknown publisher, and Smart App Control may block it.
- **Privacy** — Conversion and slicing run locally. Automatic update checks and Shared Setups lookup contact GitHub. You can turn each off in **Preferences**. Downloading the catalog doesn’t send GitHub your model or its fingerprint.
- **Uninstall** — Use **Installed apps** in Windows Settings. You can keep your library and preferences.

## How it has been tested

On Windows 11, **26 projects** were tested on both the Creator 5 Pro and Snapmaker U1 using Flash Studio 1.7.24 and Snapmaker Orca 2.4.2. The 52 conversions covered 68 plates and 23,543 layers, including projects that needed settings adjusted before slicing. All originals retained their checksums. The 61 exported G-code files matched the verified toolpaths. Five conversions stayed editable with direct export blocked for review.

The 3.2.3 build passed 747 Python tests and 23 JavaScript tests. Test slices verified three pauses on each of 24 built-in printer and nozzle combinations. These checks covered software and slicer output. They included no physical prints.

## Ideas and feedback

[Report a problem or suggest a feature](https://github.com/OnQuill/Platewright-Studio/issues/new/choose). Include your printer, nozzle, slicer version and the step where you got stuck. Remove personal information before posting. For release notifications, choose **Watch → Custom → Releases** on GitHub.

## About

Platewright Studio is made by OnQuill LLC. This repository hosts downloads, documentation, shared setups and the issue tracker. The source code is private.

Platewright Studio is an independent tool. It is not affiliated with or endorsed by Bambu Lab, Snapmaker, Flashforge, Prusa Research or the OrcaSlicer project. Product names belong to their owners.

© 2026 OnQuill LLC. All rights reserved.
