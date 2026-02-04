# Gamma mismatch fix

<img width="1081" height="506" alt="520849362-d0e73d19-409e-4aa5-950c-1427e361b5c8" src="https://github.com/user-attachments/assets/14477a24-e623-4756-b41d-58c70ca40176" />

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