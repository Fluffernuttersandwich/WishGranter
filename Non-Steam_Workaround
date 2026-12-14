
# 🛠️ Experimental Workaround — Non-Steam Versions of STALKER 2

> [!WARNING]
> WISH GRANTER is developed and tested using the Steam version of S.T.A.L.K.E.R. 2: Heart of Chornobyl.
>
> The following is an experimental, community-suggested workaround for users who legitimately own the game through another retailer.
>
> Compatibility is not guaranteed, and technical support for non-Steam installations may be limited.

## Overview

Wabbajack may be unable to locate your STALKER 2 installation if you purchased the game through a retailer other than Steam.

This workaround attempts to make your existing game installation discoverable by Wabbajack by recreating the directory structure and application manifest associated with a Steam installation.

This does not grant ownership of the Steam version, download game files, bypass DRM, or convert your game into the Steam edition.

## Potentially Compatible Retailers

- GOG
- Epic Games Store
- Microsoft Store / Xbox Game Pass

Compatibility with each retailer has not been independently verified. Microsoft Store and Xbox Game Pass installations may present additional complications due to differences in executable files, directory structures, permissions, and game management.

## Prerequisites

- A legitimate copy of STALKER 2.
- The game version currently supported by WISH GRANTER.
- A clean, unmodified game installation.
- Steam installed on your computer.
- A Steam Library folder.
- Sufficient storage space.
- The latest supported version of Wabbajack.

Before proceeding, confirm that your unmodded game launches successfully through its original retailer.

---

## Step 1 — Locate Your Steam Library

Open Steam and navigate to:

**Steam → Settings → Storage**

Identify the location of an existing Steam Library.

For example:

```text
D:\SteamLibrary\
```

Inside this folder, you should have the following directory structure:

```text
D:\SteamLibrary\
└── steamapps\
    └── common\
```

Your Steam Library may be located on a different drive.

Completely exit Steam before proceeding.

---

## Step 2 — Prepare the STALKER 2 Game Directory

Locate your existing STALKER 2 installation.

Create a folder inside your Steam Library's `common` directory named:

```text
S.T.A.L.K.E.R. 2 Heart of Chornobyl
```

For example:

```text
D:\SteamLibrary\steamapps\common\S.T.A.L.K.E.R. 2 Heart of Chornobyl\
```

Copy the contents of your existing STALKER 2 installation into this folder.

The resulting directory should resemble:

```text
D:\SteamLibrary\steamapps\common\
└── S.T.A.L.K.E.R. 2 Heart of Chornobyl\
    ├── Engine\
    ├── Stalker2\
    ├── Stalker2.exe
    └── Other game files...
```

> [!IMPORTANT]
> Do not accidentally create an additional nested game directory.
>
> We recommend copying rather than moving your original installation for initial testing. Moving the original installation may prevent your retailer's launcher from locating, updating, or repairing the game.
>
> Some retailers may not support launching the game from a copied directory.

---

## Step 3 — Generate a Steam Application Manifest

Steam uses `.acf` application manifest files to maintain information about installed games.

We will attempt to create a local application manifest corresponding to STALKER 2 so that Wabbajack can discover the game directory.

Open the following community-created tool:

