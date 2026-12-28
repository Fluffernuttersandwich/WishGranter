# WISH GRANTER --- Known Issues

This page tracks known issues in the current version of **WISH GRANTER (WG)** and
any available workarounds.

------------------------------------------------------------------------

## 1. Skip Prologue --- Game Launches Muted

### Issue

When using the **Skip Prologue** mod, the game will launch with no sound.

### Workaround

When you first spawn in front of the **Bubble anomalies**, where you
first meet **Richter**:

1.  Wait until you have full control of your character. about 10 seconds
2.  Tap the **Escape** key **three times**.

This will open and close the game menu and restore the game audio.

When your first load in, you might see some stutter as the game world loads for the first minute. It will pass!

------------------------------------------------------------------------

## 2. OXA --- Weapon Visual Issues

### Issue

Some of the new or reskinned weapons added by **OXA** are
not displaying correctly.

Affected weapons may appear with:

-   Exposed internal components
-   Floating bullets
-   Floating weapon attachments/mods
-   Other incorrect or incomplete weapon visuals

### Workaround

There is currently **no workaround**.

We are waiting for an **OXA** update to resolve the affected
weapon visuals.

------------------------------------------------------------------------

## 3. Immersive HUD --- HUD Missing When Starting a New Game

### Required Setting

Before playing, make sure the following in-game setting is configured:

**Settings → UI → Ammo Counter → Always ON**

> **Always ON is mandatory.** The game's default setting is **Auto**.

### Issue

When first loading into a **new game**, HUD elements may not display.

### Workaround

1.  Save your game.
2.  Exit to the main menu.
3.  Reload your save.

The HUD elements should display correctly after reloading.

------------------------------------------------------------------------

## 4. OXA ---Aiming certain weapons causes a game crash

### Issue

Some of the new or reskinned weapons added by **OXA** are
causing a game crash when aimed with.

For now, until it's updates, do not use Groza or Grom guns.
There might be others...

------------------------------------------------------------------------

## 5. Grass texture bug, grass not loading correctly

### Issue 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/515bccce-266b-4a8a-93b4-ca78aa7cb5ea" />

We're not sure exactly what causes this for some users, but this workaround should work for you.

### Workaround

If using some Flora mods, like Autumn by PanKotan, try changing the in-game Graphics > Materials > to Epic. 

That should fix it. If not, disable the Flora mod(s) you are using in MO2.

------------------------------------------------------------------------

## 6. Items in Trader Inventory screen are not fitting in grids correctly

### Issue
<img width="787" height="671" alt="image" src="https://github.com/user-attachments/assets/869e7bc2-c2ca-48c5-8761-6b5b05fd5a90" />

### Workaround

Press B key in-game to open the MCM, and change Inventory Dense Grid settings from 10 (default) to 8.

---

## 7. Frozen Black Screen When Launching STALKER 2

If STALKER 2 launches but remains stuck on a black screen before reaching the main menu, the issue may be related to a corrupted DirectX or NVIDIA shader cache. This can affect both modded and vanilla installations of the game, and verifying game files through Steam does not necessarily resolve it.

### Solution — Clear Shader Caches

1. Completely close STALKER 2, Mod Organizer 2 (MO2), and Steam.
2. Open the Windows Start Menu.
3. Type **PowerShell** into the search bar.
4. Right-click **Windows PowerShell** and select **Run as administrator**.
5. If Windows asks for permission, select **Yes**.
6. Copy the entire PowerShell script below.
7. Paste it into the PowerShell window using **Ctrl + V**, then press **Enter**.

