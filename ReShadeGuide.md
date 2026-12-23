# Wish Granter — ReShade & Choosing Your Visual Preset

ReShade allows you to customize the appearance of S.T.A.L.K.E.R. 2 using visual presets. Wish Granter separates the main ReShade framework from its optional presets, allowing you to choose the look you prefer.

## 1. Enable ReShade in MO2

- Open Wish Granter's Mod Organizer 2 (MO2).
- Enable **FNS - ReShade Framework - Stalker2** in the left pane.
- Enable any ReShade preset mods you want to use. You can enable multiple presets and switch between them in-game.
- Launch S.T.A.L.K.E.R. 2 through MO2 and load into the game world.

<img width="3116" height="734" alt="image" src="https://github.com/user-attachments/assets/5b1236b6-109d-4e95-8dbc-67733877c6d8" />


## 2. Open ReShade

Press the **Home** key on your keyboard to open the ReShade overlay.

If a first-time tutorial appears, complete or skip it.

<img width="1352" height="726" alt="image" src="https://github.com/user-attachments/assets/2a378e0e-aaf2-463e-9d66-3b3f4da2a397" />


## 3. Locate Your Presets

- In the **Home** tab of the ReShade overlay, click the current preset name or preset path near the top.
- In the file browser that opens, select the **ReShadePresets** folder.
- This folder contains the presets provided by the enabled Wish Granter preset mods.

<img width="1356" height="650" alt="image" src="https://github.com/user-attachments/assets/8555801a-6d14-4f00-b51b-df542fe70105" />

## 4. Select a Preset

- Select the `.ini` file for the preset you want to use.
- Allow ReShade a moment to load and compile its effects.
- Press **Home** again to close the overlay and return to the game.


<img width="1348" height="482" alt="image" src="https://github.com/user-attachments/assets/06fb562b-97a9-4151-b7c7-3c779203601b" />


Once you have selected a preset, you can use the left and right arrows beside the preset selector to cycle through available presets in the same folder.

Only one ReShade preset is active at a time. Your selected preset should persist between game sessions, provided its mod remains enabled and ReShade can save its configuration.

---

## Installing Your Own ReShade Presets

Wish Granter uses a modular ReShade implementation, allowing users to install their own presets as individual mods through Mod Organizer 2 (MO2). This allows you to enable, disable, and switch between presets without modifying the main ReShade framework or manually installing files into your game directory.

### 1. Download a ReShade Preset

Download your desired ReShade preset from Nexus Mods or another trusted source. A preset will typically contain an `.ini` file and may include additional shaders and textures required by the preset.

You do not need to install ReShade itself. Wish Granter already provides the necessary framework.

### 2. Prepare the Mod Folder Structure

Create a new folder named after your preset. To protect your custom mod from being removed when updating Wish Granter, prefix the mod name with `[NoDelete]`.

Your preset mod **must** follow the folder structure below to work correctly with Wish Granter's Root Builder implementation.

```text
[NoDelete] My Custom ReShade Preset
└── Root
    └── Stalker2
        └── Binaries
            └── Win64
                ├── ReShadePresets
                │   └── My Custom Preset.ini
                └── reshade-shaders
                    ├── Shaders
                    │   └── (Additional shader files)
                    └── Textures
                        └── (Additional texture files)
```

<!-- INSERT FOLDER STRUCTURE SCREENSHOT HERE -->

#### Important Formatting Requirements

- **Root:** Required for Root Builder to deploy the files to the correct location.
- **ReShadePresets:** All preset `.ini` files must be placed inside this folder so they appear alongside Wish Granter's other presets.
- **reshade-shaders:** Only required if the preset includes additional shaders or textures that are not already provided by Wish Granter.
- **Shaders:** Contains shader effect files, typically `.fx` and `.fxh` files.
- **Textures:** Contains any additional textures required by the shaders.
- **Unique filenames:** Give your preset a unique `.ini` filename to avoid overwriting another preset.

> [!IMPORTANT]
> Do not include another ReShade installation, injector DLL, `ReShade.ini`, or other framework files in your preset mod. Your preset should function as an add-on to Wish Granter's existing ReShade framework, not as a replacement.

### 3. Install Your Preset Through MO2

1. Compress your newly formatted mod into a `.zip` or `.7z` archive.
2. Open Wish Granter's MO2 instance.
3. Drag and drop the archive into the **Downloads** tab on the right side of MO2.
4. Double-click the archive to install it.
5. Ensure the installed mod has the `Root` folder at its top level.
6. Ensure the installed mod's name begins with `[NoDelete]`.
7. Enable your new preset mod in the left pane of MO2.
8. Position your preset mod below the main **FNS - ReShade Framework - Stalker2** mod.
9. Ensure the main ReShade framework is also enabled.

<!-- INSERT MO2 SCREENSHOT HERE -->

> [!NOTE]
> You can have multiple ReShade preset mods enabled simultaneously. Enabling a preset mod in MO2 makes it available for selection in-game; it does not automatically activate that preset.

### 4. Select Your Preset In-Game

1. Launch S.T.A.L.K.E.R. 2 through MO2.
2. Load into the game world.
3. Press **Home** to open the ReShade interface.
4. Click the preset selection field near the top of the interface.
5. Navigate to the `ReShadePresets` folder.
6. Select your newly installed preset `.ini` file.
7. Allow ReShade to finish compiling its shaders.
8. Press **Home** again to close the interface.

<!-- INSERT RESHADE PRESET SELECTION SCREENSHOT HERE -->

You can also use the left and right arrows beside the preset selection field to cycle between available presets within the selected folder.

### 5. Troubleshooting

If your custom preset does not appear or function correctly, verify the following:

- The main ReShade framework and your custom preset mod are both enabled in MO2.
- Your preset mod follows the exact folder structure shown above.
- Your preset `.ini` file is inside the `ReShadePresets` folder.
- All required additional shaders and textures are installed.
- Your preset mod does not contain a separate ReShade framework or injector.
- Your additional shaders are compatible with Wish Granter's existing ReShade implementation.
- Your custom preset does not overwrite another preset or introduce incompatible shader versions.

> [!WARNING]
> Third-party ReShade presets may require additional dependencies, specific ReShade versions, or incompatible shader implementations. Compatibility, visual quality, and performance are not guaranteed. User-added presets are considered personal customizations and may fall outside the scope of official Wish Granter support.

> [!TIP]
> Keep each custom preset installed as a separate MO2 mod with the `[NoDelete]` prefix. This keeps your installation modular, simplifies troubleshooting, helps preserve your customizations between Wish Granter updates, and allows you to remove individual presets without affecting the main ReShade framework.

---

## General Troubleshooting

- **ReShade does not open:** Verify that the main ReShade framework is enabled and that you launched the game through Wish Granter's MO2 instance.
- **A preset is missing:** Exit the game, verify that its preset mod is installed and enabled in MO2, then relaunch the game and check the `ReShadePresets` folder again.
- **Performance is reduced:** Try a different preset. Some ReShade effects are more demanding than others.
- **Want to play without ReShade?** Exit the game and disable the main ReShade framework and its preset mods in MO2 before relaunching.

> **Tip:** Presets can look different depending on your display, HDR settings, and other visual enhancements. Choose whichever preset looks best to you.