[Steam Manifest Generator](https://websim.com/@ecut_games/steam-manifest-generator)

Enter the following information:

| Field | Value |
|---|---|
| App ID | 1643320 |
| Game Name | S.T.A.L.K.E.R. 2: Heart of Chornobyl |
| Install Directory | S.T.A.L.K.E.R. 2 Heart of Chornobyl |

The Install Directory field should match the folder name created in Step 2 exactly.

Do not enter the full directory path into the Install Directory field.

If additional fields are required, such as Build ID, consult the following page for reference:

[STALKER 2 — SteamDB](https://steamdb.info/app/1643320/)

Do not assume that your retailer's game build is identical to the latest Steam build. Changing the Build ID in a manifest does not change your actual game version.

Generate and download the application manifest.

The resulting file should be named:

```text
appmanifest_1643320.acf
```

> [!NOTE]
> The manifest generator is a third-party community tool and is not affiliated with WISH GRANTER, Steam, or Wabbajack.
>
> Do not provide Steam credentials, passwords, authentication tokens, or other sensitive account information.

---

## Step 4 — Install the Application Manifest

Place the generated file directly inside your Steam Library's `steamapps` directory.

For example:

```text
D:\SteamLibrary\steamapps\appmanifest_1643320.acf
```

Your directory structure should now resemble:

```text
D:\SteamLibrary\
└── steamapps\
    ├── appmanifest_1643320.acf
    └── common\
        └── S.T.A.L.K.E.R. 2 Heart of Chornobyl\
            ├── Engine\
            ├── Stalker2\
            ├── Stalker2.exe
            └── Other game files...
```

> [!IMPORTANT]
> The `.acf` file belongs inside the `steamapps` directory, NOT inside the STALKER 2 game directory.
>
> Enable File Name Extensions in Windows File Explorer to ensure the file has not accidentally been named `appmanifest_1643320.acf.txt`.
>
> Do not overwrite an existing manifest belonging to a legitimate Steam installation of STALKER 2.

---

## Step 5 — Install WISH GRANTER Through Wabbajack

Keep Steam closed for the initial detection test.

1. Launch Wabbajack.
2. Select **Browse Modlists**.
3. Locate **WISH GRANTER**.
4. Begin the installation process.
5. Select your WISH GRANTER installation and download locations.
6. Allow Wabbajack to complete the installation.

If the workaround is successful, Wabbajack should recognize your STALKER 2 directory.

> [!WARNING]
> Successfully detecting the game does not guarantee that Wabbajack can complete the installation.
>
> Differences between retailer-specific game files may cause missing source file errors, hash mismatches, or other installation failures.

Your WISH GRANTER installation directory must remain separate from the STALKER 2 game directory.

---

## Step 6 — Launch WISH GRANTER

Once Wabbajack has successfully completed the installation:

1. Navigate to your WISH GRANTER installation directory.
2. Launch `ModOrganizer.exe`.
3. Select your preferred WISH GRANTER profile.
4. Confirm that MO2 is pointing to the intended STALKER 2 installation.
5. Select the STALKER 2 executable.
6. Click **Run**.

Your original retailer's launcher may need to be running, depending on your version of the game.

If the game fails to launch, do not attempt to replace retailer-specific executables, authentication files, or DRM components with files obtained from unofficial sources.

---

## Troubleshooting

### Wabbajack Cannot Locate STALKER 2

Verify the following:

- Steam recognizes the selected Steam Library location.
- The App ID is `1643320`.
- The manifest is named `appmanifest_1643320.acf`.
- The manifest is located directly inside `steamapps`.
- The game is located inside `steamapps\common`.
- The manifest's Install Directory matches the actual game folder name.
- The game directory contains the expected executable and game files.
- Wabbajack has been completely restarted since creating the manifest.

### Wabbajack Reports Missing Game Files

Your retailer's version of STALKER 2 may contain files that differ from those used to compile WISH GRANTER.

Confirm that:

- Your game version matches the supported version.
- You own and have installed any required DLC.
- Your game installation is complete and unmodified.

If the required files differ between retailers, this workaround may not be sufficient.

### MO2 Launches to a Black Screen or Crashes

Potential causes include:

- Retailer-specific executable differences.
- Incompatible DLL injectors.
- UE4SS compatibility issues.
- ASI Loader compatibility issues.
- Root Builder deployment issues.
- Missing DLC or incompatible game versions.
- Retailer-specific launcher requirements.

Confirm that your original, unmodified game still launches successfully.

### Updating STALKER 2

Continue to manage game updates through the retailer from which you purchased STALKER 2.

Do not use Steam to update or verify your non-Steam game files.

If you copied your game into the Steam Library, you may need to synchronize the copied installation after updating your original game.

Always wait for WISH GRANTER to confirm compatibility with a new game version before updating.

### Reverting This Workaround

If the workaround is unsuccessful:

1. Close STALKER 2, MO2, Wabbajack, and Steam.
2. Remove the application manifest you manually created.
3. Remove the duplicate game installation if you created one.
4. Retain your original retailer-managed installation.
5. Continue launching and updating your game through its original retailer.

Do not delete your original game installation or saved games.

---

## Community Testing & Support

If you successfully install WISH GRANTER using a non-Steam version of STALKER 2, please report your results in the WISH GRANTER Discord.

Please include:

- Retailer (GOG, Epic Games Store, Xbox, etc.).
- STALKER 2 game version.
- Installed DLC.
- Wabbajack version.
- WISH GRANTER revision.
- Selected MO2 profile.
- Whether Wabbajack completed the installation.
- Whether the game successfully launched.
- Any additional steps that were required.
- Any relevant errors or logs.

Successful community testing will help us determine whether additional storefronts can be supported in future WISH GRANTER releases.

## Credits

Special thanks to **Inquisition** for sharing the original Steam application manifest workaround with the modding community.

---

**Good hunting, Stalker.**
