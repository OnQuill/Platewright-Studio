<p align="center">
  <img src="docs/images/logo.svg" width="88" height="88" alt="Platewright Studio logo">
</p>

<h1 align="center">Platewright Studio</h1>

<p align="center"><b>Made for their printer. Ready for yours.</b></p>

<p align="center">
  A Windows app that converts editable 3MF projects from Bambu Studio, OrcaSlicer and PrusaSlicer<br>
  for the Snapmaker U1 and the Flashforge Creator 5, AD5X and Adventurer 5M printers.
</p>

<p align="center">
  <a href="#what-it-does">Features</a> ·
  <a href="#works-with">Works with</a> ·
  <a href="#what-carries-over">What carries over</a> ·
  <a href="#download">Download</a> ·
  <a href="#ideas-and-feedback">Ideas and feedback</a>
</p>

![The Platewright Studio Workbench with a model prepared for the Flashforge Creator 5 Pro](docs/images/workbench.png)

> [!NOTE]
> **Platewright Studio is free.** [Download the installer](https://github.com/OnQuill/Platewright-Studio/releases/latest) from the Releases page. It is new, and it has not yet been tested on other people's PCs or printers, so [ideas and problem reports](#ideas-and-feedback) are very welcome.

## Why it exists

Most multicolor projects you can download were set up for a Bambu printer. To print one on a Snapmaker or a Flashforge, you set it up again by hand: your printer, your nozzle, your spools, the speeds your machine can manage. Then you slice it and find out what you missed.

Platewright Studio does that setup for you. Open the project you downloaded, pick your printer, and save a project your own slicer opens. The colors, supports and settings come along. Before it saves, it runs your printer's own slicer on the result, so you know the file slices.

## What it does

| Feature | What you get |
|---|---|
| **One-step convert** | Drop a 3MF, choose your printer and nozzle, and save. Supports, walls, infill, speeds, materials and painted colors come along. |
| **Proven by a test slice** | Your printer's own slicer slices the result before you save. You get print time, filament, cost and layer count, with every check listed as passed, needs review or not measured. |
| **Color that carries over** | Each spool gets its head or feeder. Mixed shades are rebuilt from your spools: one tested model prints 31 colors from 4 spools. |
| **Workbench** | Orbit the 3D model, pick plates, remap heads, and play the sliced layers back, colored by filament or by feature. |
| **Every setting explained** | Kept, translated, adjusted, printer default or not applied. A searchable report gives the reason for each value. |
| **Safe speed and flow** | Speed, acceleration and flow are limited to what your printer's profile allows. Slower settings from the author are kept. |
| **Fits your bed** | A model the author sank below the bed is trimmed at the bed plane, and a purge tower that does not fit is moved to free space. |
| **Compare printers** | Run one project on two printer and nozzle combinations, then compare the print time and the filament. |
| **Batch queue** | Prepare many projects for many printers in one go, test slice each one, then save all the results together. |
| **Library and intake** | Recent projects with pictures, every saved export, and a watched folder that picks up your new downloads. |
| **Spool rack** | Keep material, color, grams and price for each slot. See what a print takes from every spool and what runs short. |
| **More colors than slots** | On the AD5X, plan spool changes for banded colors. Each pause is scheduled and tested before the project is saved. |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/layers.png" alt="Layer playback showing layer 150 of 370"><br>
      <b>Layer playback.</b> Step through the sliced layers and see which spool prints what.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/result.png" alt="Result card: project saved, 2 hours 16 minutes, 29.57 grams, 370 layers, 11 checks passed"><br>
      <b>Test slice result.</b> Print time, filament and layers from your slicer, with the checks it passed.
    </td>
  </tr>
</table>

It also has:

- A window that stays usable while a conversion runs, with a timer and a Cancel button
- A finish alert when a conversion ends while you are in another window
- An option to open your slicer as soon as a project is saved
- A right-click **Convert with Platewright Studio** entry for 3MF files in Explorer
- A browser companion for Chrome and Edge that opens a finished 3MF download
- An HTML report and a JSON copy beside every saved project
- Plain-language error messages with a log you can copy
- Rebuilding of projects made by an earlier version, from the Library
- Light and dark themes that follow Windows, and keyboard shortcuts

<details>
<summary><b>See everything on one page</b></summary>
<br>

![Feature overview of Platewright Studio](docs/images/features.png)

</details>

## Works with

**Opens editable projects from**

| Slicer | Notes |
|---|---|
| Bambu Studio | Including projects with mixed colors |
| OrcaSlicer | |
| PrusaSlicer 2.x | Single-bed filament projects |
| Snapmaker Orca | |
| Flash Studio | |

A plain 3MF model with solid material or face colors opens too, though it has no slicer settings to carry over.

**Saves projects for**

| Printer | Opens in |
|---|---|
| Snapmaker U1 | Snapmaker Orca |
| Flashforge Creator 5 Pro | Flash Studio |
| Flashforge Creator 5 | Flash Studio |
| Flashforge AD5X | Flash Studio |
| Flashforge Adventurer 5M | Flash Studio |
| Flashforge Adventurer 5M Pro | Flash Studio |

The printer and nozzle menus are filled from the profiles of the slicer you have installed, so the nozzle sizes on offer are the ones your slicer supports.

## What carries over

Platewright Studio carries compatible settings for supports, speeds, layer heights, walls, infill and materials. It keeps mesh painting, transforms, modifiers, and overrides set on single objects, parts or height ranges. Your printer's own profile supplies the machine limits and the startup commands.

Some things it cannot convert, and it says so instead of guessing:

- **Sliced-only files.** A file that holds only G-code has no project to convert.
- **Texture maps and blended face colors.** These need another source file or manual work.
- **Some mixed-color encodings.** A project that uses Bambu's variable-thickness mixed layers is declined with an explanation.

Anything that needs your decision is listed for review on the result screen and at the top of the saved report.

> [!IMPORTANT]
> A passing test slice confirms that your slicer produced toolpaths for the project. Print quality, and how mixed colors look, still take a real print to judge.

## How it has been tested

These results are from the developer's PC, with Snapmaker Orca 2.4.2 and Flash Studio 1.7.23:

- **Every installed profile.** The bundled sample was converted and test sliced with all 24 printer and nozzle profiles. Every one passed every check.
- **A 31-color model.** It uses four spools and 27 mixed shades. It sliced to 146 layers on the Snapmaker U1, the Creator 5 Pro and the AD5X.
- **A 30-color model with a purge tower.** With the tower moved to fit, it sliced to 873 layers on the U1 and the Creator 5 Pro. All 12,528 sampled paint points in the two outputs matched the source.
- **Spool changes on the AD5X.** A six-color striped project was planned, converted and sliced, and the slice confirmed the two planned pauses.
- **Automated tests.** Version 3.1.0 passes 316 of them.

It has not yet been tested on other people's PCs or printers. That is what the first release is for.

## Good to know

- **Flash Studio may change your materials after it signs in.** Flash Studio 1.7.23 signs in a few seconds after it starts. If a project is already open by then, it replaces the project's spool materials with a stock preset. The colors and the head of each slot stay. Check the material of each slot before you slice.
- **Custom head arrangements on the Creator 5 and Creator 5 Pro.** Spools in slot order (slot 1 on head 1, and so on) open cleanly. If you move a spool to a different head, Flash Studio can report that a nozzle cannot print the material. The conversion report tells you when this applies.

## Requirements

- **Windows.** Developed and tested on Windows 11. Windows 10 should work but has not been tested yet.
- **Microsoft Edge WebView2 Runtime.** Windows 11 includes it.
- **Your printer's slicer, installed separately:** Snapmaker Orca for the Snapmaker U1, or Flash Studio for the Flashforge printers.

Projects are converted and sliced on your own PC. Nothing is uploaded.

## Download

**[Download the latest installer](https://github.com/OnQuill/Platewright-Studio/releases/latest).** On that page, choose the file named `Platewright-Studio-Setup` followed by the version number. Platewright Studio is free.

1. Run the installer. It installs for your Windows account only and does not ask for administrator rights.
2. Windows may show a blue **Windows protected your PC** window, because the installer is not code-signed yet. Choose **More info**, then **Run anyway**.
3. Open **Platewright Studio** from the Start menu.

- **Updates.** Once a day Platewright Studio asks this project's Releases page whether a newer version exists, and offers it in the sidebar. Nothing is downloaded or installed until you choose **Update now**. The check sends nothing about you, your PC or your projects, and you can turn it off in Preferences.
- **Removing it.** Use **Installed apps** in Windows Settings. Your library and settings are kept unless you tick the box to remove them. Your 3MF files are never touched.
- **Smart App Control.** A PC with Windows Smart App Control turned on blocks installers that are not code-signed, and this one is not yet.

To hear about new versions, choose **Watch → Custom → Releases** at the top of this page.

## Ideas and feedback

This is the best time to say what you want from it. Useful things to tell us:

- A printer or slicer you want supported
- A project that you could not get to print on your machine, and where it went wrong
- Anything on this page that is confusing or looks missing

[Open an issue](https://github.com/OnQuill/Platewright-Studio/issues/new/choose) to send an idea or report a problem. A rough idea is fine.

## About

Platewright Studio is made by OnQuill LLC. The source code is not published at this time; this repository holds the product page, the downloads and the issue tracker.

Platewright Studio is an independent tool. It is not affiliated with or endorsed by Bambu Lab, Snapmaker, Flashforge, Prusa Research or the OrcaSlicer project. Product names belong to their owners.

© 2026 OnQuill LLC. All rights reserved.
