<p align="center">
  <img src="logo.png" alt="ItzWarped Reference logo" width="160">
</p>

<h1 align="center">ItzWarped Reference</h1>

<p align="center">A <a href="https://geode-sdk.org/">Geode</a> mod for Geometry Dash. Reach 57% and see what happens.</p>

## What it does

When you cross **57%** on a level, the screen flashes white for **0.1 seconds** and shows the text **"ItzWarped Reference"**.

> [!WARNING]
> This mod causes a sudden full-screen white flash. Take care if you or anyone watching is sensitive to flashing lights.

## Features

- Works on non-platformer levels in normal and practice mode
- Can trigger again on each new attempt, including practice respawns from before 57%
- Does not trigger if you spawn past 57% from a start position or checkpoint

## Limitations

- Platformer levels are not supported because they have no percentage
- The level editor's playtest is not supported

## Compatibility

| Requirement | Target version |
|---|---|
| Geometry Dash | 2.2091 |
| Geode | 6.0.0 |

The project is set up to build for Windows, macOS, iOS, and Android (32-bit and 64-bit).

## Installation

You need [Geode](https://geode-sdk.org/install) installed and a built `.geode` file. If you don't have the file, see [Building](#building).

1. Put the `.geode` file in your Geode mods folder.
   - **Windows:** the `geode/mods` folder inside your Geometry Dash folder
   - **Android:** `/storage/emulated/0/Android/media/com.geode.launcher/game/geode/mods/`
2. Restart Geometry Dash.

## Building

### With GitHub Actions

1. Fork this repository, or upload the project to your own, with `mod.json` at the top level.
2. Open the **Actions** tab and enable workflows if GitHub asks.
3. Select **Build Geode Mod**, then **Run workflow**. Pushing a commit also starts a build.
4. When the run succeeds, download **Build Output** from the run page and unzip it to get the `.geode` file.

The workflow file is `.github/workflows/build.yml`. The final packaging step runs only if every platform builds. To build for fewer platforms, remove entries from its `matrix` list.

### On your computer

1. Install the C++ tools, Geode CLI, and Geode SDK by following the [Geode getting started guide](https://docs.geode-sdk.org/getting-started/).
2. Use an SDK version compatible with the target above.
3. From the project folder, run:

```sh
geode build
```

## Customizing

Edit `src/main.cpp`:

| To change | Edit |
|---|---|
| Trigger point | `TRIGGER_PERCENT` |
| Flash length, in seconds | `FLASH_SECONDS` |
| Message | `"ItzWarped Reference"` |
| Background color | `CCLayerColor::create(...)` |
| Text color | `label->setColor(...)` |

If you publish your own version, set `developer` and `id` in `mod.json`.

## Project structure

```text
.
├── .github/workflows/build.yml   # GitHub Actions build
├── src/main.cpp                  # Mod code
├── .gitignore
├── CMakeLists.txt                # Build configuration
├── about.md                      # In-game description
├── changelog.md
├── logo.png                      # Mod icon
├── mod.json                      # Mod information
└── README.md
```

## Reporting problems

Open an issue in this repository. Include your platform, Geometry Dash version, Geode version, what happened, and any crash log or build error.
