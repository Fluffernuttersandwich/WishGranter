# Wish Granter — S2AE Flashlight Customization Guide

Customize your head-mounted flashlight in S.T.A.L.K.E.R. 2: Heart of Chornobyl, from a warm Soviet-era lamp to a powerful modern tactical beam.

## Getting started

1. Close the game and open Wish Granter's Mod Organizer 2 (MO2) instance.
2. Locate **FinFNS - S2AE - Achievements Enabler - Windows Defender False Positive** (the name may vary by release).
3. Right-click the mod and select **Open in Explorer**.
4. Navigate to `Root/Stalker2/Binaries/Win64/S2AE.cfg`.
5. Back up the configuration file, then open it in a text editor.
6. Locate the `# Flashlight` section and set `customizeFlashlight=true`.
7. Edit the existing settings or replace the corresponding lines with a preset below. Do not duplicate keys or replace unrelated configuration sections.
8. Save the file and launch through MO2. If using manual Root Builder deployment, Clear and Build as appropriate before launching.

> [!NOTE]
> These are experimental starting points, not officially validated S2AE presets. The explanations are based on the visible configuration comments and general Unreal Engine spotlight behavior. Actual brightness, falloff, color and performance depend on S2AE's implementation, game lighting, exposure, HDR and ReShade. Updates may overwrite personal edits; keep a backup outside the managed mod directory.

## Understanding the settings

The original values below are from the reference S2AE configuration, not necessarily the defaults in every release.

### Brightness and reach

| Setting | Reference value | Effect |
|---|---:|---|
| `customizeFlashlight` | false | Enables flashlight customization. |
| `flashlightIntensity` | 15 | Controls overall brightness. |
| `flashlightAttenuationRadius` | 2000 | Maximum potential reach in Unreal units (normally centimeters). 2000 is approximately 20 meters; useful illumination may be shorter. |
| `flashlightLightFalloffExponent` | 6 | Controls distance falloff when non-inverse-square falloff is used. Lower values can preserve illumination farther away; may have no effect with inverse-square falloff. |

### Beam shape

| Setting | Reference value | Effect |
|---|---:|---|
| `flashlightInnerConeAngle` | 50 | Half-angle of the full-brightness central cone. Smaller values create a narrower hotspot. |
| `flashlightOuterConeAngle` | 65 | Half-angle of the entire beam, including peripheral spill. Keep greater than the inner angle. |
| `flashlightSourceRadius` | 1 | Apparent emitter size; can affect shadow softness and specular highlights. |
| `flashlightSoftSourceRadius` | 0 | Additional apparent source softening, particularly for highlights; effects depend on rendering method. |
| `flashlightSourceLength` | 0 | Elongates the emitter. Usually unnecessary for a conventional flashlight. |

A narrow inner cone combined with a wider outer cone produces a concentrated hotspot with a gradual transition into peripheral darkness. Increasing both angles produces a floodlight-like beam. Cone angles describe geometry, not guaranteed brightness.

### Color and character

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

### Atmosphere, reflections and shadows

| Setting | Reference value | Effect |
|---|---:|---|
| `flashlightSpecularScale` | 1 | Strength of specular reflections, such as highlights on wet or metallic surfaces. |
| `flashlightIndirectLightingIntensity` | 0 | Indirect illumination contribution, where supported by the renderer. |
| `flashlightVolumetricScatteringIntensity` | 0 | Light scattering in volumetric fog and dust, where supported. |
| `flashlightCastShadows` | true | Enables ordinary flashlight shadows. |
| `flashlightCastDeepShadow` | false | Specialized deep shadows for hair rendering. |
| `flashlightCastVolumetricShadow` | true | Allows geometry to shadow volumetric fog where supported. |

Subtle volumetric scattering can add atmosphere to tunnels and abandoned buildings. Excessive scattering may obscure distant objects. Large shadow-casting lights and volumetric shadows may also increase GPU cost.

## Example presets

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

Copy one of the following configurations into the corresponding flashlight section of `S2AE.cfg`.

### Veteran Stalker — recommended starting point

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

### Soviet Relic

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

### Military Searchlight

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

### Underground Explorer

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

## Create your own flashlight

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

## Troubleshooting and restoring defaults

- **No visible change:** Confirm `customizeFlashlight=true`, S2AE is enabled, and the edited configuration is the one deployed by MO2/Root Builder. Check for duplicate configuration keys or overriding mods.
- **Too bright indoors:** Reduce intensity or increase the falloff exponent if supported.
- **Not enough distance:** Increase attenuation radius gradually, then evaluate intensity and falloff.
- **Too much glare:** Reduce specular scale and/or intensity.
- **Fog becomes opaque:** Reduce volumetric scattering intensity.
- **Performance loss:** Reduce attenuation radius and scattering; test disabling volumetric shadows before ordinary shadows.
- **Restore original behavior:** Restore your backup or set `customizeFlashlight=false` to disable S2AE's flashlight customization.

## Further reading

- [Unreal Engine — Spot Lights](https://dev.epicgames.com/documentation/en-us/unreal-engine/spot-lights-in-unreal-engine)
- [Unreal Engine — Volumetric Fog](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine)
- [Wish Granter on GitHub](https://github.com/Fluffernuttersandwich/WishGranter)
