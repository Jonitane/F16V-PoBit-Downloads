# F-16V Layered Paint Kit 1.91

[**Download the complete paint kit (297 MiB)**](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/download/paint-kit-1.70/POBIT_F16V_Layered_Paint_Kit_RoughMet_1.91.zip)

[English guide](../Manuals/Layered-Paint-Kit-1.91.txt) · [中文说明](../Manuals/Layered-Paint-Kit-1.91-ZH.txt) · [Release and SHA-256](https://github.com/Jonitane/F16V-PoBit-Downloads/releases/tag/paint-kit-1.70)

This kit includes six colour PSDs, six RoughMet PSDs, individual channel PNGs, UV guides and an offline DDS exporter. The factory maps match V3.5.5. The preview below shows Blender renders. Check the finished livery in DCS.

## Adjust the finish of an existing livery

1. Extract the whole ZIP and open **START HERE.html**. Pick the part and choose **RoughMet**.
2. Move the G slider right for a rougher finish or left for a glossier one. You can also import a PSD or channel PNGs. Export each map before switching parts.
3. Place each exported DDS beside your skin’s `description.lua`. Add the displayed rows inside its `livery` table. Replace any existing entry for the same material and channel. Keep your colour and normal maps.

For a new livery, use the **POBIT Custom RM** starter folder inside **Livery**. For artwork, edit **PAINT HERE** in the colour PSD and hide **UV GUIDES** before export.

## Choose a map

Each RoughMet filename adds `_RoughMet` to the colour stem. AUX 1 uses Standard on both sides. AUX 2 uses Bare on the left and Standard on the right. Regular AUX 3 uses Bare on both sides. For a dorsal spine, select the spine-specific tail maps.

| Part | Colour stems | Canvas |
| --- | --- | --- |
| AUX housing | `PK_AUX_D`, `PK_AUX_Bare_D` | 4096 × 2048 |
| Dorsal spine | `PK_Spine_D` | 4096 × 4096 |
| Spine AUX housing | `PK_Spine_AUX_D`, `PK_Spine_AUX_Bare_D` | 4096 × 2048 |
| Both conformal fuel tanks | `PK_CFT_D` | 2048 × 2048 |

[![Factory finish and G +55 in Blender, with UV layouts](Preview-1.91.jpg)](Preview-1.91.jpg)

[All manuals and paint kits](../)
