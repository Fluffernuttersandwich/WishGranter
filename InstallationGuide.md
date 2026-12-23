# WISH GRANTER Mod List -- Installation Guide

## 📌 Overview

Welcome to the **Wish Granter (WG) Mod List Installation Guide** for
**S.T.A.L.K.E.R. 2: Heart of Chornobyl**.

WG is a modular **Wabbajack Mod List** using **Mod
Organizer 2 (MO2)**. 

It is designed to improve and expand the Zone while
keeping the experience recognizable as S.T.A.L.K.E.R. 2.


------------------------------------------------------------------------

## ⚙️ System Requirements

- Windows 10 / 11

---

Linux support is unofficial, but Community Members have managed it and provided us with a guide.
  
[**Linux_InstallationGuide**](https://github.com/Fluffernuttersandwich/WishGranter/blob/main/Linux_InstallationGuide.md) 

_I do not officially support Linux installations, because I don't use it and can't/won't help you with it._

---

If you can comfortably run vanilla **S.T.A.L.K.E.R. 2**, you should have
a reasonable starting point for WG.


<img width="2748" height="1426" alt="image" src="https://github.com/user-attachments/assets/80ebe4eb-20aa-4722-8a27-e96aebd137b3" />


Some of the optional mods like Ultra+ (U+) presets, ReShades, Flora, and A-Life mods may be more demanding than the vanilla game. These can optionally be toggled On/Off.

WG is roughly a 20GB download, and unzipped is another 20GB, so about **40GB total storage required for the pack**. 


## 🛠️ Required Software

Before installing WG, please make sure you have the following installed:


### ✅ Microsoft Visual C++ Redistributable (x64) and .NET

Many Windows games, modding tools, and native plugins require the Microsoft Visual C++ runtime libraries and .NET.

You may already have these. If you already have these installed, you can skip this step.

**Download:**

- Make sure you have all the Visual C++ Redistributable Runtimes installed on your OS. https://aka.ms/vs/17/release/vc_redist.x64.exe
- Make sure you have the latest .NET Framework installed on your OS. https://dotnet.microsoft.com/en-us/download/dotnet-framework


### ✅ S.T.A.L.K.E.R. 2: Heart of Chornobyl

WG requires a legitimate **Steam** installation of S.T.A.L.K.E.R. 2: Heart of Chornobyl.

The game must be installed and updated before installing the mod list.

Currently we only officially support **Steam** installations. I do not have Stalker2 from other retailers to test. 

Please see the unofficial "Non-Steam_Workaround.md" on the GitHub for how to use this Mod List with Stalker2 from other retailers.
https://github.com/Fluffernuttersandwich/WishGranter/blob/main/Non-Steam_Workaround.md

If you want to donate a copy from a different Platform like GOG, or help me figure it out for the Wabbajack installer, I'd be grateful.
It would require a Pull Request from Wabbajack's GitHub to work like how I set up this one up for Steam:
https://github.com/wabbajack-tools/wabbajack/pull/2963

------------------------------------------------------------------------

# 🧹 BEFORE INSTALLING -- CLEAN YOUR GAME

This section is **mandatory**, especially if you have ever modded
S.T.A.L.K.E.R. 2 before.


> [!WARNING]
> An empty `~mods` folder does **not** by itself prove
> that your installation is clean.


WG cannot reliably manage mods that are being loaded outside of its
MO2 environment.


> [!CAUTION]
>
> **WG expects a clean, unmodded S.T.A.L.K.E.R. 2 installation.**
>
> Mods left behind by **Steam Workshop, Vortex, or manual installation**
> can load outside of WG's MO2 setup and cause conflicts that MO2
> cannot properly manage or troubleshoot.


##  Step 0 -- Disable automatic updates for Stalker2 in Steam

Steam > Stalker2 > Manage button (gearwheel icon) > Properties > Updates > set Automatic Updates to: Wait until I launch the game.

<img width="924" height="550" alt="image" src="https://github.com/user-attachments/assets/e337a854-e167-4107-8a2b-0898ed1c90fc" />
<img width="1656" height="970" alt="image" src="https://github.com/user-attachments/assets/e07c7a6d-9805-48f4-8d2d-c799c4275409" />


This step protects your game from automatic updates breaking your mod list and saved game!

Wait until we update to the latest game version and/or push a new Revision for WG! 

When we give you the all-clear, manually update Stalker2 through Steam, then WG through Wabbajack.


## 🟣 Step 1 -- Remove Steam Workshop Mods

If you have ever subscribed to S.T.A.L.K.E.R. 2 mods through Steam
Workshop:

1.  Open **Steam**.
2.  Go to **S.T.A.L.K.E.R. 2: Heart of Chornobyl → Workshop**.
3.  Open **Your Files / Subscribed Items**.
4.  Unsubscribe from **all S.T.A.L.K.E.R. 2 Workshop mods and
    collections**.
5.  Allow Steam to finish processing the changes.

Steam Workshop files for S.T.A.L.K.E.R. 2 are normally stored beneath:

``` text
<Steam Library>\steamapps\workshop\content\1643320\
```

After unsubscribing, inspect that location for leftover Workshop
content.


> [!WARNING]
> An empty `~mods` folder does **not** by itself prove that
> your game is unmodded. Steam Workshop content is stored separately.

Do not subscribe to Steam Workshop mods while using the WG Mod List.


<img width="1652" height="570" alt="image" src="https://github.com/user-attachments/assets/bf5d9c36-7174-4d32-a3c4-65aaa1a23eee" />


------------------------------------------------------------------------

## 🟠 Step 2 -- Remove Vortex Mods

If you have **ever used Vortex** to mod S.T.A.L.K.E.R. 2:

1.  Open **Vortex**.
2.  Select **S.T.A.L.K.E.R. 2: Heart of Chornobyl**.
3.  Disable **all** S.T.A.L.K.E.R. 2 mods.
4.  Use **Purge Mods**.
5.  Apply/Deploy the disabled state if Vortex prompts you to deploy
    changes.
6.  Confirm that Vortex is no longer deploying S.T.A.L.K.E.R. 2 mods.
7.  Close Vortex.


> [!CAUTION]
> Do not use Vortex to manage S.T.A.L.K.E.R. 2 while using WG.
>
> Files deployed by Vortex exist outside WG's MO2 management and
> can create conflicts that are difficult to identify.

<img width="2652" height="1118" alt="image" src="https://github.com/user-attachments/assets/1446e6d3-4d3e-4f4d-bf1c-3c7613226d26" />


------------------------------------------------------------------------

## 🟡 Step 3 -- Empty the Vanilla `~mods` Folder

Manually open your S.T.A.L.K.E.R. 2 installation directory.

For a typical Steam installation:

``` text
...\SteamLibrary\steamapps\common\S.T.A.L.K.E.R. 2 Heart of Chornobyl\
```

Navigate to:

``` text
Stalker2\Content\Paks\~mods\
```

The vanilla game's `~mods` folder should contain **no manually installed
mods** before using WG.

Look for files such as:

``` text
*.pak
*.ucas
*.utoc
```

and any mod folders/packages you previously installed manually.


> [!CAUTION]
>
> Do **not** simply assume this folder is clean because
> Vortex says your mods are disabled.
>
> **Open the folder and check it yourself.**


WG will manage its own mod files through MO2. Do not manually copy
WG's PAK files into the vanilla `~mods` directory.


<img width="2432" height="586" alt="image" src="https://github.com/user-attachments/assets/60f9d9ac-0a34-4119-bd5e-bc862f6ee826" />

---

> [!CAUTION]
> Do **not** add any mod to this mod list that requires you to manually add/configure an Engine.ini file!

Press **Win + R**, this will open the Run box, then paste the following into it, and press **Enter**:

``` text
%LOCALAPPDATA%\Stalker2\Saved\Config\Windows
```
It will open up:
``` text
C:\Users\YourUserName\AppData\Local\Stalker2\Saved\Config\Windows
```

If it contains an Engine.ini file, you must delete it! 


<img width="1704" height="923" alt="image" src="https://github.com/user-attachments/assets/b676aba5-88b0-49fd-bd1a-169cf622cb06" />


------------------------------------------------------------------------

## 🟢 Step 4 -- Verify the Vanilla Game

After removing Steam Workshop, Vortex, and manually installed mods:

1.  Open **Steam**.
2.  Steam > Stalker2 > Manage (gearwheel icon) > Properties > Installed Files.
3.  Select **Verify integrity of game files**. It might/might-not download missing files.
4.  Allow Steam to complete the verification (and download if it happens).
5.  Launch S.T.A.L.K.E.R. 2 **directly from Steam once**.
6.  Reach the main menu.
7.  Exit the game.

If the vanilla game does not launch correctly, **stop here and fix the
vanilla installation before installing WG**.

This gives us a known-good baseline for troubleshooting.


<img width="3762" height="1334" alt="image" src="https://github.com/user-attachments/assets/a71df74c-0663-4026-8e14-58256475b74c" />


------------------------------------------------------------------------

# 🌐 Step 5 -- NexusMods Account

Create and/or sign into your Nexus Mods account:

https://users.nexusmods.com/register

### 💎 Nexus Mods Premium

-   Automatic downloads through Wabbajack
-   Faster installation
-   Strongly recommended for large mod lists

### 🆓 Free Nexus Mods Account

-   Wabbajack can still be used
-   Nexus downloads require manual confirmation
-   Installation will take considerably longer


Our recommendation is purchasing one-month of Premium, download this mod list, and any others you're interested in, then cancel the subscription.

------------------------------------------------------------------------

# 📦 Step 6 -- Install Wabbajack

Download the latest version of the Wabbajack application from:

https://www.wabbajack.org/


> [!WARNING]
> You must be on Wabbajack version 4.3.2.0 or newer.
> 
> Older versions of Wabbajack will not find the Stalker2 game, you must download the very latest version!


> [!TIP]
> Keep Wabbajack and your mod list outside Windows-protected folders.

**_Avoid_** installing Wabbajack/WG into locations such as:

``` text
C:\Program Files\
C:\Program Files (x86)\
C:\Users\<You>\Documents\
C:\Users\<You>\Desktop\
C:\Users\<You>\OneDrive\
```

You _cannot_ run the wabbajack.exe from: 
``` text
C:\
```


I'd recommend creating a folder like one of these for installing the wabbajack.exe file into like this:
``` text
C:\Wabbajack
or
D:\Wabbajack
```


<img width="1414" height="748" alt="image" src="https://github.com/user-attachments/assets/10369f77-189e-4009-a204-d78c112d7fe0" />


Do **not** use your S.T.A.L.K.E.R. 2 game directory as the WG
installation location. 

Do **not** run the wabbajack.exe from your game directory either!

After installing Wabbajack, open Wabbajack and sign into **NexusMods** when prompted.


<img width="2136" height="970" alt="image" src="https://github.com/user-attachments/assets/eb91534e-1664-452d-b24f-8921a4f32fe0" />


------------------------------------------------------------------------

# 📁 Step 7 -- Create the WG Installation Folder

A simple folder near the root of an SSD is recommended.

Choose one like the Examples below:

``` text
C:\Wabbajack_ModLists\WishGranter
or
D:\Wabbajack_ModLists\WishGranter
or
E:\WishGranter
```

Your Wabbajack folder, WG installation folder, and vanilla S.T.A.L.K.E.R. 2 installation are all **separate locations**.

------------------------------------------------------------------------

# ⬇️ Step 8 -- Install WG

### WishGranter is available in the Wabbajack application's Gallery.

1.  Open the **Wabbajack** application by running wabbajack.exe.
2.  Browse Modlists.
3.  Games Dropdown: Stalker2
4.  Click into WishGranter, then hit the Download and Install WishGranter button.
5.  Select and/or create the Installation folder for WishGranter.


<img width="1804" height="1374" alt="image" src="https://github.com/user-attachments/assets/d9e2bcca-5e1c-4c6d-ad08-c948aa7dfff6" />

<img width="2796" height="1306" alt="image" src="https://github.com/user-attachments/assets/d970c4a3-5c8d-4e49-87da-3743af0ce448" />


Choose the folder you created in Step 7, like the Examples below:

``` text
C:\Wabbajack_ModLists\WishGranter
or
D:\Wabbajack_ModLists\WishGranter
or
E:\WishGranter
```

<img width="3424" height="1758" alt="image" src="https://github.com/user-attachments/assets/6e26099c-44a6-49ef-acea-302675cca356" />


Wabbajack will automatically populate a **Download Location** for the original mod
archives.

Example:

``` text
C:\Wabbajack_ModLists\WishGranter\downloads
or
D:\Wabbajack_ModLists\WishGranter\downloads
or
E:\WishGranter\downloads
```

> [!WARNING]
>
> The **Installation Location must not be your
> S.T.A.L.K.E.R. 2 game directory** and must not be the same folder as
> another Wabbajack list.

Click **Install** and allow Wabbajack to complete.



------------------------------------------------------------------------

## ⏳ Download Expectations

### 💎 Nexus Premium Account

-   "One-touch" download process. Downloads are automated
-   Faster download speeds. It should take 5-60 minutes based on your network speed.

### 🆓 Nexus Free Account

-   Nexus downloads require you to manually click through each download page one at a time.
-   Expect considerably more clicking and much slower download speeds.
-   This will take you hours to click through.
-   This is painful, which is why we recommend paying for Premium.


Download and Installation speed depends on your account type, network speed, and hardware.

------------------------------------------------------------------------

# 🛠️ Wabbajack Download Troubleshooting

## 🔴 A Mod Failed to Download

First:

1.  Wait a few minutes. Sometimes Nexus has a hiccup and a mod is temporarily unavailable.
2.  Run the WG download and installation process again from the Wabbajack application. Using the **same installation and
    download paths**.


Wabbajack will reuse files that were already downloaded successfully.


If a required archive has been removed or replaced by a mod author,
WG itself may need an update before Wabbajack can complete the installation. 
Let us know in the Discord if you see any repeated failures to download something.


## ❌ Game File Source Missing

A missing game-file/source error can indicate that the installed game
version does not match the version expected by the current WG
release.

Confirm:

-   Steam has finished Installing/Updating S.T.A.L.K.E.R. 2
-   You own a legitimate copy of the game (we will not help you with pirated versions!)
-   The WG release supports your currently installed game version
-   Steam verification completed successfully

------------------------------------------------------------------------

# ✅ Installation Complete

## Super important and easily missed step: Once all the downloads have completed in the Wabbajack application, hit the _Install_ button!

When Wabbajack reports that installation completed successfully, close
Wabbajack.

Navigate to your WG installation and run:

``` text
ModOrganizer.exe
```

------------------------------------------------------------------------

# ▶️ Step 9 -- Launch WG Through MO2

On first launch, MO2 may ask about Nexus/NXM integration. 
Accept the association when appropriate. 
This simply tells NexusMods that you want this instance of MO2 to be able to download mods directly.


In MO2:

1.  Select the Profile of your choice from the Profile dropdown in MO2.
2.  Confirm **S.T.A.L.K.E.R. 2: Heart of Chornobyl** is selected in the
    executable dropdown.
3.  Click **Run**.

> [!IMPORTANT]
>
> ALWAYS launch WG through Mod Organizer 2.
>
> Steam may be running in the background,
> but **MO2 should initiate the WG modded game launch**.
>
> Do _not_ launch the game from a normal Steam shortcut, desktop
> S.T.A.L.K.E.R. 2 shortcut, or the game's executable when you intend to
> play WG. Doing that will load the vanilla game.

💡 You may want to pin WG's `ModOrganizer.exe` to your taskbar or
create a convenient shortcut.

------------------------------------------------------------------------

# 🎮 MO2 Profiles

WG is designed to be modular, and MO2 profiles make experimentation
much safer.

### **Choose one of the main Profiles**

These are the official configuration shipped with the list. Keep the
profile you chose available as your clean reference configuration.

## 🛠️ Create a Personal Profile

In MO2:

``` text
Profile dropdown → Manage
```

Copy the supplied Profile you want to use and rename it as you like.


<img width="1557" height="726" alt="image" src="https://github.com/user-attachments/assets/f5ad8dca-2426-4c09-9d1c-edec75574901" />


<img width="1983" height="1054" alt="image" src="https://github.com/user-attachments/assets/6269ff40-3a2e-4cbd-85d8-a712899ecf1d" />


Examples:

``` text
Clikrad's Roadside Cinema
[NoDelete]Clikrad's Roadside Cinema - Personal
[NoDelete]Clikrad's Roadside Cinema - Testing
```

This gives you a sandbox for enabling, disabling, or experimenting with
mods while preserving the official WG configuration Profiles.

------------------------------------------------------------------------

# ⚙️ Understanding the WishGranter Mod List

WG is intended to be more modular than a traditional locked-down
overhaul.

Pay attention to:

-   MO2 Separators
-   Mod names
-   The **Notes** column
-   Highlighted Notes contain very important information!
-   Compatibility warning Pop-Ups
-   Required dependencies
-   Optional variants
-   Mods marked as unsafe to change during an existing playthrough
-   Mods that require a New Save
-   When the MO2 application is locked, do not unlock it, or End MO2 Process, it must exit gracefully to keep your game directory clean!
-   Be patient when exiting the game! Give MO2 a few minutes to unlock before exiting the application!

Cursor-hover over MO2 Notes when additional information is available.

> [!TIP]
> Read highlighted Notes and warning pop-ups before enabling or disabling unfamiliar mods.

------------------------------------------------------------------------

# 🗑️ Uninstalling WG

Because WG is managed separately from the vanilla game, removing
the list should generally be straightforward.

1.  Close S.T.A.L.K.E.R. 2.
2.  Close Mod Organizer 2.
3.  Delete the WG installation folder.

If your download archives are stored elsewhere, delete those separately
only if you no longer want them.

Your vanilla S.T.A.L.K.E.R. 2 installation should remain separate and clean.

If you manually changed the vanilla game directory outside of WG,
those changes are **not** automatically removed by deleting WG.

------------------------------------------------------------------------

# 🧠 Final Notes

WG is built around a simple idea:

> **Keep the vanilla game directory clean. Let MO2 manage the mods in its virtual file system.**

For the smoothest experience:

-   Keep Steam Workshop mods unsubscribed
-   Don't use mods for Stalker2 with Vortex.
-   Keep manually installed mods out of the vanilla `~mods` folder
-   Never use an Engine.ini!
-   Launch through WG's MO2
-   Use copied MO2 profiles when experimenting
-   Read mod Notes before changing unfamiliar options
-   Let WG updates handle tested mod-version changes
-   Be patient when launching and exiting from the game.

Welcome to the Zone.

**Enjoy your experience with WISH GRANTER.**


<img width="1536" height="1024" alt="Virgin_Vortex_vs_Chad_MO2" src="https://github.com/user-attachments/assets/32235f59-b5d1-488c-95a4-4e68aff8fc74" />
