# Gamma mismatch fix

<p><img width="100%" alt="Gamma mismatch comparison" src="https://github.com/user-attachments/assets/3329432f-753f-4a4a-9958-ef9ee08fcd0d"></p>

<table>
<tr><th align="left">Use Lilium's HDR black floor fix (ReShade)</th></tr>
<tr><td>
<b>Instructions</b>
<ol>
<li>Download <a href="https://reshade.me/">ReShade</a>, open it, and select the game's exe.</li>
<li>Select the correct API (check the <code>system requirements</code> section of PC Gaming Wiki).</li>
<li>Check <code>Reshade_HDR_shaders</code> by Lilium, then finish the installation.</li>
<li>Open the ReShade menu in-game and enable <code>Lilium's HDR black floor fix</code>.</li>
<li>In the global section, check the <code>enable SDR black floor emulation</code> box.</li>
<li>Set the <code>processing cut off</code> to the value closest to the HDR screen brightness (paperwhite) the game is set to.</li>
</ol>
</td></tr>
<tr><td>
<b>Video guide</b><br>
<a href="https://www.youtube.com/watch?v=_nHWLpc7E8I"><img width="480" alt="Video guide" src="https://github.com/user-attachments/assets/e2ef2b4b-ecdc-4082-8e4e-449a86718b79"></a>
</td></tr>
</table>

# Uncapped peak brightness fix

<table>
<tr><th align="left">Use Lilium's tone mapping (ReShade)</th></tr>
<tr><td>
<b>Instructions</b>
<ol>
<li>Download <a href="https://reshade.me/">ReShade</a>, open it, and select the game's exe.</li>
<li>Select the correct API (check the <code>system requirements</code> section of PC Gaming Wiki).</li>
<li>Check <code>Reshade_HDR_shaders</code> by Lilium, then finish the installation.</li>
<li>Open the ReShade menu in-game and enable <code>Lilium's tone mapping</code>.</li>
<li>In the global section, change the tone mapping method to <code>BT2390 EETF</code> or <code>Exponential Compression</code>.</li>
<li>Set the target luminance to the display's peak brightness.</li>
</ol>
</td></tr>
<tr><td>
<b>Notes</b>
<ul>
<li><i>Pick whichever tone mapping method looks better to you.</i></li>
<li><i>If highlights look wrong or oversaturated, change the <code>processing mode</code> to <code>RGB</code>.</i></li>
</ul>
</td></tr>
<tr><td>
<b>Video guide</b> <sub>(starts at 4:55)</sub><br>
<a href="https://youtu.be/_nHWLpc7E8I?t=295"><img width="480" alt="Video guide" src="https://github.com/user-attachments/assets/e2ef2b4b-ecdc-4082-8e4e-449a86718b79"></a>
</td></tr>
</table>

# Screen brightness (paperwhite) control

<table>
<tr><th align="left">Use Lilium's HDR brightness adjustment (ReShade)</th></tr>
<tr><td>
<b>Instructions</b>
<ol>
<li>Download <a href="https://reshade.me/">ReShade</a>, open it, and select the game's exe.</li>
<li>Select the correct API (check the <code>system requirements</code> section of PC Gaming Wiki).</li>
<li>Check <code>Reshade_HDR_shaders</code> by Lilium, then finish the installation.</li>
<li>Open the ReShade menu in-game and enable <code>Lilium's HDR Brightness adjustment</code>.</li>
<li>Choose <code>Linear gain</code> or <code>HLG gain</code> and adjust to your liking.</li>
</ol>
</td></tr>
<tr><td>
<b>Notes</b>
<ul>
<li><i><code>Linear gain</code> scales the brightness of the entire image, just like your display backlight/OLED pixel brightness controls in SDR.</i></li>
<li><i><code>HLG gain</code> scales only midtones and highlights.</i></li>
</ul>
</td></tr>
</table>

# Exclusive Fullscreen / NVAPI fix

<table>
<tr><th align="left">Use the Display Commander ReShade add-on</th></tr>
<tr><td>
<b>Instructions</b>
<ol>
<li>Download <a href="https://reshade.me/">ReShade with add-on support</a>, open it, and select the game's exe.</li>
<li>Select the correct API (check the <code>system requirements</code> section of PC Gaming Wiki).</li>
<li>When asked for shaders, you can select <code>uncheck all</code>.</li>
<li>Download the latest version of pmnoxx's <a href="https://github.com/pmnoxx/display-commander/releases">Display Commander ReShade add-on</a>.</li>
<li>Put it in the same folder as the ReShade installation (usually next to the game's exe).</li>
</ol>
</td></tr>
<tr><td>
<b>Notes</b>
<ul>
<li><i>Requires the version of ReShade <b>with add-on support</b>.</i></li>
<li><i>No shaders are needed for this fix.</i></li>
<li><i>The add-on should automatically upgrade Exclusive Fullscreen to Borderless Windowed Fullscreen and resolve any issues with NVAPI in the games affected by it.</i></li>
</ul>
</td></tr>
<tr><td>
<b>Video guide</b><br>
<a href="https://www.youtube.com/watch?v=G6NajL0Np1U"><img width="480" alt="Video guide" src="https://github.com/user-attachments/assets/7602241b-51bf-497b-b5ad-7cf5fa749fbd"></a>
</td></tr>
</table>