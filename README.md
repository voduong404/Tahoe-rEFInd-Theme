# "Tahoe rEFInd Theme" #
## Describe ##
A clean, modern rEFInd bootloader theme inspired by macOS Tahoe's glassmorphism design, featuring Light and Dark variants.

> A modern rEFInd theme inspired by macOS Tahoe's glassmorphism design, featuring both **Light** and **Dark** modes. If you like this theme, please give it a **Star (⭐)** to support my work!

## Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/bf66f7bf-8127-4d68-bedc-ca5f1a7c8ed1" alt="Tahoe Light Mode" width="100%" /><br />
      <b>Light Mode</b>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/9177af60-2401-4601-9f55-56526db40787" alt="Tahoe Dark Mode" width="100%" /><br />
      <b>Dark Mode</b>
    </td>
  </tr>
</table>

## Features
* **Glassmorphism UI:** Translucent frosted-glass dock and crisp squircle OS icons.
* **Dual Themes:** Includes both **Light** and **Dark** wallpapers to match your setup.
* **High Resolution:** Optimized for `1920x1200` and `1920x1080` displays.

## Installation
1. Clone or download this repository.
2. Copy the `themes` folder directly into your EFI partition at `EFI/refind/` (merge/replace if prompted).
3. Open `EFI/refind/refind.conf` and add the following line at the bottom:
   ```text
   include themes/theme.conf

