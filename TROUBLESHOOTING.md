# 🍲 WISH GRANTER Troubleshooting

This guide covers basic troubleshooting and support for **Wish Granter (WG)**, a
Wabbajack Mod List for **S.T.A.L.K.E.R. 2: Heart of Chornobyl**.

## 💬 Getting Support

WG support is provided through the **CLIKRAD GROUP Discord Server**
under the **Stalker2 (S2)** category and its related support channels.

**Discord:** [https://discord.gg/ThxBBCzMNG] 

Before requesting help, please work through the basic troubleshooting
steps below and collect the appropriate logs. Providing useful
information and logs makes it much easier to identify the problem.

------------------------------------------------------------------------

## ✅ Before You Ask for Help

Please check the following first:

-   🎮 Make sure **S.T.A.L.K.E.R. 2** is fully updated through Steam.
-   🍲 Make sure you are using the current version/revision of
    **WG**.
-   🚀 Launch the game through **Mod Organizer 2 (MO2)** using the
    WG installation.
-   🔄 Restart MO2 and the game and try again.
-   📝 If the problem is repeatable, note exactly what you were doing
    when it occurred.
-   🧩 If you added, removed, updated, or changed any mods, mention this
    when requesting support.

### 🛠️ Rule 11

Rule 11 is a widely used community rule in automated modding tools like Wabbajack/MO2 that states: **if you modify a pre-built mod list in any way, you void official support from the list's authors.**

**Why It Exists**

Mod list authors spend hundreds of hours patching, resolving conflicts, and testing a specific combination of mods to ensure stability. Because they cannot troubleshoot unknown variables, they refuse help if the list is altered.

**What Counts as "Rule 11"**

You trigger Rule 11—and are on your own for troubleshooting—if you do any of the following after installing a list:

- Adding new mods (even seemingly harmless texture or UI tweaks).
- Removing or disabling included mods.
- Updating individual mods inside the list manually instead of waiting for an official list update.
- Changing the load order or altering custom patches.

**Common Community Usage**

• "Rule 11-ing a list": Modders frequently use it as a verb (e.g., "I'm going to Rule 11 this list"), meaning they plan to use a curated mod list as a stable baseline and then customize it at their own risk.

• Rule 11 Separators: Many mod list creators actually include a dedicated [Rule 11] separator or section at the bottom of Mod Organizer 2. This gives experienced users a designated spot to place their own added mods, along with tips like adding [NoDelete] to mod names so Wabbajack doesn't wipe them during future updates.

• Safe Exceptions: Most lists allow you to tweak settings inside the in-game Mod Configuration Menu (MCM) without voiding support, unless a specific setting is explicitly marked as "do not touch" in the list's README.

------------------------------------------------------------------------

## 📜 Where to Find Logs for Troubleshooting Assistance

When requesting troubleshooting assistance for **Wish Granter**, providing the appropriate logs can significantly reduce the time it takes to identify and resolve your issue.

Please reproduce the issue before collecting your logs so that they contain relevant information from your most recent game session.

### 1. STALKER 2 Game Logs

Press `Win + R`, paste the following path, and press Enter:

```text
%LOCALAPPDATA%\Stalker2\Saved\Logs
```

Provide the most recent `Stalker2.log` or timestamped game log associated with your issue.

### 2. STALKER 2 Crash Reports

If your game crashes, press `Win + R`, paste the following path, and press Enter:

```text
%LOCALAPPDATA%\Stalker2\Saved\Crashes
```

Locate the most recent crash folder, compress the entire folder into a ZIP archive, and provide it when requesting assistance.

**Important:** The `CrashReportClient.ini` file alone is not a crash report. We need the entire crash folder, particularly the `CrashContext.runtime-xml` and any associated `.dmp` files.

You may see files such as:

``` text
CrashContext.runtime-xml
CrashReportClient.ini
Stalker2.log
UE*.dmp
```

### 3. UE4SS Logs

Open your Wish Granter installation folder and navigate to:

```text
mods\Borscht UE4SS Implementation\Root\Stalker2\Binaries\Win64\ue4ss\
```

Provide the `UE4SS.log` file.

Alternatively, you can access this location through Mod Organizer 2 (MO2):

1. Locate **Borscht UE4SS Implementation** in MO2's left pane.
2. Right-click the mod and select **Open in Explorer**.
3. Navigate to `Root\Stalker2\Binaries\Win64\ue4ss\`.
4. Locate and upload `UE4SS.log`.

### 4. Mod Organizer 2 Logs

If you are experiencing issues launching the game, deploying mods, or using MO2 itself, navigate to the `logs` folder within your Wish Granter installation directory.

Provide the following files, if available:

- `mo_interface.log`
- The most recent `usvfs` log.

These are particularly useful when the game fails to launch entirely or MO2 immediately unlocks after clicking **Run**.

### 5. Additional Information

When requesting troubleshooting assistance, please include:

- Your current Wish Granter revision.
- Which Wish Granter profile you are using.
- Your CPU, GPU, and amount of RAM.
- A description of the issue and when it occurs.
- Whether the issue is consistently reproducible.
- Whether vanilla STALKER 2 launches successfully.
- Whether you have added, removed, disabled, or modified any mods (Rule 11).
- Whether you have switched profiles during your playthrough.
- Any troubleshooting steps you have already attempted.

### Important Reminders

- Always provide the actual log files rather than screenshots of their contents.
- Verify that the timestamps of your logs correspond to the session in which the issue occurred.
- If multiple files are requested, consider compressing them into a single ZIP archive.
- If you are experiencing save-loading crashes, preserve both working and non-working saves.
- Avoid reinstalling the mod list, deleting saves, or making significant changes to your installation before receiving troubleshooting assistance.

Providing complete and accurate information helps the support team identify the underlying issue and get you back into the Zone as quickly as possible.

STALKER 2 stores its logs under your Windows user profile.

### 📄 Normal Game Logs

Press **Win + R**, paste the following path, and press **Enter**:

``` text
%LOCALAPPDATA%\Stalker2\Saved\Logs
```

The full path normally looks like:

``` text
C:\Users\Username\AppData\Local\Stalker2\Saved\Logs
```

For most problems, the file we are interested in is:

``` text
Stalker2.log
```

If you are requesting support for a problem that did **not** crash the
game, please provide the most recent `Stalker2.log`.

------------------------------------------------------------------------

### 📦 If the Game Crashed

Find the **newest crash folder**, ZIP the entire folder, and upload the
ZIP when requesting support.

This is preferable to selecting individual crash files because the
complete crash folder provides more diagnostic information.

------------------------------------------------------------------------

## 🚫 Game Crashes on Startup

If WG crashes before reaching the main menu:

1.  🔄 Restart your computer.
2.  🍲 Start WG's Mod Organizer 2.
3.  👤 Make sure you are using the intended WG profile.
4.  🚀 Run STALKER 2 through MO2.
5.  💥 Reproduce the crash once.
6.  📁 Collect the newest crash report from:

``` text
%LOCALAPPDATA%\Stalker2\Saved\Crashes
```

7.  📦 ZIP the newest crash folder and provide it when requesting
    support.

If you have changed the WG mod configuration, also test with the
**default WG Profile configurations** if possible.

------------------------------------------------------------------------

## 💥 Crashes During Gameplay

For crashes that occur after successfully entering the game, please note
what was happening immediately before the crash.

Useful information includes:

-   📍 Location
-   🎮 What you were doing
-   🔫 Weapon/item being used
-   👤 NPC or mutant involved
-   🎒 Opening an inventory/container
-   🚪 Entering or leaving an area
-   💾 Loading a save
-   🔁 Whether the same action causes the crash again

A crash that occurs **repeatedly under the same circumstances** is
particularly useful for troubleshooting.

Please provide the newest crash folder from:

``` text
%LOCALAPPDATA%\Stalker2\Saved\Crashes
```

------------------------------------------------------------------------

## 🧪 Test Whether the Problem Happens Without WG

One of the most useful troubleshooting questions is:

**Does the same problem happen when running unmodded STALKER 2?**

If the problem also occurs completely unmodded, it may be a STALKER 2,
driver, hardware, Steam, or game-installation problem rather than a
WG problem.

If the problem occurs **only with WG**, we can begin investigating
the mod list.

⚠️ **Do not delete your WG installation just to perform this
test.**

------------------------------------------------------------------------

## 🖼️ Missing Textures, Icons, Models, or Other Visual Problems

If something appears visually broken:

-   📸 Take a screenshot or short video (if necessary).
-   📍 Note where the problem occurs.
-   🔁 Note whether it happens consistently.
-   🍲 Test whether the problem occurs using the default WG
    configuration.
-   🧪 If practical, check whether the same problem occurs in unmodded
    STALKER 2.

Please include the screenshot and your latest:

``` text
Stalker2.log
```

A visual problem that continues to occur without WG may indicate a
problem with the base game rather than the mod list.

------------------------------------------------------------------------

## 🧩 A Mod Does Not Appear to Be Working

Check the following:

-   🚀 Are you launching STALKER 2 through WG's MO2?
-   ☑️ Is the mod enabled in MO2?
-   🔗 Are its required mods also enabled?
-   🔀 Did you change the load order?
-   ⬆️ Did you manually update the mod?
-   📁 Did you install another version of the same mod manually?
-   🍲 Does the problem occur with the default WG configuration?

If you customized your mod selection, include those changes when
requesting support.

------------------------------------------------------------------------

## 📉 Performance Problems

STALKER 2 can be demanding even without mods. If reporting a significant
performance problem, please include:

-   🧠 CPU
-   🎨 GPU
-   💾 Amount of RAM
-   🖥️ Screen resolution
-   ⚙️ Graphics preset
-   🖼️ DLSS / FSR / XeSS setting
-   🎞️ Frame Generation enabled or disabled
-   📊 Approximate FPS
-   📍 Location where the problem occurs
-   🧪 Whether the same performance problem occurs without WG

If possible, compare vanilla STALKER 2 and WG in approximately the
**same location and conditions**.

------------------------------------------------------------------------

## 🔧 Steam Verify Files

Steam's **Verify integrity of game files** feature can repair damaged or
missing base-game files.

⚠️ However, do **not** use Steam verification as a universal first
troubleshooting step unless instructed to do so.

WG or other modding tools may intentionally interact with files
associated with the game installation. Verification can therefore
complicate troubleshooting in some situations.

If support asks you to verify the game, follow the provided instructions
and then retest the problem.

------------------------------------------------------------------------

## ⛔ Things You Should NOT Do

Please avoid drastic troubleshooting steps before asking for help.

Do **not**:

-   🗑️ Delete your entire WG installation before collecting logs.
-   🗑️ Randomly delete files from the STALKER 2 directory.
-   ⬆️ Manually update individual WG mods unless you understand the
    consequences.
-   📦 Install another copy of a WG mod manually over the existing
    version.
-   🔀 Use Vortex to manage the same WG installation.
-   🌐 Download random DLL files or "fixes" from videos or unknown
    websites.
-   🧹 Use registry cleaners or similar "PC repair" utilities.
-   💻 Reinstall Windows because a modded game crashed.

Many problems can be diagnosed from the logs. **Collect the evidence
before deleting it.**

------------------------------------------------------------------------

## 🆘 What to Include When Requesting Support

When posting in the **WG support channels** on the Smörgåsbord
Discord, please include:

-   🍲 **WG version/revision**
-   📝 **Description of the problem**
-   🎮 **What you were doing when it happened**
-   🔁 **Whether the problem is repeatable**
-   ⚙️ **Whether you are using the default WG configuration**
-   🧩 **Any mods you added, removed, updated, or changed**
-   📄 **`Stalker2.log` for normal problems**
-   📦 **Newest zipped crash folder for crashes**
-   📸 **Screenshot or video if the problem is visual**

For crashes, please upload the **ZIP of the newest crash folder** rather
than screenshots of the crash reporter.

------------------------------------------------------------------------

## Common Installation Problems

### Wabbajack Issues

- Update Wabbajack to the **latest version**
- Old versions **do not support Stalker2**
- Sign into NexusMods from Wabbajack Settings (gearwheel icon)
- Clear Wabbajack cache occasionally

To reset Wabbajack:
1. Close Wabbajack
2. Press `Win + R`
3. Enter `%localappdata%`
4. Delete the `_Wabbajack_` folder
5. Relaunch and log in again

---

If you are having a problem downloading the list through Wabbajack, it could be because you haven't switched your Windows Region settings to English.

Wabbajack can have silent failures when you try to download a Mod List if you have your Windows Region set to something other than English.

It generally only works in English.

Exit the Wabbajack application. Go to the Windows Control Panel > Region > use the dropdown and select English.

Open Wabbajack up and restart the installation/update process.

<img width="1466" height="1080" alt="image" src="https://github.com/user-attachments/assets/681a106c-f1a0-4d6c-a0e5-30aeda15effd" />

---

## Antivirus & Background Apps

Common offenders:
- Antivirus
- Firewalls
- RGB software
- Performance overlays
- SteelSeries
- iCUE

Create Antivirus exceptions for:
- `ModOrganizer.exe`
- `Stalker2`

---

### NexusMods Login

You **must** be logged into NexusMods **inside the Wabbajack application**.

Being logged in via browser alone is not enough.

---

## 💬 WG Support

Where to receive Support: https://discord.gg/ThxBBCzMNG

Please join the **CLIKRAD GROUP Discord Server** and post within the Stalker2 section under the correct channels.

📜 Please provide logs whenever possible. A useful log is usually much
more helpful than a screenshot of an error message.
