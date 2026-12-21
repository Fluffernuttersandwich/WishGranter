# WISH GRANTER Mod List — Linux Installation Guide
This guide was provided by Community Member: **CNNR**
## Overview

Wish Granter (WG) is a modular Wabbajack mod list for **S.T.A.L.K.E.R. 2: Heart of Chornobyl**, managed through Mod Organizer 2 (MO2).

This community-contributed guide describes how to install Wish Granter on Linux using **Jackify**, and launch it using either PortProton or Steam with GE-Proton.

> [!IMPORTANT]
> Linux installations are experimental and are not officially supported by the Wish Granter team. These instructions document a community-reported working configuration, not a guarantee of compatibility across Linux distributions, hardware, or future releases.

## Requirements and resources

- A Linux system capable of running S.T.A.L.K.E.R. 2 through Proton.
- A legitimate copy of S.T.A.L.K.E.R. 2, matching the game version required by WG.
- A Nexus Mods account (Premium is recommended for automated downloads).
- Sufficient storage for the game, mod archives, extracted mod list, and compatibility prefixes.
- [Jackify](https://github.com/Omni-guides/Jackify).
- Either [PortProton](https://github.com/Castro-Fidel/PortWINE) or Steam with [GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom) and [Protontricks](https://github.com/Matoking/protontricks).

Read the [main Wish Granter installation guide](InstallationGuide.md), particularly the sections about removing Steam Workshop, Vortex, manually installed mods, and custom `Engine.ini` files. Windows-specific runtime and path instructions do not directly apply to Linux; install Windows components inside the appropriate compatibility prefix instead.

Keep your game installation, Jackify application, and Wish Granter installation in separate locations. Back up your saves and existing configurations before making changes.

---

## Step 1 — Install Jackify

Jackify provides a Linux-based workflow for installing Wabbajack mod lists.

1. Visit the [Jackify repository](https://github.com/Omni-guides/Jackify) and follow its current download instructions.
2. Extract the AppImage if it is distributed inside an archive.
3. If necessary, make the AppImage executable. Open a terminal in the directory containing it and run:

   ```bash
   chmod +x Jackify.AppImage
   ./Jackify.AppImage
   ```

   Replace `Jackify.AppImage` with the actual downloaded filename if it differs.
4. Alternatively, launch the executable AppImage through your file manager.

If the release provides a `SHA256SUMS` file, you can verify the download using the instructions provided by Jackify.


<img width="940" height="385" alt="image" src="https://github.com/user-attachments/assets/f1e723bf-bbb3-4a78-aac6-c34c123a7bf3" />


After Launching it, should be looking somewhat like this: 

<img width="941" height="547" alt="image" src="https://github.com/user-attachments/assets/2af68332-8057-4b31-a9a6-7c09d6a5d2f2" />

## Step 2 — Configure Jackify

<img width="1986" height="1750" alt="image" src="https://github.com/user-attachments/assets/cc9b3899-6629-4376-9830-27874fcb0454" />


1. Obtain the current `WishGranter.wabbajack` file using the distribution information in the [main installation guide](InstallationGuide.md). The guide itself is not the mod list archive.
2. Open Jackify and select **Install a Modlist**.
3. Select the downloaded `.wabbajack` file.
4. Set a dedicated, empty installation directory for Wish Granter and a download directory for its archives. For a fresh installation, the contributor used empty directories.
5. Sign in to Nexus Mods when prompted. If the browser reports successful authentication but Jackify has not updated, return to Jackify or close the completed authentication tab. This resolved the issue for the contributor.
6. Enable the following options if available in your Jackify version:
   - **Auto-accept Steam restart**
   - **Use Wabbajack Linux Beta**

Save your selections. Before starting installation, complete the game preparation below.

<img width="297" height="92" alt="image" src="https://github.com/user-attachments/assets/b08c8c2c-2e49-47db-ab2a-4addbdfa8e39" />


## Step 3 — Prepare the game installation

### Option A — Steam copy (recommended)

Install S.T.A.L.K.E.R. 2 through Steam normally. Ensure the game version matches the current WG release, remove previous mods, verify the game files, and launch the unmodded game once using a working Proton configuration. Reach the main menu and exit.

A typical Steam library location on Linux is:

```text
/run/media/<username>/<drive>/SteamLibrary/steamapps/common/
```

The game directory should be named:

```text
S.T.A.L.K.E.R. 2 Heart of Chornobyl
```

Linux paths are case-sensitive. Preserve the punctuation and spaces shown above. Use your actual Steam library path, not the example literally.

### Option B — Legitimate non-Steam copy (experimental)

The contributor used a manually created Steam library manifest to help Jackify discover a game purchased outside Steam. This is a game-location workaround, not a way to acquire a Steam license or bypass DRM.

> [!WARNING]
> Do not overwrite an existing genuine Steam manifest. Back up any files you change. This workaround is not required for a normally detected Steam installation and may stop working with future updates.

1. Fully exit Steam.
2. In your Steam library's `steamapps/common/` directory, create a folder named exactly `S.T.A.L.K.E.R. 2 Heart of Chornobyl`.
3. Copy your legitimately obtained game files into that folder. Launch the unmodded game once using a compatible launcher (the contributor used PortProton), then exit.
4. In the parent `steamapps/` directory, create a plain-text file named `appmanifest_1643320.acf` (ensure it does not end in `.txt`). Use the following contents:

   ```text
   "AppState"
   {
       "appid"       "1643320"
       "Universe"    "1"
       "name"        "S.T.A.L.K.E.R. 2: Heart of Chornobyl"
       "StateFlags"  "4"
       "installdir"  "S.T.A.L.K.E.R. 2 Heart of Chornobyl"
       "LastUpdated" "0"
       "SizeOnDisk"  "0"
       "buildid"     "0"
   }
   ```

5. Save the file and restart Steam. The contributor reported that Steam displayed the game with a **Purchase** button; this is expected if you do not own the Steam edition. The manifest does not grant ownership.

For additional context, see the [unofficial non-Steam workaround](Non-Steam_Workaround.md). If Jackify cannot identify or validate your game files, do not bypass its validation checks.


<img width="313" height="308" alt="image" src="https://github.com/user-attachments/assets/57af545d-3bf1-4aeb-9dde-6224e4982273" />
<img width="940" height="685" alt="image" src="https://github.com/user-attachments/assets/4ce96f08-e3ab-4b54-a6a5-d84253140b29" />
<img width="940" height="740" alt="image" src="https://github.com/user-attachments/assets/17da4a1a-d85f-438e-b915-32eea1b11c44" />
<img width="940" height="360" alt="image" src="https://github.com/user-attachments/assets/5474599b-3b5a-44ba-8fda-8702d0fb078a" />


## Step 4 — Install Wish Granter

1. Return to Jackify and confirm your mod list, installation path, and download path.
2. Click **Start Installation**.
3. Allow Jackify to download and install the required archives. Free Nexus accounts may require manual download confirmations.
4. Wait for **Installation Complete**.

The contributor received a completion message stating that automatic post-install configuration was skipped because S.T.A.L.K.E.R. 2 was an unsupported game type. If you receive this message after a successful installation, continue with the manual launch configuration below.

If downloads fail, retry using the same directories so completed archives can be reused. If game files fail validation, check your game version and installation before proceeding.

<img width="940" height="242" alt="image" src="https://github.com/user-attachments/assets/fffb8461-edd7-418b-a7e0-1bf27f798a60" />

---

## Step 5 — Configure Mod Organizer 2

Choose **one** of the following launch methods. You do not need to configure both. Each method uses its own Windows compatibility environment (Wine prefix).

### Method A — PortProton

#### A1. Configure the launcher

1. Open your Wish Granter installation folder and locate `ModOrganizer.exe`.
2. Right-click it and select **Open With → PortProton**, or open it using PortProton's application interface.
3. Configure the launcher using the following settings from the contributor's screenshots:

<img width="325" height="297" alt="image" src="https://github.com/user-attachments/assets/28a28b80-b9e0-4fb0-8d2d-e80d03e8a5b0" />

<img width="940" height="735" alt="image" src="https://github.com/user-attachments/assets/3cb4d0af-65f8-4e15-9122-2466e79426fd" />


| Setting | Reported configuration |
| --- | --- |
| PortProton version | 1.7.5 (2481) |
| 3D API | DXVK, VKD3D (Newest), Vulkan 1.3+ |
| Wine runner | GE-PROTON11-19-X86_64 |
| Prefix | DOTNET |

If the runner is not installed, use **Get Other Wine** to download it. A newer runner may work, but the version above is the one shown in the submitted launch configuration.

#### A2. Configure the Wine prefix

1. Open **Main Menu → Wine Settings**.
2. Select the `DOTNET` prefix. Use a dedicated prefix for WG rather than modifying an unrelated application's environment.
3. Open **Winetricks** (the Prefix Manager interface may appear).
4. Under the DLLs/components tab, select the following entries shown as checked in the contributor's screenshots.

| Category | Component identifiers |
| --- | --- |
| Basic Windows components | `atmlib`, `cmd`, `gdiplus`, `mfc42` |
| .NET Framework | `dotnet20sp2`, `dotnet40`, `dotnet45`, `dotnet46`, `dotnet461`, `dotnet462`, `dotnet472`, `dotnet48` |
| Modern .NET runtimes | `dotnet6`, `dotnet7`, `dotnet8`, `dotnet9`, `dotnet10` |
| .NET Desktop runtimes | `dotnetdesktop6`, `dotnetdesktop7`, `dotnetdesktop8`, `dotnetdesktop9`, `dotnetdesktop10` |
| XML components | `msxml3`, `msxml4`, `msxml6` |
| Multimedia and game components | `ogg`, `openal`, `physx`, `quartz`, `xna40` |
| Visual C++ runtimes | `vcrun2005`, `vcrun2010`, `vcrun2012`, `vcrun2013`, `vcrun2022` |

> [!NOTE]
> This is the contributor's reported component selection, not a verified minimum dependency list. Several runtimes overlap or may conflict during installation. The component-selection screenshots also show a Proton-CachyOS runner, whereas the launch settings show GE-Proton. The exact runner used for every dependency installation was not documented. If component installation fails, consult PortProton's documentation rather than forcing installations into an existing working prefix.

5. Apply the selected components and allow installation to finish. Follow any runtime installer prompts.
6. Return to the MO2 launcher and confirm that the intended runner and `DOTNET` prefix are selected.
7. Launch `ModOrganizer.exe`.

Continue to Step 6 once MO2 opens.

### Method B — Steam with GE-Proton and Protontricks

#### B1. Add MO2 as a non-Steam game

1. Open Steam in desktop mode.
2. Select **Games → Add a Non-Steam Game to My Library**.
3. Click **Browse**, change the file filter to show all files if needed, and select `ModOrganizer.exe` from your WG installation.
4. Click **Add Selected Programs**.

#### B2. Select a Proton version

1. Right-click the newly added MO2 entry in your Steam library and open **Properties → Compatibility**.
2. Enable **Force the use of a specific Steam Play compatibility tool**.
3. Select GE-Proton. If it is unavailable, install it using a tool such as ProtonUp-Qt or ProtonUp-rs, then restart Steam. Arch-based users may also have an appropriate AUR package available.
4. Attempt to launch the MO2 shortcut once to initialize its compatibility prefix, then close MO2 if it opens.

#### B3. Install Windows components into the MO2 prefix

Open a terminal and run:

```bash
protontricks --gui
```

1. Enable the display of non-Steam shortcuts if prompted.
2. Select the **MO2 shortcut**, not the S.T.A.L.K.E.R. 2 game entry.
3. Select **Select the default wineprefix → Install a Windows DLL or component**.
4. Install `vcrun2022` and a modern .NET runtime (`dotnet6` or `dotnet8`, as reported by the contributor), if available in your version of Protontricks.
5. Close Protontricks and launch MO2 through its Steam shortcut.

The contributor reported success with this shorter component list. The exact .NET version and GE-Proton build used for this method were not specified.

---

<img width="940" height="735" alt="image" src="https://github.com/user-attachments/assets/65d631af-6363-4342-9106-31e48f162c56" />

<img width="940" height="385" alt="image" src="https://github.com/user-attachments/assets/c5632e22-d4b5-48e9-af95-af4bb0c3120f" />

<img width="940" height="438" alt="image" src="https://github.com/user-attachments/assets/3b1a4b01-1e70-4a66-a450-0dbfa001d05d" />

<img width="839" height="392" alt="image" src="https://github.com/user-attachments/assets/6d50e8dd-456e-4659-8ded-b5df36f4e988" />

<img width="940" height="410" alt="image" src="https://github.com/user-attachments/assets/290de105-6a2d-41a1-9b6f-83cb0b229900" />

<img width="941" height="529" alt="image" src="https://github.com/user-attachments/assets/19279889-744f-4f0f-8280-5d9284996231" />

<img width="940" height="1000" alt="image" src="https://github.com/user-attachments/assets/6bf09b6e-da10-4699-867c-c2c52e356c80" />

<img width="940" height="994" alt="image" src="https://github.com/user-attachments/assets/e328b6a1-29f8-4b61-9df1-4f050bf6f4e4" />

<img width="940" height="488" alt="image" src="https://github.com/user-attachments/assets/73065979-ebf8-4f8c-a632-307788881c4c" />

<img width="940" height="410" alt="image" src="https://github.com/user-attachments/assets/ac428d65-bd6d-4c56-99c6-e72b5ce9f974" />

<img width="940" height="398" alt="image" src="https://github.com/user-attachments/assets/e20a9360-c436-46df-8b8a-8febaf8bbc84" />

<img width="902" height="763" alt="image" src="https://github.com/user-attachments/assets/8f78de9f-1af8-4405-a9d5-17b719d620b6" />

<img width="902" height="763" alt="image" src="https://github.com/user-attachments/assets/4c8b0747-881a-4645-b23c-4497474eb751" />

<img width="556" height="306" alt="image" src="https://github.com/user-attachments/assets/138ff092-784c-4bcd-88d9-a9a61c411d88" />

<img width="940" height="346" alt="image" src="https://github.com/user-attachments/assets/c61cf1bc-1899-4212-ae46-195f5bf73ac7" />

<img width="563" height="256" alt="image" src="https://github.com/user-attachments/assets/72031fa7-cf42-4e56-a476-b9197aa8cd42" />

## Step 6 — Choose a profile and launch the game

<img width="940" height="696" alt="image" src="https://github.com/user-attachments/assets/ee79e7f4-6eef-4233-a227-88003bd94854" />


Once Mod Organizer 2 opens:

1. Select your preferred official WG profile from the profile dropdown. Consult the profile descriptions in the [Wish Granter repository](https://github.com/Fluffernuttersandwich/WishGranter) if you are unsure which to choose.
2. Confirm that S.T.A.L.K.E.R. 2 is selected in MO2's executable dropdown.
3. Click **Run**.
4. Allow MO2 and the game time to initialize.

> [!IMPORTANT]
> MO2 may appear frozen or unresponsive during startup. The contributor reported that the game eventually launched and MO2 displayed its normal locked-while-running message. Do not immediately force-close or unlock MO2. If it remains stuck indefinitely, investigate the logs rather than repeatedly terminating the process.

Always launch Wish Granter through its supplied MO2 instance, using the same launcher and compatibility prefix configured above. Launching the game directly from Steam or PortProton bypasses MO2's mod management.

After exiting the game, wait for MO2 to unlock normally before closing it. This allows its cleanup processes to finish.

## Troubleshooting and support

| Problem | What to check |
| --- | --- |
| Jackify does not open | AppImage permissions and distribution-specific requirements in Jackify's documentation. |
| Nexus login does not complete | Finish authentication in the browser and return to Jackify. |
| Game is not detected | Steam library path, exact folder name, legitimate game installation, and game version. |
| Installation fails on an archive | Retry with the same download path; report recurring missing archives. |
| MO2 does not open | Confirm the selected runner, prefix, and runtime installation. Check launcher logs. |
| MO2 appears frozen after clicking Run | Allow startup time; check logs if the game never appears. |
| Game starts without mods | Ensure the game was launched from WG's MO2 instance. |

When requesting assistance, include your Linux distribution, GPU and driver, Jackify version, Proton/Wine runner, chosen launch method, WG version, profile, and relevant logs. Remove personal information from logs before posting them.

Linux-specific issues may require assistance from the relevant tool's community. Wish Granter's primary supported platform remains Windows.

## Final notes

Keep your vanilla game clean, avoid mixing external mod managers with WG, and preserve the official profiles as reference configurations. Linux compatibility may change as the game, Jackify, Proton, MO2, and individual mods are updated.

**Welcome to the Zone.**

**WISH GRANTER — One Zone. Many Wishes.**
