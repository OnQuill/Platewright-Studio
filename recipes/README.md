# Shared setups

This folder holds the setups people have published for Platewright Studio. A setup, or recipe, is the set of choices that made one model work on one printer: the printer and nozzle, where each color goes, whether the plates were rearranged, and what the test slice measured.

## Using one

You do not need to do anything here. When you open a model in Platewright Studio, it looks through this list on your own PC and tells you when someone has shared a setup for that model on your printer. **Use this setup** fills in their choices. Your own conversion and test slice still check everything before a file is saved.

The app downloads the whole list and searches it locally, so nothing tells GitHub or anyone else which models you have. You can switch the lookup off under Preferences.

## Sharing one

Convert a project in Platewright Studio, then press **Share this setup…** beside the result. You see exactly what will be shared before anything leaves your PC. Publishing opens a form on this page in your browser with the recipe filled in, and you press Submit yourself. You need a free GitHub account.

You can also save a recipe as a file and send it to a friend, who opens it from **Shared setups…** in the app.

## What a recipe holds

- The model's title, its public design number where it has one, and a fingerprint of its shape. The fingerprint cannot be turned back into the model.
- The printer model, nozzle size and slicer version.
- The choices: which colors are kept and where the others go, which head prints which color, whether the plates were rearranged, and which tunings were on.
- What the test slice measured: time and filament for each plate.
- Whether the author printed it, and a short note and a display name if they chose to add them.

It holds no email, no file path, nothing about the PC, and no part of the model.

## How a recipe gets into the list

Recipes arrive as issues on this page. Each one is read and checked before it is added to `index.json`, so the list stays clean. A recipe can be taken down at any time: open an issue and say which one.
