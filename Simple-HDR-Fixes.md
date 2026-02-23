# Gamma mismatch fix

![Screenshot 2026-02-12 154343](https://github.com/user-attachments/assets/5140cba7-cfa7-4a2e-9c33-b7eb3d44f8b7)

- Download [Reshade](https://reshade.me/), open it, and select the game's exe.
- Select the correct API (check the `system requirements` section of PC Gaming Wiki).
- Check `Reshade_HDR_shaders` by Lilium. Then finish installation.
- Open the Reshade menu in-game and enable `Lilium's HDR black floor fix`.
- In the global section, check the `enable SDR black floor emulation` box.
- Set the `processing cut off` to the value closest to the HDR screen brightness (paperwhite) the game is set to.

Video Guide:

[![Youtube Video](https://github.com/user-attachments/assets/e2ef2b4b-ecdc-4082-8e4e-449a86718b79)](https://www.youtube.com/watch?v=_nHWLpc7E8I)

# Uncapped peak brightness fix

- Download [Reshade](https://reshade.me/), open it, and select the game's exe.
- Select the correct API (check the `system requirements` section of PC Gaming Wiki).
- Check `Reshade_HDR_shaders` by Lilium. Then finish installation.
- Open the Reshade menu in-game and enable `Lilium's tone mapping`.
- In the global section, change the tone mapping method to `BT2390 EETF` or `Exponential Compression` (whichever looks better to you).
- Set target luminance to the display's peak brightness.
- If highlights look wrong/oversaturated to you, change the `processing mode` to `RGB`.

Video Guide:

[![Youtube Video](https://github.com/user-attachments/assets/e2ef2b4b-ecdc-4082-8e4e-449a86718b79)](https://youtu.be/_nHWLpc7E8I?t=295)

# Screen brightness (paperwhite) control

- Download [Reshade](https://reshade.me/), open it, and select the game's exe.
- Select the correct API (check the `system requirements` section of PC Gaming Wiki).
- Check `Reshade_HDR_shaders` by Lilium. Then finish installation.
- Open the Reshade menu in-game and enable `Lilium's HDR Brightness adjustment`.
- Here you have two options:
  - `Linear gain` scales the brightness of the entire image, just like your display backlight/OLED pixel brightness controls in SDR
  - `HLG gain` scales only midtones and highlights
- Adjust to your liking.

# Exclusive Fullscreen / NVAPI fix

- Download [Reshade WITH ADD-ON SUPPORT](https://reshade.me/), open it, and select the game's exe.
- Select the correct API (check the `system requirements` section of PC Gaming Wiki).
- You don't need to download any shaders if you don't want to, you can select `uncheck all`
- Download the latest version of the pmnoxx's [Display Commander Reshade add-on](https://github.com/pmnoxx/display-commander/releases/tag/latest_build)
- Put it in the same folder as the Reshade installation (usually next to the game .exe)
- Add-on should automatically upgrade Exclusive Fullscreen to Borderless Windowed Fullscreen and resolve any issues with NVAPI in the games affected by it.

Video Guide:

[![Youtube Video](https://github.com/user-attachments/assets/7602241b-51bf-497b-b5ad-7cf5fa749fbd)](https://www.youtube.com/watch?v=G6NajL0Np1U)