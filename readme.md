# iphone-lut

**Fuji inspired luts** for Apple Log 2 video, provided in standard **`.cube` 3D LUT format** (`33x33x33`).

> **Trademark Disclaimer:** This repository is not affiliated with, endorsed by, or sponsored by Fujifilm Corporation. We are in no way trying to infringe on Fujifilm's name, film simulation names, or trademarks — these LUTs are purely independent color grades inspired by classic Fujifilm film looks. All product names and trademarks remain the property of their respective owners.

## Compatibility & Testing

- **Tested on:** iPhone 17 Pro (recording in **Apple Log 2**)
- **Format:** Adobe **`.cube`** 3D LUT (`33x33x33`, optimal for iOS real-time preview)
- **Input Color Space:** Apple Wide Gamut + Apple Log 2 transfer curve
- **Output Color Space:** Rec.709 (Display Gamma 2.2)

## Folder Structure

```text
readme.md
applelog2/
  00_Neutral_Rec709_AppleLog2.cube
  01_Provia_AppleLog2.cube
  02_Eterna_AppleLog2.cube
  03_Velvia_AppleLog2.cube
  04_Classic_Neg_AppleLog2.cube
  05_Classic_Chrome_AppleLog2.cube
  06_Nostalgic_Neg_AppleLog2.cube
  07_Pro_Neg_Hi_AppleLog2.cube
  08_Pro_Neg_Std_AppleLog2.cube
  09_Astia_AppleLog2.cube
  10_Reala_Ace_AppleLog2.cube
```

## Included LUTs (`.cube`)

| File | Look Character |
| :--- | :--- |
| `00_Neutral_Rec709_AppleLog2.cube` | Neutral technical Apple Log 2 → Rec.709 conversion reference |
| `01_Provia_AppleLog2.cube` | Standard balanced slide-film baseline with clean greens and natural contrast |
| `02_Eterna_AppleLog2.cube` | Low-contrast cinema print with lifted blacks and muted teal shadows |
| `03_Velvia_AppleLog2.cube` | Vivid high-contrast slide with cobalt skies, emerald foliage, and open shadows |
| `04_Classic_Neg_AppleLog2.cube` | Consumer negative style with cyan-green shadows and warm highlights |
| `05_Classic_Chrome_AppleLog2.cube` | Muted documentary look with desaturated reds and cyan-shifted skies |
| `06_Nostalgic_Neg_AppleLog2.cube` | Warm 1970s-inspired negative with creamy amber highlights and rich shadows |
| `07_Pro_Neg_Hi_AppleLog2.cube` | Editorial portrait look with firmer midtones and neutral-warm skin tones |
| `08_Pro_Neg_Std_AppleLog2.cube` | Soft, flat neutral portrait profile for smooth tonal rolloff |
| `09_Astia_AppleLog2.cube` | Soft warm slide look with flattering skin tones and vibrant skies |
| `10_Reala_Ace_AppleLog2.cube` | Faithful color negative with gradual highlight shoulder and true-to-life skin |

## How to Use in Blackmagic Camera (iOS)

1. Download or copy the `.cube` files from `applelog2/` to your iPhone **Files** app.
2. Open **Blackmagic Camera** → **Settings › Record › Color Space** and select **Apple Log 2 - HDR**.
3. Open **Settings › LUTs › Import LUT** and select the `.cube` files.
4. Set **LUT Color Space Tag** to **Rec. 709**.
5. Keep **Record LUT to Clip** off to preview live while recording clean Apple Log 2 footage for post-grading (or turn it on to bake the look directly into the clip).