```powershell
$Caches = @(
    "$env:LOCALAPPDATA\D3DSCache",
    "$env:LOCALAPPDATA\NVIDIA\DXCache",
    "$env:LOCALAPPDATA\NVIDIA\GLCache",
    "$env:LOCALAPPDATA\NVIDIA\PerDriverVersion\DXCache",
    "$env:USERPROFILE\AppData\LocalLow\NVIDIA\PerDriverVersion\DXCache",
    "$env:PROGRAMDATA\NVIDIA Corporation\NV_Cache"
)

foreach ($Cache in $Caches) {
    if (Test-Path -LiteralPath $Cache) {
        Write-Host "Clearing: $Cache" -ForegroundColor Cyan

        Get-ChildItem -LiteralPath $Cache -Force |
            Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
    }
}

Write-Host "`nShader cache cleanup complete." -ForegroundColor Green
```

8. Wait for the script to finish, then close PowerShell.
9. Restart your PC.
10. Open Steam and MO2, then launch Wish Granter as you normally would.

Some cache files may be locked by Windows or NVIDIA and cannot be removed. This is normal. The script does not delete your saved games, mods, or game settings.

> [!IMPORTANT]
> **Your next launch will take considerably longer than usual.** STALKER 2 will need to rebuild its shader cache and process shader compilation. Depending on your hardware, this may take several minutes or considerably longer. Be patient and do not prematurely close the game or terminate its process through Task Manager.

Once shader compilation is complete, subsequent launches should return to normal.

If the frozen black screen persists, attempt to launch vanilla STALKER 2 directly through Steam after clearing Root Builder. If vanilla is also affected, the issue may be unrelated to Wish Granter and require further troubleshooting of your graphics drivers, game configuration, or system memory.

### Alternative Solution — NVIDIA Graphics Driver Rollback

If clearing your shader caches does not resolve the frozen black screen, NVIDIA GPU users may want to try rolling back to an earlier graphics driver. Newer graphics drivers can occasionally introduce stability, shader compilation, or DirectX 12 compatibility issues.

**Recommended NVIDIA Game Ready Driver: 617.42 WHQL**

For this process, we recommend using **NVCleanstall** by TechPowerUp. This free utility allows you to select a specific NVIDIA driver version and perform a clean installation without unnecessary software components.

#### Useful Links

- [Download NVCleanstall — TechPowerUp](https://www.techpowerup.com/download/techpowerup-nvcleanstall/)
- [NVIDIA Official Driver Search](https://www.nvidia.com/Download/Find.aspx)
- [NVIDIA Graphics Driver Archive — TechPowerUp](https://www.techpowerup.com/download/nvidia-geforce-graphics-drivers/)

#### Installing NVIDIA Driver 617.42 Using NVCleanstall

1. Completely close STALKER 2, MO2, Steam, and any other running games.
2. Download and launch **NVCleanstall** from the link above.
3. Select **Manually select a driver version**.
4. Locate and select **617.42 (Desktop) Game Ready WHQL**, ensuring it is compatible with your GPU and operating system.
5. Click **Next**.
6. On the component selection screen, select **Recommended**. You may also retain additional components you regularly use, such as NVIDIA HD Audio or the NVIDIA App.
7. Click **Next** and allow NVCleanstall to download and prepare the driver.
8. On the installation tweaks screen, enable **Perform a Clean Installation**. Leave the other advanced tweaks at their default settings.
9. Click **Next**, then **Install**, and follow the NVIDIA installation prompts.
10. Restart your PC once installation is complete.
11. Perform the shader cache cleanup described in the previous section.
12. Launch Wish Granter normally through MO2.

If driver 617.42 is not available in the NVCleanstall dropdown menu, download the compatible driver package from NVIDIA's official website or the TechPowerUp driver archive. Then select **Use driver files on disk** within NVCleanstall and browse to the downloaded installer.

> [!NOTE]
> Your monitors may briefly flicker or go black during driver installation. This is normal. A clean installation may also reset your NVIDIA Control Panel settings, including custom G-SYNC, frame rate, and power management settings.

> [!IMPORTANT]
> Your first launch of STALKER 2 following a driver change and shader cache cleanup may take considerably longer than usual. Allow the game sufficient time to rebuild its shaders before assuming it has frozen.

This is an optional troubleshooting recommendation, not a requirement for Wish Granter. If your current graphics driver is working correctly, there is no need to roll it back. Older drivers may also lack newer security fixes, game optimizations, and hardware support.

**AMD and Intel GPU users should skip this section.**

---

## 8. MO2 fails to launch the game?

Sometimes the Mod List download and installation process doesn't complete, or users forget to hit the install button at the end of the process. 

Close MO2, open Wabbajack, download and Install WishGranter again over your current installation folders. 

If Wabbajack says the download has completed, look around and hit the installation button. 

After it has completed both the download and installation process, close Wabbajack, open MO2, and Run the game. 

You _should be_ good to go. 

---

*This document will be updated as additional WG issues and
workarounds are identified.*
