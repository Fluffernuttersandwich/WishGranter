# Wish Granter — Personal S2AE Customization Guide

S2AE (S.T.A.L.K.E.R. 2 Achievements Enabler) is much more than an achievement enabler. It also provides options for customizing quality-of-life features, inventory behavior, player survival, movement, time, the HUD, visual effects, the flashlight, and more.

Wish Granter's included S2AE variants are maintained for their intended profiles. If you want different settings, you can install your own independent variant and tailor it to your preferences without editing the official variants.

This guide covers **S2AE v2.3.0** and all 235 settings in the reference `S2AE.cfg`. Newer versions may introduce, rename, remove, or change settings.

## Contents

- [Create your own S2AE variant](#create-your-own-s2ae-variant)
- [How to edit your settings](#how-to-edit-your-settings)
- [Configuration reference](#configuration-reference)
  - [Achievements](#achievements)
  - [Collectibles](#collectibles)
  - [Guide](#guide)
  - [Save Games](#save-games)
  - [HUD and Interface](#hud-and-interface)
  - [Player recovery and survival](#player-recovery-and-survival)
  - [Startup](#startup)
  - [Inventory](#inventory)
  - [Movement](#movement)
  - [Time](#time)
  - [Flashlight](#flashlight)
    - [Understanding the flashlight settings](#understanding-the-flashlight-settings)
    - [Example presets](#example-presets)
    - [Create your own flashlight](#create-your-own-flashlight)
  - [Post Effects](#post-effects)
  - [Overlay](#overlay)
- [Testing your personal configuration](#testing-your-personal-configuration)
- [Updating Wish Granter and S2AE](#updating-wish-granter-and-s2ae)
- [Troubleshooting and restoring the official variant](#troubleshooting-and-restoring-the-official-variant)

## Create your own S2AE variant

### Why install a separate version?

Editing one of Wish Granter's official S2AE variants directly can affect every profile that uses that variant, and a Wabbajack update can replace those edits. MO2 profiles control which mods are enabled, but they do not automatically create independent copies of each mod's configuration files.

Instead, install S2AE again as a **new mod**, and add the `[NoDelete]` prefix to its name. Wabbajack recognizes this prefix on custom mod directories and is designed to leave them in place when updating the list.

> [!IMPORTANT]
> `[NoDelete]` protects the custom mod directory from Wabbajack's cleanup during an update. It does not guarantee your custom profile, mod enablement, priority, Root Builder state, or other files will survive an update unchanged. It also does not make an old S2AE version compatible with a new game or modlist release. Keep your own backups.

### Step 1 — Create a personal MO2 profile

1. Close S.T.A.L.K.E.R. 2 and open the MO2 instance included with Wish Granter.
2. Select the official profile closest to the experience you want.
3. Open MO2's profile management window, select that profile, and copy it to a new personal profile (for example, `CoolGuy87's Profile`).
4. Switch to your newly created profile before continuing.

This gives you a separate mod selection without changing the official profile. Do not assume profile copying creates separate copies of individual mod files.

### Step 2 — Install S2AE again as a new mod

1. Locate the compatible S2AE archive in MO2's **Downloads** tab, or obtain the appropriate version from the mod's original distribution page.
2. Install it through MO2 as you normally would.
3. When asked for the mod's name, enter a **new, unique name**, beginning with `[NoDelete]`.

   For example, if your username is **CoolGuy87**, your mod could be named:

   ```text
   [NoDelete]CoolGuy87's S2AE
   ```

4. If MO2 presents options to merge or replace an existing installation, **do not merge or replace** an official variant. Cancel or choose a new name so the personal version is installed into a separate mod directory.
5. Verify the resulting mod folder in the left pane. Use **Open in Explorer** to verify that the folder name actually begins with `[NoDelete]` and contains the same Root Builder-compatible file structure as the official S2AE implementation.

If you want to start from one of Wish Granter's curated configurations, copy just that variant's compatible `S2AE.cfg` into your new installation after making a backup. A fresh archive may contain different default values. Never copy an older config wholesale over a newer version without checking its keys.

### Step 3 — Enable only your personal S2AE

In your personal profile, locate the official S2AE variants in MO2's left pane, along with your new mod.

Your setup should look conceptually like this:

```text
[ ] Official Wish Granter S2AE variant A
[ ] Official Wish Granter S2AE variant B
[x] [NoDelete]CoolGuy87's S2AE
```

Place your personal mod in the appropriate S2AE section, use the official variant as a reference for priority and required dependencies, and disable the other S2AE variants **in this profile only**. Keep any separate shared requirements needed by the official installation.

> [!WARNING]
> Enable only one complete S2AE implementation at a time. Different versions may supply the same runtime files and configuration. Having multiple active variants can produce file conflicts, unexpected settings, or launch problems.

Your original Wish Granter profiles can continue using their own maintained variants. If you want different settings in multiple personal profiles, install a separately named `[NoDelete]` S2AE copy for each, and enable only its intended copy in each profile.

## How to edit your settings

### Option A — Edit the configuration file

With the game closed:

1. Right-click your personal S2AE mod in MO2 and select **Open in Explorer**.
2. Locate:

   ```text
   Root\Stalker2\Binaries\Win64\S2AE.cfg
   ```

   This is the expected path relative to a Wish Granter-compatible Root Builder mod. If the archive uses another layout, compare it with the official variant before deployment.

3. Make a backup of `S2AE.cfg`, ideally outside the modlist installation.
4. Open the file in a text editor such as Notepad or Notepad++.
5. Find the setting you want to change, edit its existing value, save the file, and launch the game through MO2.
6. If using manual Root Builder deployment, Clear and Build as appropriate before launching, so the intended files are deployed. Do not delete game files manually.

Example:

```ini
customizeDayLength=true
dayLengthHours=4
```

Lines beginning with `#` are comments. Boolean switches use `true` or `false`. Preserve the setting names, avoid duplicate keys, and leave unrelated configuration sections intact. Many options use a master switch plus a numeric value; changing the numeric value alone may accomplish nothing until the parent switch is enabled.

### Option B — Use S2AE's in-game overlay

The reference configuration uses **F9** to open the S2AE menu. The shortcut can be changed through `menuHotkey`.

The overlay allows you to adjust available features while the game is running, and S2AE writes those changes to its runtime configuration. Some settings require a game restart; these are identified in the reference below.

> [!TIP]
> When using MO2 and Root Builder, a runtime-written `S2AE.cfg` may be deployed or captured in a different location from the editable file in your personal mod. After exiting the game normally, check whether the changes actually reached your personal mod's file. If needed, identify the updated config (including MO2's Overwrite or the deployed game location), back it up, and transfer the intended settings into your personal copy. Confirm that the next launch retains those changes. Do not blindly move or delete other Overwrite files.

## Configuration reference

The values in the tables are **reference values from the supplied S2AE v2.3.0 configuration**, not mandatory recommendations or universal mod defaults. A feature with a reference value of `false` can still have numeric subsettings defined; those subsettings generally take effect only when its controlling feature is enabled.

The explanations follow the configuration's comments, with practical recommendations for customizing your own profile. Changes that overlap another mod's gameplay, UI, lighting, or save behavior may interact with that mod. Test before committing to a long playthrough.

### Achievements

| Setting | Reference | What it does |
|---|---|---|
| `enableAchievements` | true | Enables S2AE's achievement functionality. |
| `allowAchievementsWithMods` | true | Allows normal achievement triggers and progress with mods installed. |
| `suppressModWarning` | true | Hides the achievement-related mod warning when loading a save. |
| `cleanSaveModMetadata` | true | Prevents the MOD+ label and writes clean mod metadata to newly created saves. |
| `autoRefreshAchievementProgress` | false | Updates current-save achievement progress every second while the overlay is open. |

Leave these enabled if you want the intended achievement experience in a modded game. Hiding warnings or clearing mod metadata is not a guarantee that a modded save is vanilla-compatible.

### Collectibles

| Setting | Reference | What it does |
|---|---|---|
| `enableCollectibles` | true | Enables the read-only tracker for collectibles in the current save. Restart required. |
| `autoRefreshCollectibles` | false | Refreshes tracking every second while the Collectibles tab is open. |
| `showEnergyDrinkMarkers` | false | Displays remaining limited-edition energy drink locations on the PDA map. |
| `showAttachmentMarkers` | false | Displays remaining collectible attachment locations. |
| `showBlueprintMarkers` | false | Displays known locations of uncollected blueprints. |
| `showUniqueWeaponMarkers` | false | Displays known original locations for unique weapons still missing. |
| `showUniqueArmorMarkers` | false | Displays known original locations for unique armor still missing. |

Use the map markers selectively. Leaving them disabled preserves exploration and discovery; enabling them is useful for completionists. The tracker is read-only, and the known locations may not reflect location changes made by other mods.

#### Marker appearance

Each collectible category has its own icon, size and RGB color. The icon index is 0–12; size is 50–200% (100 keeps the normal size); each RGB channel is 0–1.

| Category | Icon key (reference) | Size key (reference) |
|---|---|---|
| Blueprints | `blueprintMarkerIcon` (0) | `blueprintMarkerSize` (100) |
| Unique weapons | `uniqueWeaponMarkerIcon` (0) | `uniqueWeaponMarkerSize` (100) |
| Unique armor | `uniqueArmorMarkerIcon` (0) | `uniqueArmorMarkerSize` (100) |
| Energy drinks | `energyDrinkMarkerIcon` (0) | `energyDrinkMarkerSize` (100) |
| Attachments | `attachmentMarkerIcon` (0) | `attachmentMarkerSize` (100) |

| Category | Red key (reference) | Green key (reference) | Blue key (reference) |
|---|---|---|---|
| Blueprints | `blueprintMarkerRed` (0.45) | `blueprintMarkerGreen` (0.78) | `blueprintMarkerBlue` (1) |
| Unique weapons | `uniqueWeaponMarkerRed` (1) | `uniqueWeaponMarkerGreen` (0.5) | `uniqueWeaponMarkerBlue` (0.5) |
| Unique armor | `uniqueArmorMarkerRed` (0.78) | `uniqueArmorMarkerGreen` (0.62) | `uniqueArmorMarkerBlue` (1) |
| Energy drinks | `energyDrinkMarkerRed` (1) | `energyDrinkMarkerGreen` (0.65) | `energyDrinkMarkerBlue` (0.35) |
| Attachments | `attachmentMarkerRed` (0.95) | `attachmentMarkerGreen` (0.82) | `attachmentMarkerBlue` (0.45) |

Use distinct colors or icon styles so categories remain recognizable on a busy map. Preview icon indices in-game rather than assuming what each icon represents.

### Guide

| Setting | Reference | What it does |
|---|---|---|
| `guideAutoRegion` | false | Automatically follows the current game region in the Guide's region filter. |

Enable this if you prefer the guide to follow your location rather than manually selecting a region.

### Save Games

| Setting | Reference | What it does |
|---|---|---|
| `automateDeathScreen` | false | Automatically performs the chosen death-screen menu action. |
| `deathScreenAction` | continue | Selects the automated death action: `continue` or `loadMenu`. |
| `skipDeathScreenFade` | false | Skips the fade-in animation on the death screen. |
| `recoverCorruptedSaves` | false | Fallback repair for malformed ModHistory saves. The configuration notes that patch 2.0.5 resolved the known loading crash. |
| `fixBrokenTime` | false | Experimental repair for specific game-time counter overflow problems in saves. |
| `fixDangerousTrackAudioLoop` | false | Repairs the lingering anomaly audio after completing Dangerous Way. |
| `saveOverrideOnMaster` | false | Allows quick and manual saves on Master difficulty. |
| `singleSaveOnMaster` | false | Reuses one slot per save type while the Master save override is enabled. |
| `disableExitSave` | false | Prevents creation of the dedicated ExitGame save when quitting. |
| `unlockPostPONRNewSave` | false | Exposes New Save in Load Options for compatible saves after the Point of No Return. |

**Recommended approach:** Keep repairs disabled unless you encounter the specific problem they address. For experimental save repairs, back up your saves first. If testing `fixBrokenTime`, enable it before loading the affected save and save the repaired game into a new slot. It is not a universal fix for frozen time. Allowing unlimited Master saves can substantially change the difficulty, while reusing a single slot or disabling exit saves reduces your recovery options.

### HUD and Interface

| Setting | Reference | What it does |
|---|---|---|
| `disableWatermarks` | false | Hides animated watermarks shown by beta game builds. |
| `showVitalsInRadialMenu` | false | Restores native vitals information in the radial menu when HUD vitals are disabled. |
| `enableNativeConsole` | false | Enables Unreal Engine's native console using the game's console binding. |
| `disableHoldBreathHint` | true | Hides the recurring hold-breath hint. |
| `disableDropBodyHint` | true | Hides the drop-body hint while carrying a body. |
| `disableWeaponStanceHint` | true | Hides recurring weapon-stance hints. |
| `disableArtifactInspectHint` | true | Hides button prompts when inspecting artifacts. |
| `disableQuickSlotFlashing` | true | Removes repeated quick-slot use suggestions. |
| `customizeHeadBobbing` | false | Enables custom angular head sway. |
| `headBobbingStrength` | 100 | Angular sway strength (0–100%); 100 is native, 0 removes the configured angular sway. |
| `disableDialogueZoom` | true | Preserves your current field of view during static dialogue. |
| `increaseDialogueDistance` | true | Enables a custom NPC conversation-start range. |
| `dialogueDistancePercent` | 300 | Conversation range, 100–300% of native distance. |
| `disableAimingZoom` | false | Removes native zoom for iron sights and non-magnifying optics. |
| `forceBorderlessHDR` | false | Makes native HDR display controls available in borderless fullscreen where HDR is supported. |

For a cleaner, more immersive UI, retain the hint reductions, consider reducing head bobbing, and use the radial-menu vitals if you play without a persistent HUD. For HDR, test your OS, display, game, and ReShade setup together; this switch does not make an SDR display HDR-capable. Enable the native console only when you need it.

### Player recovery and survival

`customizePlayerVitals=false` is the master switch for all the values in this section. Change it to `true` to use custom player recovery, action costs, and natural survival rates.

The numbers below are percentages of the game's native values. **100** preserves the native value; lower or higher numbers reduce or increase the corresponding multiplier. Effective behavior can depend on difficulty, equipment, effects, and other mods.

| Setting | Reference | What it does |
|---|---:|---|
| `vitalsHealthRecovery` | 100 | Natural health recovery rate. |
| `vitalsStaminaRecovery` | 100 | Natural stamina recovery rate. |
| `vitalsHealthRecoveryDelay` | 100 | Delay before health recovery; lower means a shorter delay. |
| `vitalsStaminaRecoveryDelay` | 100 | Delay before stamina recovery; lower means a shorter delay. |
| `vitalsStaminaCost` | 100 | General stamina cost for actions, including load and status-effect penalties. |
| `vitalsSprintCost` | 100 | Additional sprint stamina-cost multiplier. |
| `vitalsJumpCost` | 100 | Additional jump stamina-cost multiplier. |
| `vitalsMeleeCost` | 100 | Additional normal melee stamina-cost multiplier. |
| `vitalsStrongMeleeCost` | 100 | Additional strong melee stamina-cost multiplier. |
| `vitalsButtstockCost` | 100 | Additional buttstock attack stamina-cost multiplier. |
| `vitalsVaultCost` | 100 | Additional vaulting stamina-cost multiplier. |
| `vitalsHunger` | 100 | Natural hunger accumulation rate. |
| `vitalsSleepiness` | 100 | Natural sleepiness accumulation, separate from external effects. |
| `vitalsRadiationRecovery` | 100 | Natural radiation reduction rate. |
| `vitalsBleedingRecovery` | 100 | Natural bleeding reduction rate. |
| `vitalsPsyRecovery` | 100 | Natural psy-point reduction rate. |

The individual action costs combine with the general stamina cost. For example, a general cost of 80% and a sprint cost of 75% would mean a combined multiplier of 60% before other game factors. Avoid unintentionally reducing all costs twice.

**Example — a slightly less tiring playthrough:**

```ini
customizePlayerVitals=true
vitalsStaminaRecovery=115
vitalsStaminaRecoveryDelay=90
vitalsStaminaCost=100
vitalsSprintCost=85
```

Keep the other vitals settings unchanged at first. For a tougher survival experience, experiment with slower recovery and higher action costs rather than dramatically altering every multiplier at once. These changes can overlap survival and balancing mods already selected by your profile.

### Startup

| Setting | Reference | What it does |
|---|---|---|
| `skipStartupShaderWarmup` | false | Skips blocking shader warmup at startup. Restart required. |
| `skipStartupIntro` | true | Skips startup logos while retaining normal initialization. Restart required. |
| `autoLoadLastSave` | false | Automatically chooses Continue when the startup menu is ready. Hold the configured modifier to cancel for that launch. Restart required. |
| `autoLoadKeyboardModifier` | shift | Keyboard cancellation modifier: `ctrl`, `shift`, or `alt`. |
| `autoLoadGamepadModifier` | rightTrigger | Controller cancellation modifier: `leftShoulder`, `rightShoulder`, `leftTrigger`, or `rightTrigger`. |
| `skipStartupPressToContinue` | false | Automatically proceeds after startup game data and shader loading finish. Restart required. |
| `autoContinueToMainMenu` | false | Automatically continues when returning from gameplay to the main menu. |
| `autoContinueAfterLoading` | false | Automatically continues after loading a save or beginning a new game. |
| `autoContinueAfterAuthenticationFailure` | false | Automatically chooses Continue after account-authentication failure, including the mod-deactivation warning. Does not authenticate or preserve built-in mod enablement. Restart required. |
| `autoContinueAfterModsUnavailable` | false | Continues past the privacy-related Mods unavailable warning without changing privacy settings or enabling blocked mods. Restart required. |

Skipping logos is generally a convenient change; skipping shader warmup is different and may move shader-related work into gameplay, so leave it disabled while troubleshooting stutter or launch problems. If you are testing a modlist, avoid auto-loading saves or automatically dismissing warnings so you can observe what the game is doing.

### Inventory

#### Presentation and organization

| Setting | Reference | What it does |
|---|---|---|
| `disableInventoryBlur` | true | Removes background blur in inventory and trade windows. |
| `disableInventoryDimming` | true | Removes background dimming when inventory blur is disabled. |
| `customizeInventoryTooltipDelay` | false | Enables a custom inventory tooltip delay. |
| `inventoryTooltipDelay` | 0.5 | Item-description delay in seconds, 0.0–2.0. **0.0 hides descriptions and comparisons** rather than displaying them instantly. |
| `improvedInventorySorting` | false | Applies S2AE's enhanced sorting when you press the game's Sort button. |
| `inventorySortLargeItemsFirst` | true | Sorts larger items first within the same category. |
| `inventoryQuestItemsFirst` | true | Places quest items first instead of last. |
| `inventorySortCategoryMode` | equipment | Order mode: `native`, `equipment`, `supplies`, or `custom`. |
| `inventorySortCustomOrder` | See below | Comma-separated category priority, used only in custom sorting mode. |

Reference custom category order:

```ini
inventorySortCustomOrder=weapon,armor,artifact,attachment,consumable,ammo,detector,grenade,other,mutant_loot,night_vision,binoculars,info
```

If you prefer supplies at the top of your inventory, test the supplies ordering mode. Use `custom` and rearrange the reference list to build your own preferred order. Enable improved sorting first.

#### Stack limits

`customizeItemStacks=false` controls the entire group. Enabling it or changing an item stack limit requires a restart. A value of 0 preserves each item's native limit; 1–9999 sets a limit for the indicated category.

| Setting | Reference | Category |
|---|---:|---|
| `itemStackLimitAmmo` | 0 | Ammunition |
| `itemStackLimitConsumable` | 0 | Consumables |
| `itemStackLimitGrenade` | 0 | Grenades |
| `itemStackLimitArtifact` | 0 | Artifacts |
| `itemStackLimitAttachment` | 0 | Attachments |
| `itemStackLimitOther` | 0 | Other items |
| `itemStackLimitMutantLoot` | 0 | Mutant loot |
| `itemStackLimitInfo` | 0 | Information items |

Larger stack limits may reduce inventory clutter but do not necessarily alter item weight. Test existing stacks and any inventory mods for compatibility.

#### Loot, trading and transfer

| Setting | Reference | What it does |
|---|---|---|
| `allowUpgradeRemoval` | false | Allows technicians to remove previous upgrades without repayment; factory upgrades are protected. |
| `autoCloseLootAfterTakeAll` | true | Closes a corpse or stash inventory after Take All empties it. |
| `autoCloseLootWithExcludedItems` | false | Also closes after Take All when only filtered-out items remain. |
| `quickStackTransfer` | true | Enables whole-stack movement in loot windows and trade baskets. Trades still need confirmation. |
| `quickStackTransferRequireModifier` | true | Requires the selected modifier for whole-stack transfers. |
| `quickStackTransferKeyboardModifier` | shift | Keyboard modifier: `ctrl`, `shift`, or `alt`. |
| `quickStackTransferGamepadModifier` | rightTrigger | Controller modifier: `leftShoulder`, `rightShoulder`, `leftTrigger`, or `rightTrigger`. |
| `fixAmmoTypeConversion` | false | Prevents loaded ammunition converting type after loading a save. |
| `fixTraderStock` | false | Clears accumulated older stock when affected traders refresh. |
| `sellBrokenWeapons` | true | Lets traders buy weapons with red condition. Economy mods may affect related behavior. |

#### Filtered Take All

| Setting | Reference | What it does |
|---|---|---|
| `takeAllExceptBrokenWeapons` | false | Enables condition-based Take All filtering for weapons and armor. |
| `lootTakeAllRequireModifier` | true | Requires holding the configured modifier for filtered Take All. |
| `lootTakeAllWeaponMinimumCondition` | 40 | Skips weapons below this condition percentage. The special value 100 disables the weapon filter. |
| `lootTakeAllArmorMinimumCondition` | 100 | Skips armor below this condition percentage. The special value 100 disables the armor filter. |
| `lootTakeAllInLoot` | true | Enables the filter in corpse and loot-container windows. |
| `lootTakeAllInPlayerStash` | true | Enables the filter in the personal stash. |
| `lootTakeAllKeyboardModifier` | shift | Keyboard modifier: `ctrl`, `shift`, or `alt`. |
| `lootTakeAllGamepadModifier` | rightTrigger | Controller modifier: `leftShoulder`, `rightShoulder`, `leftTrigger`, or `rightTrigger`. |

For example, enable filtering with a minimum weapon condition of 40 if you often leave badly damaged weapons behind. Set the armor filter to 100 if you want armor selection to remain unfiltered. Be mindful that the filter can also apply to your personal stash.

#### Bulk weapon unloading

| Setting | Reference | What it does |
|---|---|---|
| `unloadAllLootWeapons` | true | Enables bulk use of the game's Unload action on eligible loot or backpack weapons. Equipped weapons are excluded. |
| `lootWeaponUnloadRequireModifier` | true | Requires the selected modifier for bulk unloading. |
| `lootWeaponUnloadInLoot` | true | Allows bulk unloading from corpses and loot containers. |
| `lootWeaponUnloadInPlayerStash` | true | Allows bulk unloading in the personal stash. |
| `lootWeaponUnloadInBackpack` | true | Allows bulk unloading in Skif's normal inventory. |
| `lootWeaponUnloadKeyboardModifier` | shift | Keyboard modifier: `ctrl`, `shift`, or `alt`. |
| `lootWeaponUnloadGamepadModifier` | rightTrigger | Controller modifier: `leftShoulder`, `rightShoulder`, `leftTrigger`, or `rightTrigger`. |

Keeping the modifier requirement enabled helps prevent accidental whole-stack transfers, bulk unloading, and filtered loot actions.

#### General fixes

| Setting | Reference | What it does |
|---|---|---|
| `fixNicknameGreetingSpacing` | false | Xbox-only greeting spacing correction. Restart required. |
| `uiInputRecovery` | false | Revalidates game input after closing UI views. |
| `fixStuckJogging` | false | Prevents exhausted sprinting from leaving stamina recovery stuck. Toggle sprint off and on once if already affected. |
| `fixPdaTutorialMarker` | false | Removes the Tutorials tab marker when everything has been read. Reopen the PDA after changing it. |
| `stuckNotificationsFix` | false | Corrects actionable system notifications that remain stuck on-screen. |

Use a fix when you encounter its corresponding issue, particularly if another mod may address the same problem.

### Movement

| Setting | Reference | What it does |
|---|---:|---|
| `allowSquadGuidesOnMaster` | false | Allows squad leaders to function as guides on Master difficulty. |
| `customizeWaterMovementSlowdown` | false | Enables custom scaling of water movement slowdown. |
| `waterMovementSlowdownStrength` | 100 | Native water slowdown percentage (0–100). Lower values reduce the penalty; 100 retains it. |
| `customizeCarryWeight` | false | Enables custom carry-weight thresholds. |
| `carryWeightPenaltyFree` | 50 | Weight in kg before movement penalties begin. |
| `carryWeightCritical` | 70 | Weight in kg where severe encumbrance begins. |
| `carryWeightMaximum` | 80 | Absolute maximum carried weight in kg. |

Maintain ascending thresholds when customizing carry weight: penalty-free < critical < maximum. For example, 55/75/90 kg provides slightly more flexibility without removing the encumbrance system altogether. Other equipment or balance mods may alter their effective behavior. Changing carry weight can substantially alter exploration, trading, and survival balance.

### Time

| Setting | Reference | What it does |
|---|---:|---|
| `customizeDayLength` | true | Enables a custom real-time duration for one complete in-game day. |
| `dayLengthHours` | 4 | Number of real-world hours in a full in-game day. At 24, the day/night clock runs in real time during normal simulation. |
| `customizeSleepDuration` | true | Enables a fixed duration for normal player sleep. Native restrictions still apply. |
| `sleepDurationHours` | 6 | Whole in-game hours slept (1–24). |
| `sleepDurationMinutes` | 0 | Additional whole in-game minutes (0–59). At 24 hours the minutes must be 0. |

| Day length | Time progression during normal play |
|---:|---|
| 1 real hour | 24 in-game minutes per real minute |
| 2 real hours | 12 in-game minutes per real minute |
| 4 real hours | 6 in-game minutes per real minute |
| 6 real hours | 4 in-game minutes per real minute |
| 12 real hours | 2 in-game minutes per real minute |
| 24 real hours | 1 in-game minute per real minute |

A four- or six-hour day offers substantially more time to travel in daylight without making darkness disappear from the experience. Longer nights can particularly benefit a customized flashlight. Test the effects of day length and sleep duration with any selected time, survival, weather, or economy mods.

### Flashlight

A flashlight can be one of the most important parts of your visual experience in the Zone. S2AE lets you shape the main beam into a strong modern tactical light, a warm Soviet-era relic, a focused searchlight, or a broad underground exploration light.

For a strong flashlight with character, a good starting direction is a warm-white beam, a distinct central hotspot, softer peripheral spill, gradual falloff, subtle volumetric scattering, and environmental shadows.

Set `customizeFlashlight=true` in your personal configuration before experimenting. Use the overlay if the relevant settings are exposed, or edit the configuration directly.

> [!NOTE]
> The flashlight values and presets below are experimental starting points, not officially validated S2AE configurations. Explanations combine S2AE's configuration comments with general Unreal Engine spotlight behavior. Actual results depend on S2AE's implementation, game exposure, weather, HDR, ReShade, and other mods.

#### Understanding the flashlight settings

The reference values below match the supplied S2AE v2.3.0 configuration. These are not necessarily the defaults in every release.

##### Brightness and reach

| Setting | Reference value | Effect |
|---|---:|---|
| `customizeFlashlight` | false | Enables flashlight customization. |
| `flashlightIntensity` | 15 | Controls overall brightness. |
| `flashlightAttenuationRadius` | 2000 | Maximum potential reach in Unreal units (normally centimeters). 2000 is approximately 20 meters; useful illumination may be shorter. |
| `flashlightLightFalloffExponent` | 6 | Controls distance falloff when non-inverse-square falloff is used. Lower values can preserve illumination farther away; may have no effect with inverse-square falloff. |

##### Beam shape

| Setting | Reference value | Effect |
|---|---:|---|
| `flashlightInnerConeAngle` | 50 | Half-angle of the full-brightness central cone. Smaller values create a narrower hotspot. |
| `flashlightOuterConeAngle` | 65 | Half-angle of the entire beam, including peripheral spill. Keep greater than the inner angle. |
| `flashlightSourceRadius` | 1 | Apparent emitter size; can affect shadow softness and specular highlights. |
| `flashlightSoftSourceRadius` | 0 | Additional apparent source softening, particularly for highlights; effects depend on rendering method. |
| `flashlightSourceLength` | 0 | Elongates the emitter. Usually unnecessary for a conventional flashlight. |

A narrow inner cone combined with a wider outer cone produces a concentrated hotspot with a gradual transition into peripheral darkness. Increasing both angles produces a floodlight-like beam. Cone angles describe geometry, not guaranteed brightness.

##### Color and character

| Setting | Reference value | Effect |
|---|---:|---|
| `flashlightTemperature` | 5200 | Color temperature in Kelvin. Lower is warmer; higher is cooler. |
| `flashlightUseTemperature` | true | Enables color-temperature tinting. |
| `flashlightColorRed` | 1 | Red channel (0–1). |
| `flashlightColorGreen` | 1 | Green channel (0–1). |
| `flashlightColorBlue` | 0.913 | Blue channel (0–1). |

Start with all RGB channels set to `1` and adjust temperature alone. Combining RGB tint and temperature can produce more distinctive colors, but makes tuning less predictable.

| Temperature | Intended character |
|---:|---|
| 2700 K | Old incandescent, amber |
| 3500 K | Aged industrial flashlight |
| 4000 K | Warm tactical flashlight |
| 4500 K | Neutral-warm tactical flashlight |
| 5200 K | Natural white |
| 6500 K | Modern daylight-white LED |
| 8000 K | Cool, bluish-white LED |

##### Atmosphere, reflections and shadows

| Setting | Reference value | Effect |
|---|---:|---|
| `flashlightSpecularScale` | 1 | Strength of specular reflections, such as highlights on wet or metallic surfaces. |
| `flashlightIndirectLightingIntensity` | 0 | Indirect illumination contribution, where supported by the renderer. |
| `flashlightVolumetricScatteringIntensity` | 0 | Light scattering in volumetric fog and dust, where supported. |
| `flashlightCastShadows` | true | Enables ordinary flashlight shadows. |
| `flashlightCastDeepShadow` | false | Specialized deep shadows for hair rendering. |
| `flashlightCastVolumetricShadow` | true | Allows geometry to shadow volumetric fog where supported. |

Subtle volumetric scattering can add atmosphere to tunnels and abandoned buildings. Excessive scattering may obscure distant objects. Large shadow-casting lights and volumetric shadows may also increase GPU cost.

#### Example presets


<img width="1600" height="1408" alt="image" src="https://github.com/user-attachments/assets/b7df96c6-d2d8-4e3c-b9ab-2064fcd0248b" />



| Setting | Soviet Relic | Veteran Stalker | Military Searchlight | Underground Explorer |
|---|---:|---:|---:|---:|
| Intensity | 30 | 40 | 65 | 30 |
| Maximum radius | 30 m | 45 m | 65 m | 30 m |
| Inner cone | 15° | 22° | 12° | 35° |
| Outer cone | 45° | 55° | 40° | 70° |
| Temperature | 3500 K | 4500 K | 6500 K | 5000 K |
| Falloff exponent | 5 | 4 | 3.5 | 4 |
| Volumetric scattering | 0.50 | 0.35 | 0.20 | 0.45 |
| Specular scale | 0.60 | 0.75 | 1.00 | 0.65 |
| Indirect lighting | 0.10 | 0.15 | 0.05 | 0.25 |

Replace the existing corresponding flashlight section of `S2AE.cfg` with **one** of the following configurations. Do not append duplicate keys or replace other sections.

##### Veteran Stalker — recommended starting point

Powerful, balanced warm-white tactical beam with a defined hotspot and generous peripheral spill.

```ini
# Flashlight
customizeFlashlight=true
flashlightIntensity=40
flashlightAttenuationRadius=4500
flashlightSourceRadius=2
flashlightSoftSourceRadius=1
flashlightSourceLength=0
flashlightSpecularScale=0.75
flashlightIndirectLightingIntensity=0.15
flashlightVolumetricScatteringIntensity=0.35
flashlightLightFalloffExponent=4
flashlightTemperature=4500
flashlightUseTemperature=true
flashlightInnerConeAngle=22
flashlightOuterConeAngle=55
flashlightColorRed=1
flashlightColorGreen=1
flashlightColorBlue=1
flashlightCastShadows=true
flashlightCastDeepShadow=false
flashlightCastVolumetricShadow=true
```

##### Soviet Relic

Warm, amber-tinted beam with an aged industrial character.

```ini
# Flashlight
customizeFlashlight=true
flashlightIntensity=30
flashlightAttenuationRadius=3000
flashlightSourceRadius=2
flashlightSoftSourceRadius=1
flashlightSourceLength=0
flashlightSpecularScale=0.6
flashlightIndirectLightingIntensity=0.1
flashlightVolumetricScatteringIntensity=0.5
flashlightLightFalloffExponent=5
flashlightTemperature=3500
flashlightUseTemperature=true
flashlightInnerConeAngle=15
flashlightOuterConeAngle=45
flashlightColorRed=1
flashlightColorGreen=1
flashlightColorBlue=1
flashlightCastShadows=true
flashlightCastDeepShadow=false
flashlightCastVolumetricShadow=true
```

##### Military Searchlight

Intense, focused daylight-white beam intended for outdoor visibility.

```ini
# Flashlight
customizeFlashlight=true
flashlightIntensity=65
flashlightAttenuationRadius=6500
flashlightSourceRadius=1
flashlightSoftSourceRadius=0
flashlightSourceLength=0
flashlightSpecularScale=1
flashlightIndirectLightingIntensity=0.05
flashlightVolumetricScatteringIntensity=0.2
flashlightLightFalloffExponent=3.5
flashlightTemperature=6500
flashlightUseTemperature=true
flashlightInnerConeAngle=12
flashlightOuterConeAngle=40
flashlightColorRed=1
flashlightColorGreen=1
flashlightColorBlue=1
flashlightCastShadows=true
flashlightCastDeepShadow=false
flashlightCastVolumetricShadow=true
```

##### Underground Explorer

Broad, softer illumination for buildings, laboratories and tunnels.

```ini
# Flashlight
customizeFlashlight=true
flashlightIntensity=30
flashlightAttenuationRadius=3000
flashlightSourceRadius=3
flashlightSoftSourceRadius=2
flashlightSourceLength=0
flashlightSpecularScale=0.65
flashlightIndirectLightingIntensity=0.25
flashlightVolumetricScatteringIntensity=0.45
flashlightLightFalloffExponent=4
flashlightTemperature=5000
flashlightUseTemperature=true
flashlightInnerConeAngle=35
flashlightOuterConeAngle=70
flashlightColorRed=1
flashlightColorGreen=1
flashlightColorBlue=1
flashlightCastShadows=true
flashlightCastDeepShadow=false
flashlightCastVolumetricShadow=true
```

#### Create your own flashlight

Start with Veteran Stalker and adjust one variable at a time. Keep changes you like and revert changes you dislike.

| Test | Change from starting preset | Purpose |
|---|---|---|
| A1 | Apply Veteran Stalker | Establish baseline. |
| A2 | Intensity: 40 → 55 | Increase brightness. |
| A3 | Inner cone: 22 → 15 | Narrow the hotspot. |
| A4 | Temperature: 4500 → 4000 | Add warmth and character. |
| A5 | Volumetric scattering: 0.35 → 0.75 | Increase atmospheric presence. |
| A6 | Falloff exponent: 4 → 3 | Experiment with distance falloff. |
| A7 | Radius: 4500 → 6000 | Increase maximum potential reach. |

Test in a dark interior, an outdoor nighttime location and a foggy environment. Compare under consistent weather, exposure and ReShade settings. Check close-range glare, distant visibility, peripheral illumination and frame rate. Restart the game between configuration changes unless your S2AE version explicitly supports live reloading.

#### Flashlight troubleshooting and restoring defaults

- **No visible change:** Confirm `customizeFlashlight=true`, S2AE is enabled, and the edited configuration is the one deployed by MO2/Root Builder. Check for duplicate configuration keys or overriding mods.
- **Too bright indoors:** Reduce intensity or increase the falloff exponent if supported.
- **Not enough distance:** Increase attenuation radius gradually, then evaluate intensity and falloff.
- **Too much glare:** Reduce specular scale and/or intensity.
- **Fog becomes opaque:** Reduce volumetric scattering intensity.
- **Performance loss:** Reduce attenuation radius and scattering; test disabling volumetric shadows before ordinary shadows.
- **Restore original behavior:** Restore your backup or set `customizeFlashlight=false` to disable S2AE's flashlight customization.


### Post Effects

S2AE can scale many of the game's screen effects independently. Each feature below has an enable switch and an intensity setting. With its switch enabled, intensity is 0–100% of the native effect: 0 removes the controlled visual effect, 100 retains it, and intermediate values reduce its strength. With the switch disabled, the configured intensity is not applied.

All of these switches are `false` and all intensities are `0` in the reference file.

| Visual effect | Enable switch (reference: false) | Intensity key (reference: 0) |
|---|---|---|
| Radiation color filter | `customizeRadiationPostEffect` | `radiationPostEffectIntensity` |
| White radiation noise/dots | `customizeRadiationNoiseEffect` | `radiationNoiseEffectIntensity` |
| Low-health screen effect | `customizeLowHealthPostEffect` | `lowHealthPostEffectIntensity` |
| Bleeding screen effect | `customizeBleedingPostEffect` | `bleedingPostEffectIntensity` |
| Directional blood splatters on damage | `customizeDamageSplattersPostEffect` | `damageSplattersPostEffectIntensity` |
| Scripted quest-radiation effect | `customizeQuestRadiationPostEffect` | `questRadiationPostEffectIntensity` |
| Whirligig anomaly full-screen effect | `customizeCarouselPostEffect` | `carouselPostEffectIntensity` |
| Crouch screen effect | `customizeCrouchPostEffect` | `crouchPostEffectIntensity` |
| Green chemical-damage screen effect | `customizeChemicalDamagePostEffect` | `chemicalDamagePostEffectIntensity` |
| Burn damage screen effect | `customizeBurnDamagePostEffect` | `burnDamagePostEffectIntensity` |
| Steam damage screen effect | `customizeSteamDamagePostEffect` | `steamDamagePostEffectIntensity` |
| Electrical damage screen effect | `customizeElectroDamagePostEffect` | `electroDamagePostEffectIntensity` |
| Suppression blur from incoming fire | `customizeSuppressionPostEffect` | `suppressionPostEffectIntensity` |
| Concussion blur | `customizeConcussionPostEffect` | `concussionPostEffectIntensity` |
| Flashbang screen effect | `customizeFlashbangPostEffect` | `flashbangPostEffectIntensity` |
| Nearby explosion debris/liquid splatters | `customizeExplosionSplattersPostEffect` | `explosionSplattersPostEffectIntensity` |
| Screen effect during falling | `customizeFallPostEffect` | `fallPostEffectIntensity` |
| Drunken blur and tint; camera movement remains unchanged | `customizeDrunkennessPostEffect` | `drunkennessPostEffectIntensity` |
| Sleepiness blur and vignette; sleep transitions remain unchanged | `customizeSleepinessPostEffect` | `sleepinessPostEffectIntensity` |
| Regular psy blur and color effect | `customizePsyPostEffect` | `psyPostEffectIntensity` |
| Depth of field while aiming without a magnified scope | `customizeAimingPostEffect` | `aimingPostEffectIntensity` |
| Brief medkit screen effect | `customizeMedkitPostEffect` | `medkitPostEffectIntensity` |
| Brief energy-drink screen effect | `customizeEnergyDrinkPostEffect` | `energyDrinkPostEffectIntensity` |

Reducing these effects does not necessarily remove the underlying damage, status effect, or gameplay consequences. Visual cues can be useful for recognizing dangerous conditions. For a cleaner image that preserves feedback, start by reducing the most distracting effects rather than removing everything:

```ini
customizeRadiationNoiseEffect=true
radiationNoiseEffectIntensity=35
customizeSuppressionPostEffect=true
suppressionPostEffectIntensity=50
customizeAimingPostEffect=true
aimingPostEffectIntensity=25
```

Use the configuration switches and values for the remaining effects as desired. If you use ReShade, compare the results with your usual preset enabled.

### Overlay

| Setting | Reference | What it does |
|---|---|---|
| `enableOverlayRenderer` | true | Master switch for S2AE rendering hooks. Restart required. |
| `enableDeveloperMenu` | true | Enables S2AE's configuration and diagnostics menu. |
| `enableDebugTools` | false | Shows the Debug tab and enables selected tools. |
| `enableQuestBrowser` | true | Enables the Quests tool within Debug. |
| `enableSpawner` | true | Enables the Spawner tool within Debug. |
| `enableWeatherDebugger` | true | Enables the Weather tool within Debug. |
| `menuHotkey` | F9 | Shortcut for opening or closing the overlay. Supports configured keyboard or XInput/Steam Input combinations. |
| `overlayLanguage` | auto | Language: `auto`, `en`, `ru`, `uk`, `zh`, `zh-hant`, `de`, or `ja`. |
| `overlayFontScale` | 100 | Font size, 75–150%. |
| `overlayRounding` | 2 | Menu corner rounding, 0–12 pixels. |
| `overlayAnimationSpeed` | 100 | Animation speed, 25–200%. |
| `overlayBackgroundOpacity` | 80 | Menu background opacity, 20–100%. |
| `enableUIEditor` | false | Enables the UI Editor and layout processing. Restart required. |
| `uiEditorAutoApplyPreset` | false | Reapplies the selected UI preset after death or loading a save. |
| `overlayDragFromBody` | true | Allows dragging the menu from empty space inside the panel as well as the title bar. |
| `featureNavigationMode` | labels | Navigation layout: `labels`, `icons`, or `both`. |
| `hideInactiveFeatureSettings` | false | Hides nested settings when their parent features are disabled. |
| `enableNotifications` | true | Displays selected S2AE event notifications in the top-left corner. |
| `notificationDuration` | 3 | Duration of notifications, 1.0–10.0 seconds. |

For 4K displays, experiment with the overlay font size and opacity for readability. Keep the overlay renderer and configuration menu enabled if you plan to customize S2AE in-game. Debug subtools are intended for testing and diagnosis; they do not need to be enabled for everyday play. Enabling a subtool alone does not make the Debug tab available when the parent debug feature is disabled.

## Testing your personal configuration

1. Launch the game with your personal profile and only your personal S2AE variant enabled.
2. Verify that the F9 overlay opens (unless you have changed its hotkey or intentionally disabled it).
3. Test one feature or a small related group of settings at a time.
4. Where a restart is required, quit the game, verify the saved configuration, and launch again.
5. Compare against your baseline and avoid saving changes to a primary playthrough until you are satisfied.
6. Back up a known-good `S2AE.cfg`.

Remember that a personal configuration can override or overlap other mods in Wish Granter. If an option has no apparent effect or causes unexpected behavior, test that option alone and compare with the official profile.

## Updating Wish Granter and S2AE

When updating Wish Granter with Wabbajack:

- Back up your personal profile, including its mod selection and priority, your saves, and your personal `S2AE.cfg`.
- Confirm that the personal mod's actual directory begins with `[NoDelete]`.
- Read the release notes and check which S2AE version the updated list expects.
- After the update, open MO2, switch to your personal profile, confirm the personal mod remains installed and enabled, and make sure no official S2AE variant has been enabled alongside it.
- Verify any relevant required dependencies, Root Builder setup, and in-game behavior.

If a new S2AE release is needed, install the compatible version into a separate temporary mod directory first. Back up your personalized version, compare the old and new configuration files, then transfer your preferred settings into the new configuration using its supported keys and values. Keep only one active S2AE version. Do not replace new configuration files wholesale with obsolete copies.

## Troubleshooting and restoring the official variant

| Problem | What to check |
|---|---|
| Configuration changes have no effect | Correct MO2 profile, personal S2AE enabled, correct configuration path, required parent switch, restarted game if necessary, and actual deployed configuration. |
| In-game edits disappear on restart | The overlay may have changed the deployed config rather than your personal mod directory. Locate the saved changes and copy the intended settings back to your personal variant. |
| Game fails to launch | Disable the personal variant, re-enable the correct official S2AE variant, check the compatible version and required dependencies, and test from a known-good profile. |
| Settings behave differently after an update | Check for newer config keys, runtime incompatibility, file conflicts, and changes in mod selection or priority. |
| F9 does not open the menu | Check `menuHotkey`, `enableOverlayRenderer`, `enableDeveloperMenu`, conflicting bindings, and whether S2AE loaded. |
| Duplicate S2AE files in MO2 | Confirm only one implementation is enabled. Inspect file conflicts and stale Root Builder deployment before attempting repairs. |
| Want to return to official behavior | Disable your personal variant and enable the intended official variant, or switch back to the original unmodified profile. Restore backups if needed. |

You do not need to delete your personal mod just to switch back to a maintained profile. Its settings can stay available for your next personal playthrough.

## Further reading

- [Wabbajack — Updating a modlist and preserving custom mods](https://www.wabbajack.org/discord_bot_tags/tags/permanent/general/update_modlist.html)
- [Unreal Engine — Spot Lights](https://dev.epicgames.com/documentation/en-us/unreal-engine/spot-lights-in-unreal-engine)
- [Unreal Engine — Volumetric Fog](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine)
